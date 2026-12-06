# TLS-INTERNO-IMPLEMENTACION — Reporte de trabajo

**Estado: EN CURSO — F0-F3 + scaffold F6 (Istio, Kiali, edge Gateway API, Traefik eliminado) implementados EN DISCO (git working tree, sin commit/push ni verify en cluster). Enrollment ambient y STRICT NO activados.**
Prompt: `PROMPT-implementacion-TLS-interno.md`. Este documento se completa en F7 con evidencias.

## 1. Resumen

TLS interno de aplicación por PKI propia (cert-manager + CA `platform-ca-tls`, ECDSA-256, 10a).
Distribución de la CA pública: **trust-manager** (Bundle → ConfigMap `platform-ca` en 6 ns + Secret
`platform-ca-secret` en repositories para GitLab, que solo acepta Secrets).

- **F0** — inventario + matriz (completada; correcciones aplicadas al prompt, §8).
- **F1** — PKI aditiva dentro de la Application cert-manager existente (wave -7), waves internas 1/2/3.
- **F2/F3** — flip coordinado OpenSearch (server+dashboards+fluent-bit en el mismo cambio, sin
  dual-listener), RabbitMQ AMQPS dual, Postgres CNPG TLS + clientes verify-full.
- **P1/P2 parciales** — bloqueados por verificación de chart (sin helm/kubectl en esta máquina):
  propuestas `NO VERIFICADO` documentadas in-situ en los values.
- **F6 (parcial, en disco)** — scaffold Istio (`components/service-mesh/istio/`: 5 charts + CRDs Gateway API v1.6.1 vendored + `Gateway` `platform-gateway`), Kiali en `components/monitoring/kiali/` (pod en ns `monitoring`, ns `kiali-operator` en foundation, Application `22-kiali.yaml` wave 0, `config/kiali/`), 15 `*-ingress-route.yaml` reescritos como `HTTPRoute`, **Traefik eliminado** (`components/networking`, `config/traefik`, `config/platform-tls`, ns `networking`, wrappers `temp/100` y `temp/105`, `docs/components/traefik.md`), CNPs de backend `networking/traefik` → `istio-system/istio-ingressgateway`.
- **Pendiente** — F4 (cierre plain: hostnossl reject + disableNonTLSListeners), F5 (verify global), enrollment ambient por namespace y `PeerAuthentication STRICT` (solo tras verify).

## 2. Matriz ANTES / DESPUÉS

| Flujo (server) | Puerto | ANTES | DESPUÉS (en disco) |
|---|---|---|---|
| OpenSearch REST/transport | 9200/9300 | HTTPS con cert **demo** | HTTPS con cert `platform-ca` (plugins.security.ssl.* + secretMounts) |
| OS Dashboards → OS | 9200 | `verificationMode: none` | `certificateAuthorities` + Secret opensearch-node-tls |
| Fluent Bit → OS | 9200 | `tls.verify false` | `tls.verify true` + `tls.ca` (Secret opensearch-node-tls) |
| PostgreSQL CNPG | 5432 | plain | ssl=on vía `spec.certificates.serverTLSSecret` + pg_hba `hostssl` (dual) |
| gitlab→pg | 5432 | `sslmode: disable` | `verify-full` + `global.psql.ssl` (Secret platform-ca-secret) — campos **NO VERIFICADO** chart 10.6.3 |
| sonarqube→pg | 5432 | JDBC plain | JDBC `sslmode=verify-full` + sslrootcert (CM platform-ca) — mount **NO VERIFICADO** |
| nexus→pg | 5432 | JDBC plain | JDBC `sslmode=verify-full` + sslrootcert — mount **NO VERIFICADO** |
| pgadmin→pg | 5432 | `SSLMode: prefer` | `verify-full` + `SSLRootCert` — mount **NO VERIFICADO** |
| postgres-app-init→pg | 5432 | psql sin ssl | `PGSSLMODE=verify-full` + CM platform-ca montado |
| RabbitMQ AMQP | 5671 | — (solo 5672) | `spec.tls.secretName` (dual; 5672 muere en F4) |
| RabbitMQ mgmt | 15671 | — (solo 15672) | HTTPS habilitado por el operator con tls (dual) |
| wildcard edge | — | Certificate en ns `networking` + TLSStore Traefik | Certificate → ns `istio-system` (listener https de `platform-gateway`); TLSStore y Traefik eliminados |
| Prometheus server | 9090 | HTTP | cert emitido (`prometheus-server-tls`); flip pendiente (ver §4) |

## 3. Archivos tocados

**Cert-manager (ns global quitado; todos los certs en UNA app):**
- `components/cert-manager/kustomization.yaml` — sin `namespace:`; +6 resources (incl. `trust-manager-network-policy.yaml`) +helmChart trust-manager `0.26.0` (**NO VERIFICADO versión**; el informe previo decía 0.20.0, estaba desfasado)
- `components/cert-manager/platform-ca.yaml` — movido (git mv) + wave 1 en 3 docs
- `components/cert-manager/opensearch-tls.yaml` — movido (git mv) + wave 2
- `components/cert-manager/platform-tls-cert.yaml` — NUEVO wildcard → istio-system (wave 2)
- `components/cert-manager/rabbitmq-amqp-tls.yaml` — NUEVO (wave 2)
- `components/cert-manager/postgres-tls.yaml` — NUEVO serverTLSSecret (wave 2)
- `components/cert-manager/prometheus-server-tls.yaml` — NUEVO, inerte (wave 2)
- `components/cert-manager/ca-configmaps.yaml` — NUEVO 2 Bundles (CM 6 ns + Secret repositories, wave 3)
- `components/cert-manager/trust-manager-values.yaml` — NUEVO (trust.namespace: cert-manager)
- `bootstrap/03-platform-orchestration/00-cert-manager.yaml` — +`retry` (race webhook)
- `config/platform-tls/` — eliminado por completo (Certificate movido a cert-manager; TLSStore murió con Traefik)
- `components/cert-manager/trust-manager-network-policy.yaml` — NUEVO: CNP propia de trust-manager (chart distinto de cert-manager; sin ella el default-deny del ns lo aísla)
- `config/opensearch/kustomization.yaml` — opensearch-tls.yaml fuera de la lista

**Servidores:**
- `monitoring/opensearch/opensearch-values.yaml` — FASE 2 activa
- `monitoring/opensearch/opensearch-dashboards-values.yaml` — certificateAuthorities + secretMount
- `monitoring/fluent-bit/fluent-bit-collector-values.yaml` — tls.verify true + ca
- `data-services/rabbitmq/rabbitmq-cluster.yaml` — spec.tls.secretName
- `data-services/rabbitmq/rabbitmq-network-policy.yaml` — +5671/15671 (dual)
- `config/rabbitmq/rabbitmq-network-policy.yaml` — +15671 dual (NP nativa preexistente)
- `data-services/ddbb/postgres/postgresql-values.yaml` — certificates + pg_hba hostssl

**Clientes pg:**
- `repositories/gitlab/gitlab-values.yaml` — sslmode verify-full + ssl.secret/keyMapping (**NO VERIFICADO**)
- `devops-tools/sonarqube/sonarqube-values.yaml` — JDBC + extraVolumes (**NO VERIFICADO**)
- `devops-tools/nexus/nexus3-values.yaml` — JDBC + extraVolumes (**NO VERIFICADO**)
- `ddbb/postgres/pgadmin-values.yaml` — SSLMode + extraVolumes (**NO VERIFICADO**)
- `ddbb/postgres/postgres-app-init-job.yaml` — PGSSLMODE + mount CM

## 4. NO VERIFICADO / pendiente de confirmación

| Item | Qué falta verificar | Ruta si no soporta |
|---|---|---|
| trust-manager chart `0.26.0` + puertos de su CNP (webhook 6443, readiness 6060) | versión vigente y puertos reales | ajustar kustomization / `trust-manager-network-policy.yaml` |
| Istio 1.32.1 (5 charts), claves de values, label `istio.io/gateway-name` y despliegue manual del Gateway (`addresses` Hostname) | `helm show values`, docs Istio | `gatewayClassName: istio` con auto-provisionado y retirar el chart `gateway` |
| Kiali operator 1.40.0, CR (`istio_namespace`, `deployment.*`), labels `app.kubernetes.io/name: kiali` de su CNP | `helm show values kiali/kiali-operator` | ajustar `kiali-operator-values.yaml` y CNPs |
| Labels/puertos de Istio para CNPs y monitores (`app: istiod`, `app: ztunnel`, `app.kubernetes.io/name: istio-ingressgateway`; 15014/15020/15090) | `kubectl get pod --show-labels` | corregir en `prometheus-scrape-network-policy.yaml`, `istio-monitors.yaml` y CNPs de backend |
| Coexistencia Cilium ↔ istio-cni (`cni.exclusive: false`, `socketLB.hostNamespaceOnly`) | config de Cilium (no está en el repo) | ajustar Cilium antes de enrolar |
| h2 hacia argocd-server (DestinationRule `h2UpgradePolicy`) | `argocd` CLI contra el gateway | usar `--grpc-web` |
| Repos Helm `blob.istio.io` y `kiali.org` en la allowlist de argocd-repo-server | sync de las apps istio/kiali | ajustar FQDN (p. ej. redirecciones) |
| `global.psql.ssl.{secret,keyMapping}` | campos chart gitlab 10.6.3 | mount manual + `sslrootcert` en URL |
| `extraVolumes/extraVolumeMounts` | sonarqube / nexus3 / pgadmin4 | `caCerts` del chart o excepción mesh |
| `cluster.certificates.*` passthrough | chart cnpg cluster 0.9.0 | Cluster CR patch |
| Redis TLS (OT operator 0.16.9) | `spec.TLS.secretName` en el CR | propuesta en redis-standalone-values.yaml |
| SonarQube :9000 | `sonar.web.httpsPort`+keystore p12 | propuesta en sonarqube-values; mesh F6 cubre jenkins→:9000 |
| Prometheus server | `web.tlsConfig`+datasource+remote-write+self-scrape en UN sync | bloque comentado en prometheus-stack-values |
| Tempo | TLS por listener + mount de secret | propuesta en tempo-values |
| Mailpit SMTP | `MP_SMTP_TLS_*` + mount | propuesta; consumidor real = alertmanager :25 |
| Scraping HTTPS por target | mayoría de exporters NO sirven TLS | excepción por defecto, evaluar caso a caso |
| Cilium encryption | sin config en repo → off probable | N/A — capa 3 = ambient, WG descartado |
| Vault listener | **HTTP plano (tlsDisable default)** — HALLAZGO, fuera de alcance | backlog propio |

## 5. Riesgos operativos registrados

- **Config apps = wrappers `temp/101-122`** (fuera del root; `100` y `105` eliminados con Traefik; `122-config-kiali` nuevo): si `115-config-opensearch`
  está aplicada al cluster, su próximo sync pruna los docs movidos. Las apps `config-platform-tls` y `config-traefik` ya aplicadas deben borrarse a mano del cluster (prune con finalizer). El Secret `platform-ca-tls` NO es
  recurso de Argo → sobrevive; el Certificate nuevo (mismo name/ns/secretName) lo re-adopta sin rotar CA. Riesgo residual documentado.
- **Flip coordinado**: OpenSearch server+dashboards+fluent-bit van en el mismo push (sin dual-listener).
- **CNP cert-manager**: comentario "chart 1.18.2" corregido (el pin es 1.21.3); puertos sin cambios conocidos, re-verificar en F5.
- **F4 sin verificación**: `hostnossl reject` y `disableNonTLSListeners` NO se activaron (regla 4 —
  exige verificar clientes migrados en cluster antes de cerrar el plano).

## 5b. Excepciones documentadas

- **Wildcard `*.dev.lab` (regla 1):** un solo Certificate `platform-tls` en `istio-system` para todo el edge humano. Comparte blast-radius y no permite mTLS de cliente; se acepta porque el edge termina TLS en un único gateway. El resto de flujos usa un Certificate por servicio.
- **Plain vivo temporal:** RabbitMQ 5672/15672, Postgres `host` junto a `hostssl`, hasta F4. La ruta `rabbitmq.dev.lab` sigue por 15672 hasta F4.
- **Redis Insight sin basic-auth (NO SOPORTADO):** el Middleware `basicAuth` de Traefik no tiene equivalente en Gateway API/Istio. Queda protegido solo por la CNP. Propuestas: oauth2-proxy + ext_authz, auth propio de Redis Insight, o retirar la ruta externa. El Secret `redis-insight-auth` queda sin consumidor.
- **Dashboard de Traefik:** desaparece con Traefik; sin equivalente.
- **Istio-system sin default-deny ni CNP:** ztunnel/istio-cni son host-network e istiod/gateway necesitan flujos cluster-wide. La clave privada de `platform-tls` vive ahí; la autoridad CNP queda en los ns de aplicación.
- **Mailpit y Tempo/Prometheus TLS:** P2 sin soporte verificado (ver §4). Consumidor real de Mailpit: alertmanager `:25`.

## 5c. Runbook de rotación (regla 7) — todo NO VERIFICADO salvo lo indicado

`duration` 8760h y `renewBefore` 720h en los Certificates. cert-manager renueva el Secret solo; lo que cambia es si el consumidor lo recarga.

| Componente | ¿Hot-reload? | Acción en rotación |
|---|---|---|
| Gateway de Istio (`platform-tls`) | Sí probable (SDS de Envoy) | Observar; sin ventana |
| OpenSearch (`opensearch-node-tls`) | No asumido (certs montados como Secret) | Rolling restart del STS en ventana controlada |
| Postgres CNPG (`postgres-tls`) | El operador gestiona el reload (NO VERIFICADO) | Verificar en el primer ciclo de renovación |
| RabbitMQ (`rabbitmq-amqp-tls`) | NO VERIFICADO (operador) | Rolling restart planificado |
| Clientes (CA `platform-ca`) | No: leen la CA al arrancar | Rotación de CA = evento controlado: trust-manager actualiza ConfigMap/Secret y hay rolling restart de todos los clientes |
| Certs de workload del mesh | Sí (istiod, CA propia) | Automático |

## 5d. Riesgo de rotación de CA al mover recursos entre Applications

`platform-ca.yaml` (Certificate `platform-ca`, ClusterIssuer) pasó de `config/platform-tls` a la Application `cert-manager`. Si el prune de la app vieja y el adopt de la nueva se solapan, el Secret `platform-ca-tls` puede regenerarse: asumir rotación de CA, rollout de clientes y regeneración de todos los certs hoja. Mitigación: el Secret no es recurso de Argo, y el Certificate nuevo conserva name/ns/secretName. NO VERIFICADO en cluster.

## 6. Próximos pasos (post-push, en orden)

1. Push/apply cert-manager app → `kubectl get certificate -A | grep -v True` = vacío (gate F1).
2. Sync data-services + monitoring + repositories + devops-tools → verify F2/F3 (handshakes §9 del prompt).
3. Verificar campos NO VERIFICADO con `helm show values` y corregir si falla.
4. F4: `hostnossl` reject + `disableNonTLSListeners` + retirar puertos plain de CNPs.
5. Verificar edge: `kubectl get gateway,httproute -A` aceptados, `curl -k https://<host>.dev.lab` por servicio; CNPs de backend desde `istio-ingressgateway`.
6. F5 verify global → enrollment ambient namespace a namespace (notifications/headlamp primero) → `PeerAuthentication STRICT` → F7 evidencias finales.
