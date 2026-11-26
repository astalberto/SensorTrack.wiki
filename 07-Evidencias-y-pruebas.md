> **Entregables relacionados:** 2 (app en dispositivo físico), 3 (captura de sensores) y 4 (registros en Supabase).

Todas las capturas son reales y están en el repositorio. Las imágenes de esta página se cargan desde la rama `main`. Lo que falta está marcado como **pendiente** al final de cada sección.

## Inventario de evidencias

| # | Archivo en el repositorio | Categoría | Dispositivo | Hora local (UTC−5) | Qué demuestra |
|---|---|---|---|---|---|
| 1 | [`docs/evidencias/home_pixel8.png`][f1] | A | Pixel 8 (Alberto) | 19:06 | La app abre en un teléfono físico sin credenciales y detecta los tres sensores |
| 2 | [`docs/evidencias/sensores_giroscopio_pixel8.png`][f2] | A, B | Pixel 8 (Alberto) | 19:06:23.745 | Giroscopio leyendo en vivo a 5 Hz |
| 3 | [`docs/images/WhatsApp Image … 7.37.54 PM (1).jpeg`][f3] | A, B | Teléfono de Josué | 19:36:31.567 | Giroscopio leyendo en vivo |
| 4 | [`docs/images/WhatsApp Image … 7.37.53 PM (3).jpeg`][f4] | A, B | Teléfono de Josué | 19:36:38.692 | Acelerómetro leyendo en vivo |
| 5 | [`docs/images/WhatsApp Image … 7.37.54 PM (2).jpeg`][f5] | A, B | Teléfono de Josué | 19:36:23 | Posición GPS capturada, que luego se guardó como el registro `id 5` |
| 6 | [`docs/images/WhatsApp Image … 7.37.53 PM (2).jpeg`][f6] | A, C | Teléfono de Josué | 19:37 | Historial con los 8 registros guardados |
| 7 | [`docs/images/WhatsApp Image … 7.37.53 PM (1).jpeg`][f7] | A, C | Teléfono de Josué | 19:37 | Estadísticas: conteos, máximos y mínimos, y última ubicación |
| 8 | [`docs/images/WhatsApp Image … 7.37.53 PM.jpeg`][f8] | A, C | Teléfono de Josué | 19:37 | Gráfico de evolución del acelerómetro |
| 9 | [`docs/images/WhatsApp Image … 7.37.52 PM.jpeg`][f9] | A, C | Teléfono de Josué | 19:37 | Gráfico de evolución del giroscopio |
| 10 | [`docs/images/Captura Base de Datos.png`][f10] | C | Panel de Supabase (navegador) | Registros de 19:35 a 19:37 | Tabla `sensor_readings` con 8 filas, tipos de columna y 2 políticas RLS |

Las capturas 3 a 9 se compartieron por WhatsApp, y el nombre de cada archivo es la hora en que se recibió. La hora de la evidencia es la que se ve en la barra de estado o en la pantalla.

## A. Aplicación ejecutándose en un dispositivo físico

### Dispositivos

| Dispositivo | Integrante | Sistema | Fuente de la identificación |
|---|---|---|---|
| Google Pixel 8 | Alberto | Android 17 | [`docs/plan_alberto.md`][plan]. Las capturas miden 1080 × 2400, la resolución del Pixel 8 |
| Teléfono de Josué | Josué | Android. El repositorio no tiene carpeta `ios/`, así que no se puede compilar para iPhone | Modelo y versión: **pendiente de confirmar** |

### Pantallas capturadas

| Home (Pixel 8) | Ubicación | Historial | Estadísticas |
|---|---|---|---|
| <img src="https://raw.githubusercontent.com/astalberto/SensorTrack/main/docs/evidencias/home_pixel8.png" alt="Home en Pixel 8 sin credenciales, con acelerómetro, giroscopio y GPS disponibles" width="200"> | <img src="https://raw.githubusercontent.com/astalberto/SensorTrack/main/docs/images/WhatsApp%20Image%202026-11-25%20at%207.37.54%20PM%20%282%29.jpeg" alt="Ubicación con latitud -3.987406, longitud -79.199096 y precisión 14.5 m" width="200"> | <img src="https://raw.githubusercontent.com/astalberto/SensorTrack/main/docs/images/WhatsApp%20Image%202026-11-25%20at%207.37.53%20PM%20%282%29.jpeg" alt="Historial con 8 registros de josue" width="200"> | <img src="https://raw.githubusercontent.com/astalberto/SensorTrack/main/docs/images/WhatsApp%20Image%202026-11-25%20at%207.37.53%20PM%20%281%29.jpeg" alt="Estadísticas: total 8, acelerómetro 4, giroscopio 2, GPS 2" width="200"> |
| Arranque sin credenciales: «Supabase sin configurar», aviso de `CAPTURADO_POR` y los tres sensores disponibles | Lectura GPS con la política aceptada y el botón «Guardar medición» | Lista de mediciones con tipo, valores, hora local e integrante | Resumen calculado desde la base compartida |

Funcionalidades que se demuestran en un teléfono real: arranque, detección de sensores, lectura de los tres sensores, guardado (8 registros en la base), historial y estadísticas.

**Pendiente:**

- Home con «Conectado a Supabase» y «Capturas a nombre de: …». La captura actual es de una ejecución sin credenciales.
- Pantalla de detalle de un registro.
- Diálogo de la política de ubicación.
- Estados de error: sin internet (Home y Guardar) y permiso de ubicación denegado.
- Modelo y versión de Android del teléfono de Josué.

## B. Captura de los sensores

| Giroscopio (Pixel 8) | Giroscopio (Josué) | Acelerómetro (Josué) |
|---|---|---|
| <img src="https://raw.githubusercontent.com/astalberto/SensorTrack/main/docs/evidencias/sensores_giroscopio_pixel8.png" alt="Giroscopio en Pixel 8: X 0.507, Y 0.355, Z -3.124 rad/s" width="220"> | <img src="https://raw.githubusercontent.com/astalberto/SensorTrack/main/docs/images/WhatsApp%20Image%202026-11-25%20at%207.37.54%20PM%20%281%29.jpeg" alt="Giroscopio: X 0.888, Y -0.589, Z -0.476 rad/s" width="220"> | <img src="https://raw.githubusercontent.com/astalberto/SensorTrack/main/docs/images/WhatsApp%20Image%202026-11-25%20at%207.37.53%20PM%20%283%29.jpeg" alt="Acelerómetro: X -3.427, Y -0.213, Z 11.743 m/s²" width="220"> |

### Valores obtenidos

| Sensor | Dispositivo | Hora de la muestra | X | Y | Z | Unidad | Frecuencia |
|---|---|---|---|---|---|---|---|
| Giroscopio | Pixel 8 | 19:06:23.745 | 0.507 | 0.355 | −3.124 | rad/s | 5 Hz |
| Giroscopio | Josué | 19:36:31.567 | 0.888 | −0.589 | −0.476 | rad/s | 5 Hz |
| Acelerómetro | Josué | 19:36:38.692 | −3.427 | −0.213 | 11.743 | m/s² | 5 Hz |

| Sensor | Dispositivo | Hora | Latitud | Longitud | Precisión |
|---|---|---|---|---|---|
| GPS | Josué | 25/11/2026 19:36:23 | −3.987406 | −79.199096 | ± 14.5 m |

En las tres capturas de sensores, el estado es «Leyendo · última muestra …» y el botón visible es **Detener**: la suscripción estaba activa en el momento de la captura.

### Descripción de las mediciones

- **Acelerómetro (m/s², incluye la gravedad).** Con el teléfono quieto y boca arriba, Z vale cerca de 9,8 y X e Y cerca de 0. En la captura 4, Z = 11.743 supera la gravedad, lo que indica aceleración además de la gravedad, y X = −3.427 indica inclinación o movimiento sobre el eje X.
- **Giroscopio (rad/s).** Mide la velocidad de rotación sobre cada eje y vale cerca de 0 en reposo. En el Pixel 8, Z = −3.124 rad/s corresponde a un giro rápido sobre el eje perpendicular a la pantalla, de aproximadamente media vuelta por segundo (3.124 / 2π ≈ 0.5).
- **GPS.** La precisión de ± 14.5 m es el radio de incertidumbre que informa Android para esa posición.

### Verificación de que los datos cambian según las condiciones de captura

1. **Distintos momentos y distintos giros.** El giroscopio pasa de Z = −3.124 (Pixel 8, girando) a Z = −0.476 (teléfono de Josué).
2. **Mediciones guardadas.** Los cuatro registros de acelerómetro (sección C) tienen X entre −5.568 y 2.614, mientras Z se mantiene entre 7.194 y 9.108. Es lo esperado al inclinar el teléfono: la gravedad se reparte entre los ejes Z y X.
3. **Serie en el tiempo.** El gráfico de Estadísticas (captura 8) dibuja esos cuatro registros entre 19:35:07 y 19:37:03 y muestra cómo cambian X, Y y Z.

**Pendiente:**

- Video corto (30 s o menos) con el teléfono quieto, luego en movimiento, luego girando, para el acelerómetro y el giroscopio. Lo pide el plan de pruebas (sección 9 del [documento de arquitectura][arquitectura]) y es la única evidencia que muestra el cambio en tiempo real.
- Un par de capturas del mismo sensor en reposo y en movimiento, en el mismo teléfono.

## C. Registros almacenados en Supabase

<img src="https://raw.githubusercontent.com/astalberto/SensorTrack/main/docs/images/Captura%20Base%20de%20Datos.png" alt="Panel de Supabase: tabla public.sensor_readings con 8 registros" width="100%">

**Qué se ve en el panel:**

- Proyecto `Taller_Grupal`, *Table Editor*, tabla `public.sensor_readings` y «2 RLS policies».
- Columnas con sus tipos: `id int8`, `sensor_type text`, `x`, `y`, `z float8`, `latitude`, `longitude`, `accuracy float8`, `recorded_at timestamptz` y `capturado_por text`. Coinciden con el [script implementado](06-Base-de-datos-Supabase).
- 8 registros (`id` del 1 al 8): 4 de `accelerometer`, 2 de `gyroscope` y 2 de `gps`, todos con `capturado_por = josue`.
- `recorded_at` está en UTC: 2026-11-26 00:35–00:37, que equivale al 25/11/2026 de 19:35 a 19:37 en hora local (UTC−5).
- Las columnas que no corresponden al tipo están en `NULL`, como exige el CHECK `sensor_readings_campos_por_tipo`.

### Correspondencia entre el panel y la app

El panel muestra los valores con todos sus decimales y el Historial los redondea a 3 (ejes) o 5 (coordenadas):

| `id` | `sensor_type` | `recorded_at` en el panel (UTC) | Historial (hora local) | Valores en el panel | Valores en el Historial |
|---|---|---|---|---|---|
| 1 | accelerometer | 00:35:07.800 | 19:35:07 | 2.6142…, 0.3928…, 8.7197… | X 2.614 · Y 0.393 · Z 8.720 |
| 2 | gyroscope | 00:35:22.330 | 19:35:22 | 0.2695…, 0.1882…, 0.0624… | X 0.270 · Y 0.188 · Z 0.062 |
| 3 | gyroscope | 00:35:29.554 | 19:35:29 | 0.0295…, 0.9042…, 0.0125… | X 0.030 · Y 0.904 · Z 0.013 |
| 4 | gps | 00:36:05.602 | 19:36:05 | −3.9873994, −79.1990934, 16.1599… | Lat −3.98740 · Lon −79.19909 · ±16 m |
| 5 | gps | 00:36:23.996 | 19:36:23 | −3.9874064, −79.1990962, 14.5229… | Lat −3.98741 · Lon −79.19910 · ±15 m |
| 6 | accelerometer | 00:36:53.980 | 19:36:53 | −5.5679…, 0.2531…, 8.2170… | X −5.568 · Y 0.253 · Z 8.217 |
| 7 | accelerometer | 00:37:00.046 | 19:37:00 | 1.8876…, 1.2386…, 9.1077… | X 1.888 · Y 1.239 · Z 9.108 |
| 8 | accelerometer | 00:37:03.713 | 19:37:03 | −5.5085…, −1.6321…, 7.1937… | X −5.509 · Y −1.632 · Z 7.194 |

### Correspondencia entre el panel y Estadísticas

| Dato en Estadísticas | Valor en la app | Cálculo sobre el panel | ¿Coincide? |
|---|---|---|---|
| Total de registros | 8 | 8 filas | ✅ |
| Acelerómetro / Giroscopio / GPS | 4 / 2 / 2 | `id` 1, 6, 7, 8 / 2, 3 / 4, 5 | ✅ |
| X mínimo / máximo | −5.568 / 2.614 | `id 6` / `id 1` | ✅ |
| Y mínimo / máximo | −1.632 / 1.239 | `id 8` / `id 7` | ✅ |
| Z mínimo / máximo | 7.194 / 9.108 | `id 8` / `id 7` | ✅ |
| Mediciones usadas | «Calculado sobre 4 mediciones» | 4 filas de `accelerometer` | ✅ |
| Última ubicación | −3.987406, −79.199096, ± 14.5 m, 19:36:23 | `id 5` | ✅ |

### Cadena completa de un registro (GPS, `id 5`)

| 1. Captura en la app | 2. Guardado en Supabase | 3. Consulta en Historial | 4. Resumen en Estadísticas |
|---|---|---|---|
| Ubicación: −3.987406, −79.199096, ± 14.5 m, 19:36:23 | Fila 5: `gps`, −3.9874064, −79.1990962, 14.5229…, `00:36:23.996+00`, `josue` | GPS · Lat −3.98741 · Lon −79.19910 · ±15 m · 19:36:23 · josue | Última ubicación: −3.987406, −79.199096, ± 14.5 m, 25/11/2026 19:36:23 |

### Gráficos de evolución

| Acelerómetro | Giroscopio |
|---|---|
| <img src="https://raw.githubusercontent.com/astalberto/SensorTrack/main/docs/images/WhatsApp%20Image%202026-11-25%20at%207.37.53%20PM.jpeg" alt="Gráfico de evolución del acelerómetro con 4 puntos entre 19:35:07 y 19:37:03" width="240"> | <img src="https://raw.githubusercontent.com/astalberto/SensorTrack/main/docs/images/WhatsApp%20Image%202026-11-25%20at%207.37.52%20PM.jpeg" alt="Gráfico de evolución del giroscopio con 2 puntos entre 19:35:22 y 19:35:29" width="240"> |
| 4 puntos (`id` 1, 6, 7, 8) entre 19:35:07 y 19:37:03 | 2 puntos (`id` 2 y 3) entre 19:35:22 y 19:35:29 |

**Pendiente:**

- Registros de `alberto` y `cody`. El checklist de entrega del documento de arquitectura pide registros de cada `sensor_type` y de cada integrante.
- Resultado de las consultas de verificación de [06 Base de datos](06-Base-de-datos-Supabase) (políticas, permisos, restricciones e índices), como captura o texto.
- Resultado de la consulta de conteo por tipo e integrante:

  ```sql
  select sensor_type, capturado_por, count(*)
  from sensor_readings
  group by sensor_type, capturado_por
  order by sensor_type, capturado_por;
  ```

- Una secuencia que muestre la correspondencia directa con los sensores de movimiento: la pantalla Sensores justo antes de guardar, el mensaje *Medición guardada.* y la fila nueva en el panel. Las capturas 3 y 4 son de lecturas que no se guardaron.

## D. Pruebas automáticas

Se ejecutaron el 25/11/2026 sobre el commit [`5cdf93c`][commit], con Flutter 3.47.9:

```text
$ flutter analyze
No issues found!

$ flutter test
All tests passed!   (113 pruebas, 0 fallos)
```

| Área | Archivos | Pruebas | Qué verifican |
|---|---|---|---|
| home | `home_estado_test.dart`, `widget_test.dart` | 13 | Estados de conexión, tiempo límite, detección de sensores, aviso de `CAPTURADO_POR`, arranque de la app con y sin conexión |
| sensores | `sensor_service_test.dart`, `sensores_estado_test.dart`, `sensores_page_test.dart` | 24 | Streams e intervalos, traducción de errores, iniciar y detener, cambio de sensor y frecuencia, pausa en segundo plano, ninguna suscripción activa al salir |
| ubicacion | `ubicacion_estado_test.dart` | 4 | No captura sin aceptar la política, lectura GPS, permiso bloqueado, sin señal |
| registro | `validador_lectura_test.dart`, `registro_estado_test.dart`, `guardar_medicion_button_test.dart`, `contrato_sensores_test.dart`, `contrato_ubicacion_test.dart` | 32 | Reglas de validación, límite de 2 s, mensajes del botón, y que las lecturas de sensores y de ubicación pasen la validación de `registro` |
| historial | `historial_estado_test.dart`, `historial_page_test.dart` | 15 | Paginación de 20, filtros, «Solo míos», errores con reintento, respuestas antiguas, sin filas repetidas, detalle |
| estadisticas | `estadisticas_calculo_test.dart` | 7 | Máximos y mínimos, conteos, recorrido de todas las páginas, orden temporal, pantalla y errores |
| datos compartidos | `supabase_readings_repository_test.dart` | 18 | Peticiones a PostgREST (POST sin `id`, filtros, orden, rango, HEAD por tipo), traducción de errores, `hayConexion`, `toMap` y `fromMap` |

Las pruebas no usan los sensores reales, el GPS ni Supabase. Usan dobles de prueba: [`fuente_falsa.dart`][fuente] (muestras de sensor), [`repositorio_en_memoria.dart`][memoria] y [`repositorio_falso.dart`][falso] (repositorios en memoria), y `MockClient` del paquete `http` (servidor simulado).

## E. Plan de pruebas en dispositivo físico: estado

Es el plan de la sección 9 del [documento de arquitectura][arquitectura], contrastado con las evidencias anteriores:

| Feature | Prueba | Resultado esperado | Estado según las evidencias |
|---|---|---|---|
| home | Abrir con y sin internet | Estado correcto, sin cierres | 🟡 Solo sin credenciales (Pixel 8). Faltan «conectado» y «sin internet» |
| home | Ver sensores disponibles | Lista los sensores del dispositivo | ✅ Pixel 8: acelerómetro, giroscopio y GPS |
| sensores | Mover el dispositivo | X, Y, Z cambian en tiempo real | 🟡 Capturas con valores distintos. Falta el video |
| sensores | Girar el dispositivo | Cambian los valores del giroscopio | 🟡 Capturas del Pixel 8 y de Josué. Falta el video |
| sensores | Salir y volver a la pantalla | No quedan suscripciones activas | 🟡 La prueba automática pasa (`sensores_page_test.dart`). En teléfono, pendiente |
| registro | Guardar con conexión | Registro con campos correctos y `capturado_por` | ✅ 8 filas en el panel con `capturado_por = josue` |
| registro | Guardar sin conexión | Error claro y la app sigue funcionando | ⏳ Sin evidencia en teléfono. La prueba automática pasa |
| registro | Guardar varias veces seguidas | Se respeta la frecuencia | ⏳ Sin evidencia en teléfono. La prueba automática pasa |
| historial | Abrir la lista | Muestra registros de los tres integrantes | 🟡 Funciona, pero solo hay registros de `josue` |
| historial | Seleccionar un registro | Muestra el detalle completo | ⏳ Sin captura. La prueba automática pasa |
| ubicacion | Permiso concedido | Latitud, longitud, precisión y hora | ✅ Captura 5 |
| ubicacion | Permiso denegado | Mensaje y opción de reintentar | ⏳ Sin evidencia en teléfono |
| estadisticas | Comparar conteos | Coinciden con la tabla | ✅ 8 = 4 + 2 + 2, igual que en el panel |
| estadisticas | Máximos y mínimos del acelerómetro | Coinciden con los datos guardados | ✅ Coinciden con las 4 filas del panel |
| estadisticas | Gráfico de evolución | Mediciones en orden temporal | ✅ Capturas 8 y 9 |

## Cómo agregar una evidencia

1. Haz la captura sin notificaciones ni datos personales en pantalla. Activa *No molestar* antes de empezar.
2. Guárdala en `docs/evidencias/` con un nombre descriptivo, por ejemplo `supabase_registros_tres_integrantes.png`, y súbela con un PR.
3. Agrega una fila al inventario de esta página, enlázala en la sección A, B o C y actualiza la tabla de entregables de [Inicio](Home).

[f1]: https://github.com/astalberto/SensorTrack/blob/main/docs/evidencias/home_pixel8.png
[f2]: https://github.com/astalberto/SensorTrack/blob/main/docs/evidencias/sensores_giroscopio_pixel8.png
[f3]: https://github.com/astalberto/SensorTrack/blob/main/docs/images/WhatsApp%20Image%202026-11-25%20at%207.37.54%20PM%20%281%29.jpeg
[f4]: https://github.com/astalberto/SensorTrack/blob/main/docs/images/WhatsApp%20Image%202026-11-25%20at%207.37.53%20PM%20%283%29.jpeg
[f5]: https://github.com/astalberto/SensorTrack/blob/main/docs/images/WhatsApp%20Image%202026-11-25%20at%207.37.54%20PM%20%282%29.jpeg
[f6]: https://github.com/astalberto/SensorTrack/blob/main/docs/images/WhatsApp%20Image%202026-11-25%20at%207.37.53%20PM%20%282%29.jpeg
[f7]: https://github.com/astalberto/SensorTrack/blob/main/docs/images/WhatsApp%20Image%202026-11-25%20at%207.37.53%20PM%20%281%29.jpeg
[f8]: https://github.com/astalberto/SensorTrack/blob/main/docs/images/WhatsApp%20Image%202026-11-25%20at%207.37.53%20PM.jpeg
[f9]: https://github.com/astalberto/SensorTrack/blob/main/docs/images/WhatsApp%20Image%202026-11-25%20at%207.37.52%20PM.jpeg
[f10]: https://github.com/astalberto/SensorTrack/blob/main/docs/images/Captura%20Base%20de%20Datos.png
[plan]: https://github.com/astalberto/SensorTrack/blob/main/docs/plan_alberto.md
[arquitectura]: https://github.com/astalberto/SensorTrack/blob/main/docs/SensorTrack_reparto_y_arquitectura_v3.md
[commit]: https://github.com/astalberto/SensorTrack/commit/5cdf93c1848133a28b3859e8594a24e9d14ebff2
[fuente]: https://github.com/astalberto/SensorTrack/blob/main/test/features/sensores/fuente_falsa.dart
[memoria]: https://github.com/astalberto/SensorTrack/blob/main/test/helpers/repositorio_en_memoria.dart
[falso]: https://github.com/astalberto/SensorTrack/blob/main/test/features/estadisticas/repositorio_falso.dart
