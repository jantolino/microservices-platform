# MESH-AMBIENT-ENROLLMENT — Enrollment al mesh ambient de Istio

Fecha: 2026-12-09 · Alcance: capa config post-despliegue (edición de `config/ambient-enrollment/`)

## 1. Resumen ejecutivo

**11 namespaces DENTRO / 2 FUERA.**

- **Dentro**: data-services, monitoring, repositories, devops-tools, notifications, microservices, headlamp, kiali-operator, secrets-manager, security, cert-manager — captura L4 + mTLS **PERMISSIVE** (verificado: 0 `PeerAuthentication`, 0 `AuthorizationPolicy`, 0 `Waypoint` en el repo → grep = 0).
- **argocd FUERA (por diseño y permanente)**: plano de recuperación — si el mesh enferma, Argo es la única herramienta que lo repara; enrolarlo acopla el GitOps a la salud de Istio. Su tráfico sensible ya va cifrado (HTTPS a Git, TLS al apiserver).
- **istio-system FUERA (ADR)**: el control plane no se captura a sí mismo; ztunnel/istio-cni son host-network (no seleccionables por CNP).
- **Motivo de peso**: `config/external-secrets/pre-sync/external-secrets-and-vault-css.yaml` apunta a `http://vault.secrets-manager.svc.cluster.local:8200` — HTTP plano con credenciales; Vault sin TLS nativo. Ambient cifra ese flujo sin tocar charts ni config de ESO.

## 2. Matriz de decisión

| Namespace | ¿Mesh? | Por qué | Cambio aplicado en el archivo |
|---|---|---|---|
| `secrets-manager` | SÍ | ESO/VCO→Vault:8200 en HTTP plano → mTLS gratis | ya activo, se mantiene |
| `security` | SÍ | Cliente del flujo HTTP anterior | ya activo, se mantiene |
| `data-services` | SÍ | mTLS pod→pod incl. mismo nodo | ya activo, se mantiene |
| `monitoring` | SÍ | Scrapes y alertas cifradas | ya activo, se mantiene |
| `repositories` | SÍ | GitLab: tráfico interno cifrado | **comentado → ACTIVO** |
| `devops-tools` | SÍ | Jenkins/SonarQube/Nexus | **comentado → ACTIVO** |
| `notifications` | SÍ | Mailpit | **comentado → ACTIVO** |
| `microservices` | SÍ | Apps futuras capturadas por defecto | **comentado → ACTIVO** |
| `headlamp` | SÍ | UI de diagnóstico | ya activo, se mantiene |
| `kiali-operator` | SÍ | Observabilidad del propio mesh | ya activo, se mantiene |
| `cert-manager` | SÍ (PERMISSIVE) | Neutral: ya sirve TLS propio y habla TLS al apiserver; entra por métricas mTLS y uniformidad. El riesgo de webhooks era STRICT, no el enrollment | **excluido → ACTIVO** |
| `argocd` | **NO** | Plano de recuperación del mesh | **activo → doc eliminado** (queda comentado como excluido permanente) |
| `istio-system` | **NO** | Control plane no se captura a sí mismo | sin cambio (nunca estuvo) |

## 3. Archivos editados

| Ruta | Cambio |
|---|---|
| `k8s/platform/config/ambient-enrollment/namespaces-add-ambient-labels.yaml` | Edición principal. 11 docs activos, doc `argocd` eliminado a bloque comentado "EXCLUIDOS PERMANENTES", cabecera reescrita con lista final + razones de exclusión + nota permanente anti-STRICT. `Prune=false` intacto en los 11. |
| `k8s/platform/config/cert-manager/cert-manager-network-policy.yaml` | Consecuencia directa de la matriz (cert-manager entra): fallback ambient en `cert-manager-config-zero-trust` (ingress `host/remote-node`→9402/6443/6080/8080 + egress→15001/15008) y nuevo doc `trust-manager-config-zero-trust` (ingress→6443/6060 + egress→15001/15008). Puertos trust-manager: NO VERIFICADO (comentario en el propio archivo). |
| `k8s/platform/config/argocd/argocd-network-policy.yaml` | Consecuencia directa (argocd sale): revertidas las reglas ambient que se habían añadido — quedaban inertes/muertas al no enrolarse nunca. La CNP vuelve a su forma pre-ambient. |

**No tocado**: kustomization de ambient-enrollment, el wrapper de enrollment, waves, CNPs de `components/`, values de Istio. Los wrappers de `config/cert-manager` (`temp/102-config-cert-manager.yaml`, wave 102) y del resto de configs siguen en `temp/` hasta promoción — recogen los fallbacks automáticamente al aplicarse.

### Discrepancias encontradas vs la premisa (verificadas en repo)

- La premisa decía "12 ns activos". Real: **7 activos** (data-services, headlamp, monitoring, kiali-operator, argocd, secrets-manager, security) + 4 comentados + cert-manager excluido. Resultado final igual: 11.
- La premisa decía wrapper `100-config-ambient-enrollment.yaml` wave 100. Real: **`k8s/bootstrap/temp/200-config-ambient-enrollment.yaml`, wave 200** — y está en `temp/` (no bajo `03-platform-orchestration/`), por lo que la App de enrollment podría no estar aplicándose en el clúster. **Verificar su estado antes de asumir labels aplicados.**
- Cambio de criterio previo: una iteración anterior excluía `cert-manager` e incluía `argocd`; la matriz de este prompt es la vigente (argocd fuera por recuperación, cert-manager dentro en PERMISSIVE).

## 4. Escenario de clúster — NO VERIFICADO (sin acceso a kubectl en la sesión)

El clúster responde a kubectl (verificado en sesiones previas: pods/svc de `secrets-manager` corriendo), pero la consulta de labels fue omitida — no se pudo discriminar A/B. Instrucción condicional:

- **A. Bootstrap limpio / enrollment nunca aplicado** (probable si `temp/200-config-ambient-enrollment.yaml` nunca llegó a ArgoCD): nada adicional — argocd nunca recibe el label.
- **B. Enrollment previo ya aplicado y argocd capturado**: `Prune=false` **NO** quita el label al quitar el documento. Obligatorio:
  1. `kubectl label ns argocd istio.io/dataplane-mode-`
  2. `kubectl -n argocd rollout restart deploy,sts`
  3. Verificar: `kubectl get ns argocd --show-labels` sin `dataplane-mode`, UI/API operativa, cero HBONE→argocd en logs de ztunnel.
- **Post-enrollment (clientes keepalive → Vault)**: `kubectl -n security rollout restart deploy` (ESO) y `kubectl -n secrets-manager rollout restart deploy` (VCO) — sin restart sus conexiones viejas siguen fuera del mesh = falso verde. Prometheus no necesita restart (scrapes = conexiones nuevas).

## 5. Verdicts de Cilium — NO VERIFICADO

Checklist listo para ejecutar tras el sync de la App de enrollment:

```bash
kubectl get ns -L istio.io/dataplane-mode                      # 11 ambient; argocd/istio-system limpios
kubectl -n istio-system logs ds/ztunnel | grep -E "workload|HBONE" | head -50
kubectl get externalsecrets -A                                  # todos Ready/SyncOK
kubectl -n security logs deploy/external-secrets --tail=50     # sin errores a :8200
# Prometheus: cero targets != up
# Argo: kubectl -n argocd get pods — todos Running, UI operativa
# Decisivo: verdicts Cilium en ESO→Vault:8200, VCO→Vault:8200,
# prometheus→targets — cero DROPPED (cilium monitor / hubble)
```

**Contingencia (solo con evidencia de drop)**: `fromEntities: host|remote-node` **solo en el puerto del flujo dropeado** en la CNP de destino. Prohibido `0.0.0.0/0`/`world`. Los fallbacks `host/remote-node` ya están pre-cargados en `config/<componente>/*-network-policy.yaml` de los ns enrolados (vault, eso, vco, trivy, redis, rabbitmq, opensearch, tempo, fluent-bit, headlamp, kiali, postgres, gitlab-post-sync, jenkins, nexus, sonarqube, mailpit, prometheus-stack, cert-manager, trust-manager).

## 6. Coherencia con el plan de 3 capas

Con ambient consolidado, la **capa 3 (cifrado de transporte) queda supersedida por ztunnel** (HBONE L4 + mTLS PERMISSIVE). **Cilium WireGuard: prohibido encima de ambient** (doble cifrado, fallos inatribuibles). Nota para el prompt TLS: su F6/WireGuard queda obsoleto si este enrollment se consolida. IPsec prohibido como siempre.

## 7. NO VERIFICADO

- Labels reales en clúster (`kubectl get ns -L istio.io/dataplane-mode`) — comando omitido por el usuario.
- Escenario A vs B (¿argocd capturado?) — mismo motivo.
- Estado real de la App de enrollment (`temp/` sugiere no aplicada).
- HBONE de los 11 en ztunnel, canaries ESO→Vault / Prometheus / Argo — pendientes post-sync.
- Verdicts Cilium — pendientes post-sync; sin evidencia de drops no se toca ninguna CNP.

## 8. Próximos pasos (fuera de alcance)

- Waypoints/L7 + `AuthorizationPolicy` por app (fase posterior).
- `STRICT` **selectivo por namespace de app** — jamás en namespaces con admission webhooks llamados por el apiserver (cert-manager, security/ESO): el apiserver no está en el mesh y no hace mTLS → STRICT rompe admission → no se despliega nada.
- Hubble para verdicts de Cilium observables sin `cilium monitor`.
- Endurecimiento posterior: mTLS estricto en el plano ESO↔Vault una vez madure el mesh.
