> **Entregables relacionados:** 1 (código documentado) y 6 (informe técnico).

## Contexto

SensorTrack es el proyecto del taller de la asignatura **Desarrollo de Plataformas Móviles**. Tres integrantes (Alberto, Josué y Cody) desarrollan una sola app Flutter y conectan sus teléfonos a **un mismo proyecto de Supabase**, con una sola tabla para todas las mediciones.

El taller se divide en cinco módulos. El equipo los repartió en seis *features*, una carpeta por funcionalidad:

| Módulo del taller | Feature | Responsable |
|---|---|---|
| M1 Pantalla principal | `home` | Alberto |
| M2 Sensores: acelerómetro y giroscopio | `sensores` | Alberto |
| M2 Sensores: GPS | `ubicacion` | Cody |
| M3 Registro en Supabase | `registro` | Josué |
| M4 Historial | `historial` | Josué |
| M5 Estadísticas | `estadisticas` | Cody |

En el taller, el GPS forma parte del módulo 2. El equipo lo separó en la feature `ubicacion` para equilibrar la carga de trabajo y porque el GPS tiene permisos y pantalla propios. El [documento de arquitectura][arquitectura] registra esta decisión como un supuesto que se debe confirmar con el docente.

## Descripción del problema

**Problema técnico.** Un teléfono mide su movimiento (acelerómetro), su rotación (giroscopio) y su posición (GPS), pero las lecturas son instantáneas. Los sensores entregan varias muestras por segundo y cada una se pierde si no se guarda. Para analizar esas mediciones hay que:

1. Leerlas en tiempo real en un dispositivo físico, porque los sensores no están disponibles en el escritorio.
2. Guardar las que interesan en una base de datos en la nube, con la hora real de la captura.
3. Consultarlas después: listarlas, ver su detalle y resumirlas en conteos, máximos, mínimos y gráficos.

**Problema de organización.** Tres personas desarrollan a la vez la misma app y escriben en la misma tabla. Si no hay reglas, todos tocan los mismos archivos y un cambio de esquema puede romper la app de los demás. La arquitectura por features y la propiedad única del esquema responden a ese problema. Están explicadas en [02 Arquitectura del sistema](02-Arquitectura-del-sistema).

## Objetivo general

Desarrollar una app Flutter que capture datos del acelerómetro, el giroscopio y el GPS en un teléfono físico, los guarde en una tabla compartida de Supabase y permita consultarlos y analizarlos en un historial y en estadísticas.

## Objetivos específicos

1. **M1.** Mostrar al abrir la app si hay conexión con la base, a nombre de quién se guardan las capturas y qué sensores tiene el teléfono.
2. **M2.** Mostrar en tiempo real los ejes X, Y y Z del acelerómetro y del giroscopio, y la latitud, la longitud, la precisión y la hora del GPS.
3. **M3.** Guardar una medición en Supabase cuando el usuario pulsa un botón, después de validarla.
4. **M4.** Listar las mediciones guardadas por los tres integrantes y mostrar el detalle de cada una.
5. **M5.** Calcular conteos por sensor, máximos y mínimos del acelerómetro, la última ubicación y un gráfico de evolución.
6. Documentar la arquitectura, el script SQL y las evidencias de funcionamiento (los siete [entregables](Home)).

## Alcance

| Incluido | No incluido |
|---|---|
| Teléfonos Android | iOS: el repositorio no tiene carpeta `ios/` |
| Acelerómetro, giroscopio y GPS | Otros sensores (magnetómetro, barómetro, etc.) |
| Guardado bajo pedido, con el botón «Guardar medición» | Guardado automático o continuo de cada muestra |
| Captura de GPS en primer plano, una lectura por pulsación | Captura en segundo plano |
| Lectura de los datos de los tres integrantes | Inicio de sesión o cuentas de usuario |
| Inserción y consulta de registros | Edición o borrado desde la app |
| Coordenadas en texto | Mapa: el widget `MapaUbicacion` existe pero está vacío (mejora opcional pendiente) |

## Decisiones que requieren confirmación del docente

| Tema | Situación | Dónde se explica |
|---|---|---|
| GPS como feature propia | Documentado como supuesto en el documento de arquitectura (sección 1) | Esta página |
| Campo `capturado_por` | No lo pide el taller. El equipo lo agregó para distinguir los datos de cada integrante | [06 Base de datos](06-Base-de-datos-Supabase) |
| `id` entero en lugar de UUID | El script del taller usa `UUID`, la tabla implementada usa `bigint`. Esta diferencia no figura en el registro de decisiones | [06 Base de datos](06-Base-de-datos-Supabase) |

[arquitectura]: https://github.com/astalberto/SensorTrack/blob/main/docs/SensorTrack_reparto_y_arquitectura_v3.md
