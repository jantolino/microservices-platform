# Nexus Repository CE

> Documentación completa del despliegue: [`k8s/platform/components/devops-tools/nexus/README.md`](../../k8s/platform/components/devops-tools/nexus/README.md)

## Resumen

- **Chart**: `stevehipwell/nexus3` **5.27.0** (app **3.97.0**, imagen `docker.io/sonatype/nexus3`)
- **Namespace**: `devops-tools` · **Release**: `nexus3` · **Service**: `nexus3:8081`
- **Metadatos**: PostgreSQL compartido CNPG (`postgres-rw.data-services:5432/nexus`, schema `nexus`, extensión `pg_trgm` — provisionados por `postgres-app-init`)
- **Blobs**: PVC 10Gi `local-default`
- **Credenciales**: Vault `secret/data/platform/{databases,tools}/nexus` → ES → Secrets `nexus-database` y `nexus-admin-credentials`
- **Admin**: rotada por el Job `nexus3-config-*` del chart (REST API, no kubectl exec)
- **Acceso**: `kubectl -n devops-tools port-forward svc/nexus3 8081:8081` (capa config inactiva) · `https://nexus.dev.lab` cuando se reactive
- **Límites CE**: 40.000 componentes / 100.000 requests-día; sin conector Docker (contenedores → GitLab Registry)
