# Parking — manifiestos NO desplegables

Este directorio contiene ficheros **aparcados**: manifiestos y configuración que
forman parte del repositorio como referencia, pero que **no deben desplegarse** en
el clúster.

## Qué va aquí

- Recursos retirados temporalmente que podrían reutilizarse (ej. rutas, políticas
  o componentes en espera de una decisión pendiente).
- Material de contingencia o depuración que no debe entrar en el flujo GitOps.
- Copias de trabajo de manifiestos mientras se decide su ubicación definitiva.

## Reglas

- **Nada de lo que esté en este directorio se aplica**: ningún `kustomization.yaml`
  ni Application de ArgoCD debe referenciarlo. Si un fichero sale de aquí, se
  mueve a su ruta definitiva — no se enlaza desde `parking/`.
- **No es un depósito de basura**: si un manifiesto deja de ser útil de forma
  definitiva, se borra; `parking/` no es un cementerio histórico.
- **Fecha y motivo**: al aparcar algo, añade un comentario en la cabecera del YAML
  (o una nota al final de este README) con la fecha y el motivo del aparcado.
