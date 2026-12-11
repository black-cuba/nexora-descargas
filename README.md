# NEXORA Finanzas — Descargas

Página pública de descarga de **NEXORA Finanzas** para Android.

## Publicación automática

1. Los cambios se integran en `main` de `black-cuba/NEXORA-Finanzas`.
2. GitHub Actions compila y verifica el APK firmado.
3. El workflow crea el release público en este repositorio con la etiqueta `finanzas-v<version>`.
4. La página detecta el release más reciente y muestra automáticamente la versión, el tamaño y el enlace de descarga.

El workflow del repositorio privado necesita el secreto `NEXORA_DEPLOY_TOKEN` con permisos para publicar releases en este repositorio.

## Página

https://black-cuba.github.io/nexora-descargas/

La página presenta únicamente NEXORA Finanzas y usa el icono oficial de la aplicación.
