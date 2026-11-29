# Flujo de credenciales de la plataforma

Regla de oro: **ninguna credencial en Git**. Fuente única: Vault. Este documento describe el ciclo de vida completo de una credencial en la plataforma.

## Arquitectura del flujo

```
bootstrap.sh (semilla) ──► Vault (fuente única)
                              │
                              ▼
              External Secrets Operator (ESO)
              ClusterSecretStore: vault-backend
                              │
                              ▼
                 Secret de Kubernetes (namespace destino)
                              │
                              ▼
        values.yaml (existingSecret / secretKeyRef) ──► Componente
```

## 1. Semilla: `bootstrap.sh`

- Genera contraseñas **aleatorias** y las siembra en Vault **solo si no existen** (idempotente).
- Las claves de unseal de Vault se guardan en `k8s/.secrets/` (ignorado por Git).
- Excepción temporal: ArgoCD (el Redis embebido y la clave admin inicial los genera el propio chart).

## 2. Fuente única: Vault

Rutas KV v2 (`secret/data/platform/...`):

| Ruta | Propiedades | Consumidores |
|------|-------------|--------------|
| `secret/data/platform/databases/postgres` | `password` | GitLab, Nexus, SonarQube, pgAdmin |
| `secret/data/platform/databases/redis` | `password` | Redis standalone, GitLab |
| `secret/data/platform/databases/nexus` | `password` | Nexus |
| `secret/data/platform/tools/nexus` | `adminPassword` | Nexus |
| `secret/data/platform/tools/rabbitmq` | `default_user`, `default_pass` | (reservado; hoy el operador genera credenciales) |
| `secret/data/platform/tools/grafana` | `adminPassword` | Grafana |

## 3. Sincronización: External Secrets Operator

Cada `ExternalSecret` (en `k8s/platform/config/<componente>/`) lee de Vault mediante el `ClusterSecretStore` `vault-backend` y crea un Secret de Kubernetes con `creationPolicy: Owner` y `refreshInterval: 15m`.

| ExternalSecret | Namespace | Secret generado | Claves |
|----------------|-----------|-----------------|--------|
| `gitlab-redis-auth` | repositories | `gitlab-redis-auth` | `password` |
| `redis-auth` | data-services | `redis-auth` | `password` |
| `gitlab-postgres-password` | repositories | `gitlab-postgres-password` | `password` |
| `nexus-database` | devops-tools | `nexus-database` | `db-username`, `db-password` |
| `nexus-admin-credentials` | devops-tools | `nexus-admin-credentials` | `admin-password` |
| `pgadmin-secrets` | data-services | `pgadmin-secrets` | `PGADMIN_DEFAULT_PASSWORD` |

## 4. Consumo: values.yaml

Los values de los charts **nunca** contienen contraseñas; referencian Secrets:

```yaml
# Ejemplo: Nexus (env + secretKeyRef)
env:
  - name: NEXUS_DATASTORE_NEXUS_USERNAME
    valueFrom:
      secretKeyRef: { name: nexus-database, key: db-username }
  - name: NEXUS_DATASTORE_NEXUS_PASSWORD
    valueFrom:
      secretKeyRef: { name: nexus-database, key: db-password }

# Ejemplo: Jaeger v2 (env var + ${env:} en config)
jaeger:
  extraEnv:
    - name: ELASTIC_PASSWORD
      valueFrom:
        secretKeyRef:
          name: elasticsearch-master-elastic-password
          key: elastic-password
```

## Casos especiales

- **Elasticsearch**: el chart elastic auto-genera `elasticsearch-master-elastic-password` (sin Vault). Jaeger lo consume vía `secretKeyRef`.
- **RabbitMQ**: sin `default_user`/`default_pass` en el CR, el operador genera credenciales aleatorias en el Secret `rabbitmq-default-user` (namespace `data-services`). Un ExternalSecret no puede inyectar en `additionalConfig` del CR.
- **Redis standalone**: Secret `redis-auth` creado por el ExternalSecret `redis-es.yaml` del componente (`secret/data/platform/databases/redis`). GitLab consume el mismo path vía su propio ExternalSecret.
- **Redis embebido de ArgoCD**: password generada por el Job `argocd-redis-secret-init` del chart en el Secret `argocd-redis` (no pasa por Vault; solo lo usa ArgoCD).
- **Vault**: la propia plataforma se autogestiona; unseal keys solo en `k8s/.secrets/`.

## Verificación

```bash
# Estado de los ExternalSecrets
kubectl get externalsecrets -A

# Secret sincronizado
kubectl get secret nexus-database -n devops-tools -o jsonpath='{.data.db-password}' | base64 -d
```
