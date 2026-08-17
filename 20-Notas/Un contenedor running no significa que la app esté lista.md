---
tipo: concepto
tech: [docker, aspnet-core]
tema: [observabilidad, deployment]
estado: procesado
valor: 5
fecha: 2026-08-15
aliases: [liveness vs readiness, readiness probe]
---

# Un contenedor running no significa que la app esté lista

Que el proceso esté vivo (contenedor `running`, PID activo) solo dice que
**arrancó**, no que pueda **atender peticiones**. La app puede estar en pie pero
sin conexión a la base de datos, sin haber terminado de calentar la caché o
esperando una dependencia externa. Por eso el estado del proceso no es señal
suficiente de salud, y hacen falta dos preguntas distintas:

- **Liveness (¿está vivo?):** ¿el proceso responde o está colgado/en deadlock?
  Si falla, la respuesta correcta es **reiniciar** el contenedor.
- **Readiness (¿está listo?):** ¿puede *ahora mismo* servir tráfico con todas
  sus dependencias operativas (p. ej. SQL Server alcanzable)? Si falla, la
  respuesta correcta **no** es reiniciar, sino **dejar de rutear tráfico** a
  esa instancia hasta que se recupere.

Confundirlas causa fallos silenciosos: el orquestador ve el contenedor
`running`, lo marca sano y le manda peticiones que la app aún no puede atender,
devolviendo errores a los usuarios. Un readiness check que verifique las
dependencias reales (una conexión efectiva a la BD, no solo el proceso) cierra
ese hueco.

## Cuándo aplica

- Al desplegar en Docker/Kubernetes o detrás de Nginx como reverse proxy.
- Cuando la app depende de servicios externos que pueden tardar o caerse
  independientemente del proceso (SQL Server, colas, APIs).
- Al diseñar el endpoint `/health`: separar liveness de readiness en vez de un
  único chequeo genérico.

## Fuentes

- [[Testing Database Connectivity with EF Core]]
