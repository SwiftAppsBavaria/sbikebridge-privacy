# Política de privacidad de sBikeBridge

Última actualización: 2026-12-09

## Resumen

sBikeBridge funciona en tu Mac. No hay cuentas, ni conexión a la nube, ni servicios de análisis, ni publicidad. Tus salidas, recorridos y ajustes se quedan en tu Mac. La app solo se conecta a Internet para tres cosas: la visualización del mapa con Mapas de Apple, la carga de datos de elevación y —solo si lo activas— la búsqueda de lugares de Apple para poner nombre a los recorridos. Con tus propios mapas sin conexión y sin datos de elevación de Internet, nada sale de tu Mac. Todo ello se describe a continuación.

## Qué datos procesa la app

- **Salidas de tu ciclocomputador.** Cuando tu dispositivo Garmin o Bryton aparece como disco por USB y has dado acceso una vez en el cuadro de diálogo de apertura, la app lee las grabaciones (recorrido, tiempos, altitud, frecuencia cardiaca, cadencia, potencia) y las copia en tu biblioteca de salidas.
- **Archivos que importas** (FIT, GPX, TCX y otros) y **fotos** que asocias a una salida. La app no accede a ningún archivo sin tu selección; macOS lo impone mediante el App Sandbox.
- **Datos GPS para fotos.** Cuando asignas a unas fotos la posición de una salida, la app escribe la posición, la altitud y la hora GPS en copias de las fotos; en los originales, solo si así lo eliges.
- **Lo que introduces en «Mi perfil» y «Mis bicis»** (por ejemplo, peso, año de nacimiento, bicis). Solo se usa para el análisis en tu Mac, como la potencia estimada.

## Qué guarda la app en tu Mac

- **La biblioteca de salidas** en la carpeta que elegiste para ella: las salidas, sus notas, palabras clave y adjuntos, tus bicis, las comparaciones y los recorridos conocidos detectados. Mientras la biblioteca está abierta, contiene además un pequeño archivo de bloqueo con el nombre de tu ordenador, para que dos ordenadores no escriban a la vez en la misma biblioteca.
- **Ajustes, copias de seguridad de los ajustes de los dispositivos y cachés** en el contenedor protegido de la app. Las cachés (recorridos simplificados para la comparación y la búsqueda) pueden volver a generarse en cualquier momento.
- **Datos de elevación**, si los cargas, en la carpeta que elegiste para ellos.
- **El permiso de macOS para volver a abrir tu biblioteca, tus mapas y tus dispositivos en el siguiente inicio.** Se guardan las rutas de las carpetas, no su contenido.

Todo ello se elimina cuando borras la app, su contenedor y tu biblioteca.

## Conexiones a Internet

**Visualización del mapa con Mapas de Apple.** Con Mapas de Apple como fuente del mapa, la app carga teselas de mapa de la zona que estás viendo. Apple recibe la solicitud de esa zona, no tu salida completa ni ninguna información sobre qué recorridos haces. Si en los ajustes eliges tus propios **mapas sin conexión**, no se carga ningún mapa de Internet.

**Datos de elevación.** Para la corrección de altitud y para las fotos situadas junto al track, la app puede usar un modelo de elevación. Carga las partes que faltan de los «Terrain Tiles», de uso libre, en Amazon Web Services. Solo se transmite el nombre de una tesela —un cuadrado de 1° × 1°, unos 100 × 100 km—, no los lugares de tus salidas ni de tus fotos. Los datos solo se cargan si has elegido una carpeta para el modelo de elevación, y en ese caso
- al asignar datos GPS a fotos y en la corrección de altitud de una salida, cada vez después de preguntarte,
- en «Ajustes» › «Mapa», al pulsar un botón,
- sin preguntarte solo si has activado la corrección de altitud al importar y, con ella, «Cargar automáticamente las teselas que falten».

A partir de entonces, el modelo de elevación funciona sin Internet.

**Sugerencias de nombres para recorridos.** En «Ajustes» › «General» eliges de dónde proceden los nombres de tus recorridos conocidos: solo a mano, de los mapas sin conexión (ambos sin Internet) o de los mapas sin conexión y, fuera de ellos, de la búsqueda de lugares de Apple. Solo con la tercera opción la app envía a Apple **puntos sueltos** de un recorrido sin nombre —el punto de giro y, si hace falta, la salida, la llegada y el punto más alto— y recibe a cambio nombres de lugares. No se transmiten tracks, tiempos ni otros datos; cada sugerencia se aplica solo después de que la confirmes. Si los mapas sin conexión están elegidos como fuente del mapa, la app nunca consulta a Apple.

A Mapas de Apple y a la búsqueda de lugares se aplica la política de privacidad de Apple; según Apple, esas solicitudes no se asocian a tu ID de Apple (Apple ID). A los datos de elevación se aplica el aviso de privacidad de Amazon Web Services. Como en cualquier conexión a Internet, el servicio correspondiente ve la dirección IP de tu conexión.

## Permisos

- **Archivos y carpetas que seleccionas**: biblioteca, importaciones, fotos, mapas, datos de elevación y tu ciclocomputador como disco. La app no tiene acceso a otros archivos.
- **Acceso a la red (saliente)**: solo para las conexiones descritas arriba. La app no contacta con ninguna otra dirección y no informa de nada.

## Sin cesión de datos, sin análisis

No hay publicidad, ni servicios de análisis, ni informes de fallos a terceros, ni cuentas. La app no comparte tus salidas con nadie; solo cuando exportas tú mismo se crea un archivo del que dispones tú.

## Contacto

Andreas Heiligtag · support@swiftappsbavaria.com
