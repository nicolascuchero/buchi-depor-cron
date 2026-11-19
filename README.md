# buchi-depor-cron

El reloj del clima de Buchi Depor: cada 10 minutos le pide a la app que evalúe
la probabilidad de lluvia o tormenta en el club y, si el cierre automático del
tenis está prendido, que actúe (ver `lib/cierrePorLluvia.ts` en el repo de la app).

- `vigilar.yml`: cada 10 minutos llama a `/api/clima/vigilar` con la clave
  `CLAVE_VIGILANCIA` (un secreto de este repo; la app guarda solo su huella).
  GitHub puede atrasar las corridas programadas unos minutos.
- `mantener-activo.yml`: una vez por mes anota la fecha en `ultimo-latido.txt`.
  GitHub apaga las tareas programadas de los repos públicos que pasan 60 días
  sin cambios; este commit lo evita.

Es público para que las corridas no gasten minutos de GitHub Actions (en los
repos privados, cada 10 minutos pasa los gratuitos). No tiene código ni datos
del club: solo la dirección de la app, que ya es pública.

Para cambiar la clave: generar una nueva, cargarla en el secreto
`CLAVE_VIGILANCIA` y poner su huella SHA-256 en
`src/app/api/clima/vigilar/route.ts` de la app.
