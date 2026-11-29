# Nexus Repository CE (componente devops-tools)

Nexus Repository **Community Edition** 3.97.0 (chart `stevehipwell/nexus3` 5.27.0), desplegado sobre el cluster CNPG compartido `postgres` y gestionado por Vault + ESO.

## Límites de Nexus CE

- **40.000 componentes** totales y **100.000 requests/día**. Superado cualquiera de los dos, Nexus **pausa la ingesta** de componentes nuevos (lo almacenado sigue legible).
- **No usar como pull-through cache de imágenes de contenedores** — para eso está el registry de GitLab. Nexus queda para artefactos de lenguaje (Maven/npm/PyPI) y proxies. No hay conector Docker (puerto 8083 no expuesto).

## Arquitectura

- **Metadatos**: PostgreSQL compartido (`postgres-rw.data-services:5432`), database `nexus`, schema `nexus`, extensión `pg_trgm` — provisionados por el Job PostSync `postgres-app-init` (requisito oficial Sonatype).
- **Blobs**: PVC de 10Gi del StatefulSet (`local-default`, `retainDeleted`/`retainScaled`). Backup = snapshot del PVC + backup CNPG.
- **Datastore** por env: `NEXUS_DATASTORE_NEXUS_JDBCURL/USERNAME/PASSWORD` (método oficial Sonatype). **No** declarar `NEXUS_SECURITY_*` en `env:` — el chart ya las inyecta desde `rootPassword.secret`.

## Credenciales (Vault → ESO)

| Path Vault | ES → Secret | Uso |
|---|---|---|
| `secret/data/platform/databases/nexus` (`password`) | `nexus-db-credentials` (data-services) → `nexus-database` (devops-tools) | rol `nexus` del postgres compartido |
| `secret/data/platform/tools/nexus` (`adminPassword`) | `nexus-admin-credentials` (devops-tools) | admin inicial |

La contraseña de admin la rota el **Job `nexus3-config-<rev>` del chart** (`rootPassword.secret` + `config.enabled: true`) vía REST API del Service `nexus3:8081` — sin `kubectl exec`, sin kube-apiserver. Si se regenera el secret en Vault, el Job re-aplica en el siguiente sync.

## Decisiones

- BD compartida, no cluster dedicado (patrón gitlab/sonarqube).
- Netpols en `components/` (1 fichero, 3 docs: NP + CNP pod + CNP config-job). Selectores verificados del chart: `name=nexus3`, `instance=nexus3`, `component=repository|config-job`.
- Sin conector Docker 8083. Si se activa: `service.additionalPorts` + IngressRoute dedicada + reglas extra en `nexus-network-policy.yaml` y `traefik-to-nexus`.
- `metrics.enabled: false`: ServiceMonitor preparado en `config/nexus/` — verificar antes de reactivar si CE expone `/metrics` en 8081 (alternativa `/service/metrics/prometheus`) o documentar preparado-sin-target.
- Recursos explícitos en sidecars `tail-*-log` (×3), inits y config-job: sin ellos el LimitRange inyectaría 1000m/2Gi c/u y rompería el ResourceQuota.

## Checklist post-instalación (manual/API, no GitOps)

- Crear repos proxy: `maven-public` → `https://repo1.maven.org/maven2/`, `npm-public` → `https://registry.npmjs.org/`, `pypi-public` → `https://pypi.org/` (upstreams ya allowlisteados en la CNP del pod).
- Crear hosted `maven-releases` / `npm-releases` vía `POST /service/rest/v1/repositories`.
- Deshabilitar *anonymous access*.
- Apuntar Jenkins y `settings.xml` a `nexus.dev.lab` (cuando se reactive la capa config) o al Service `nexus3:8081`.

## Obtener la contraseña

```bash
kubectl get secret nexus-admin-credentials -n devops-tools \
  -o jsonpath='{.data.admin-password}' | base64 -d
```

## Acceso

- Mientras la capa config esté inactiva (wrapper en `bootstrap/temp/`):
  `kubectl -n devops-tools port-forward svc/nexus3 8081:8081` → `http://localhost:8081` (`admin` + password de Vault).
- Cuando se reactive: `https://nexus.dev.lab` (IngressRoute + TLSStore `*.dev.lab` en `config/nexus/`).

## Upgrade

- Subir `version` del chart junto a su `appVersion`; la BD migra sola.
- **Nunca** regenerar `secret/platform/databases/nexus` en un upgrade: el rol perdería la contraseña vigente (el Job la re-aplica, pero cualquier drift temporal tumba el pod).
