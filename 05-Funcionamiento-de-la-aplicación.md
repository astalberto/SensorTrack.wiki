> **Entregables relacionados:** 1 (código documentado), 3 (captura de sensores) y 6 (informe técnico). Las evidencias visuales están en [07 Evidencias y pruebas](07-Evidencias-y-pruebas).

## Resumen de funcionalidades

| # | Funcionalidad | Módulo | Feature | Pantalla |
|---|---|---|---|---|
| F1 | Pantalla principal | M1 | `home` | Home |
| F2 | Lectura del acelerómetro y el giroscopio | M2 | `sensores` | Sensores |
| F3 | Lectura de la ubicación GPS | M2 | `ubicacion` | Ubicación |
| F4 | Registro de mediciones en Supabase | M3 | `registro` | Botón «Guardar medición» en Sensores y Ubicación |
| F5 | Historial y detalle | M4 | `historial` | Historial, Registro #id |
| F6 | Estadísticas y gráfico de evolución | M5 | `estadisticas` | Estadísticas |

## Ciclo de una medición

Estas cinco secciones explican el recorrido completo de un dato. Las fichas F1 a F6 de más abajo remiten a ellas.

### Captura de datos de los sensores

**Acelerómetro y giroscopio.** `SensorService` se suscribe a `accelerometerEventStream` o a `gyroscopeEventStream` de `sensors_plus`, con el periodo de muestreo elegido:

| Opción en pantalla | Constante de `sensors_plus` | Periodo |
|---|---|---|
| 5 Hz (por defecto) | `SensorInterval.normalInterval` | 200 ms |
| 15 Hz | `SensorInterval.uiInterval` | ~67 ms |
| 50 Hz | `SensorInterval.gameInterval` | 20 ms |

- Las frecuencias son aproximadas: Android no garantiza el periodo pedido, porque depende del hardware y del fabricante.
- El acelerómetro mide en m/s² **e incluye la gravedad**. Con el teléfono quieto y boca arriba, Z vale cerca de 9,8 m/s². El giroscopio mide la velocidad de rotación en rad/s y vale cerca de 0 en reposo.
- Cada evento se convierte en una `MuestraSensor(x, y, z, momento)`. `momento` es la hora del dispositivo al llegar la muestra (`DateTime.now()`), no el `timestamp` del evento. El equipo eligió esa hora porque es la misma en todas las plataformas.
- Se lee **un sensor a la vez**, con una sola suscripción abierta.
- La suscripción se cancela al salir de la pantalla. Si la app pasa a segundo plano, se pausa y se reanuda al volver, pero solo si estaba leyendo (`AppLifecycleListener`).
- Si se cambia la frecuencia mientras se lee, la app se vuelve a suscribir, porque Android solo aplica el periodo al suscribirse.
- En Windows y otras plataformas de escritorio, el stream emite el error de inmediato en lugar de esperar datos que nunca llegan.

**GPS.** `LocationService` usa `geolocator`: primero comprueba que el servicio de ubicación esté activo y que haya permiso, y luego pide **una sola posición** (`getCurrentPosition` con `LocationAccuracy.high` y un máximo de 20 s). No hay stream ni captura continua. La hora de la medición es el `timestamp` de la posición.

**Detección en Home.** Para saber si un sensor existe, `SensorService.estaDisponible` se suscribe, espera la primera muestra hasta 2 s y cancela la suscripción. `sensors_plus` no tiene una función para listar sensores. Para el GPS, Home solo consulta si el servicio de ubicación está activado. No pide permiso.

### Procesamiento de las mediciones

| Etapa | Qué se hace | Dónde |
|---|---|---|
| Lectura | Los valores se muestran y se guardan tal como los entrega el sensor, sin filtros ni suavizado. El estado conserva solo la última muestra | `SensoresEstado` |
| Lectura para guardar | Al pulsar «Guardar medición», la última muestra (o la última posición) se convierte en una `SensorReading` con tipo, valores, `recordedAt` y `capturadoPor` | `SensoresEstado.lecturaActual()`, `UbicacionEstado.lecturaActual()` |
| Frecuencia de guardado | Una medición cada 2 s como máximo. Un guardado fallido no cuenta, y mientras hay uno en curso los toques se ignoran | `RegistroEstado` |
| Validación | Los campos deben corresponder al tipo, los números deben ser finitos, las coordenadas deben estar en rango y `capturado_por` debe tener formato válido. Son las mismas reglas que los CHECK de la base | `ValidadorLectura` |
| Serialización | `toMap()` no envía `id` y convierte `recorded_at` a UTC en formato ISO 8601 | `SensorReading` |
| Consulta | Ordena por `recorded_at` y luego por `id`, de forma descendente. Pagina de 20 en 20 y descarta filas repetidas por `id` y respuestas de filtros anteriores | `HistorialEstado` |
| Cálculos | Cuenta por tipo en la base. Calcula máximos y mínimos del acelerómetro sobre las últimas 5000 lecturas como máximo, en páginas de 500. Toma la última ubicación y una serie de 100 puntos ordenada por tiempo | `EstadisticasCalculo` |

### Visualización de los datos

| Pantalla | Cómo se muestra |
|---|---|
| Sensores | Una tarjeta por eje con el valor a 3 decimales, la unidad y una barra centrada en cero. La barra se llena con ±20 m/s² en el acelerómetro y con ±10 rad/s en el giroscopio. Debajo aparece «Leyendo · última muestra HH:MM:SS.mmm» |
| Ubicación | Latitud y longitud a 6 decimales, precisión «± N m» a 1 decimal, fecha y hora local |
| Historial | Por fila: tipo, valores resumidos (ejes a 3 decimales, o latitud y longitud a 5 decimales y precisión sin decimales), fecha y hora local, e integrante |
| Detalle | Todos los campos: ejes a 4 decimales con unidad, coordenadas a 6 decimales en grados, hora local y hora UTC guardada |
| Estadísticas | Totales, tabla de mínimos y máximos a 3 decimales, última ubicación, y gráfico de líneas con X en rojo, Y en verde y Z en azul. El eje horizontal muestra la hora |

El tema es claro u oscuro según el ajuste del sistema (Material 3, color semilla verde azulado).

### Comunicación con Supabase

Solo `lib/shared/datos/` habla con Supabase. Las features usan la interfaz `ReadingsRepository`.

1. **Inicialización.** `main.dart` llama a `SupabaseService.inicializar()`, que ejecuta `Supabase.initialize(url, publishableKey)` solo si hay URL y clave. Esta función nunca lanza: si falla, la app arranca igual.
2. **Transporte.** `supabase_flutter` envía peticiones HTTPS a la API REST de Supabase (PostgREST), sobre la tabla `sensor_readings`, con la clave pública. La base las ejecuta con el rol `anon`.
3. **Operaciones:**

| Método | Petición | Quién lo usa |
|---|---|---|
| `guardar(lectura)` | INSERT (POST) con `toMap()`, sin `id` | `registro` |
| `listar(tipo, capturadoPor, limite, desplazamiento)` | SELECT con filtros opcionales, ordenado por `recorded_at` e `id` descendentes, y paginado con `range` | `historial`, `estadisticas` |
| `obtenerPorId(id)` | SELECT de una fila (`maybeSingle`) | Detalle del historial |
| `contarPorTipo()` | Tres peticiones HEAD en paralelo con `count=exact`, una por tipo. Cuenta sin descargar filas | `estadisticas` |
| `SupabaseService.hayConexion()` | SELECT de `id` con `limit 1`, con 5 s como máximo | `home` |

4. **Tiempo máximo.** Cada operación del repositorio se corta a los 15 s.
5. **Errores.** Todo se traduce a `AppException` con un mensaje en español. Las pantallas nunca reciben excepciones de Supabase.

| Código | Categoría | Mensaje |
|---|---|---|
| `23514`, `23502`, `22P02` (CHECK, NOT NULL, tipo inválido) | `validacion` | *La base de datos rechazó la lectura: los campos no corresponden al tipo de sensor o CAPTURADO_POR no es válido.* |
| `42501` (RLS o falta de GRANT) | `permiso` | *La base de datos no permite esta operación. Revisa que la migración esté aplicada.* |
| `42P01`, `PGRST205` (tabla inexistente) | `conexion` | *La tabla sensor_readings no existe. Aplica la migración inicial.* |
| `401`, `PGRST301` (clave inválida) | `conexion` | *La clave de Supabase no es válida. Revisa SUPABASE_KEY.* |
| Tiempo agotado | `conexion` | *La base de datos tardó demasiado en responder. Revisa tu conexión a internet.* |
| Sin red, DNS, TLS | `conexion` | *No se pudo conectar con la base de datos. Revisa tu conexión a internet.* |
| NaN o infinito en la lectura | `validacion` | *La lectura tiene valores numéricos no válidos.* |
| Otro código | `conexion` | *Error de la base de datos: \<mensaje\>* |

Las pruebas de [`supabase_readings_repository_test.dart`][test-repo] comprueban estas peticiones y traducciones contra un servidor simulado.

### Almacenamiento de registros

- Cada pulsación válida de «Guardar medición» crea **una fila** en `public.sensor_readings`. Nunca se guarda cada evento del sensor.
- El acelerómetro y el giroscopio llenan `x`, `y` y `z`. El GPS llena `latitude`, `longitude` y `accuracy`. Las demás columnas quedan en `NULL`.
- `recorded_at` es la hora de la captura en UTC, no la de la inserción. La app la convierte a hora local para mostrarla.
- `id` lo genera la base. `capturado_por` sale de `CAPTURADO_POR`.
- Hay dos barreras: la app valida antes de enviar y la base aplica restricciones CHECK. Las políticas RLS solo permiten SELECT e INSERT, así que desde la app no se puede modificar ni borrar ningún registro.

La estructura completa está en [06 Base de datos – Supabase](06-Base-de-datos-Supabase).

## Fichas por funcionalidad

### F1 · Pantalla principal (M1, `home`)

1. **Nombre.** Pantalla principal (Home).
2. **Descripción.** Es la primera pantalla. Muestra el estado de la conexión con la base compartida, a nombre de qué integrante se guardan las capturas, los sensores del teléfono y el menú de módulos.
3. **Objetivo.** Saber, antes de capturar, si la app podrá guardar y qué sensores tiene el teléfono.
4. **Componentes.** `HomePage`, `HomeEstado`, `DetectorSensores`, `TarjetaConexion`, `TarjetaSensores`, `MenuNavegacion`, `SupabaseService.hayConexion`, `SensorService.estaDisponible`, `Geolocator.isLocationServiceEnabled`.
5. **Flujo.**
   1. Al abrir la pantalla, `HomeEstado.cargar()` comprueba la conexión y detecta los sensores en paralelo.
   2. Sin URL o sin clave, el estado queda en *sin configurar* y no se consulta la base.
   3. Con credenciales, el estado pasa a *comprobando* y luego a *conectado* o *sin conexión*.
   4. Los sensores se listan en orden: acelerómetro, giroscopio y GPS.
   5. Deslizar hacia abajo vuelve a cargar todo. **Reintentar** solo vuelve a comprobar la conexión.
6. **Datos de entrada.** `SUPABASE_URL`, `SUPABASE_KEY` y `CAPTURADO_POR`. También la primera muestra de cada sensor y el estado del servicio de ubicación.
7. **Procesamiento.** Hay cuatro estados de conexión: *sin configurar*, *comprobando*, *conectado* y *sin conexión*. Una consulta que falla o tarda más de 5 s cuenta como *sin conexión*. Un sensor sin muestras en 2 s, o que responde con error, cuenta como no disponible. Nada de esto lanza excepciones, y el estado no notifica si el usuario ya salió de la pantalla.
8. **Resultado esperado.** Con internet y credenciales correctas, la pantalla muestra «Conectado a Supabase», «Capturas a nombre de: \<integrante\>» y los tres sensores con ✓.
9. **Errores y limitaciones.** Sin internet, muestra «Sin conexión» con **Reintentar**. Sin credenciales, muestra «Supabase sin configurar». Sin `CAPTURADO_POR`, muestra el aviso en rojo. Para el GPS, «disponible» significa que el servicio de ubicación está activado, no que haya permiso.
10. **Evidencia.** `docs/evidencias/home_pixel8.png`: Pixel 8 sin credenciales y con los tres sensores detectados. Falta una captura del estado «Conectado».

### F2 · Lectura del acelerómetro y el giroscopio (M2, `sensores`)

1. **Nombre.** Sensores.
2. **Descripción.** Muestra en tiempo real los ejes X, Y y Z del acelerómetro (m/s²) o del giroscopio (rad/s). Tiene un selector de sensor, uno de frecuencia y los botones **Iniciar**, **Detener** y **Guardar medición**.
3. **Objetivo.** Ver cómo cambian los sensores de movimiento y guardar una medición puntual.
4. **Componentes.** `SensoresPage`, `SensoresEstado`, `SensorService`, `MuestraSensor`, `FrecuenciaMuestreo`, `TarjetaEje`, y `GuardarMedicionButton` (de `registro`).
5. **Flujo.**
   1. Elegir **Acelerómetro** o **Giroscopio**. Por defecto está el acelerómetro.
   2. Elegir 5, 15 o 50 Hz. Por defecto son 5 Hz.
   3. **Iniciar** abre la suscripción. Cada muestra actualiza las tarjetas y la hora de la última muestra.
   4. Cambiar de sensor durante la lectura pasa al sensor nuevo sin detenerse.
   5. **Detener** cierra la suscripción y conserva la última muestra, que todavía se puede guardar.
   6. **Guardar medición** envía la última muestra a F4.
   7. Al salir de la pantalla, la suscripción se cancela.
6. **Datos de entrada.** Eventos de `sensors_plus`, el sensor elegido y la frecuencia elegida.
7. **Procesamiento.** Descrito en [Captura de datos](#captura-de-datos-de-los-sensores) y en [Procesamiento](#procesamiento-de-las-mediciones).
8. **Resultado esperado.** Los valores cambian en tiempo real al mover o girar el teléfono. En reposo y boca arriba, el acelerómetro marca Z ≈ 9,8 m/s² y el giroscopio ≈ 0.
9. **Errores y limitaciones.**
   - Si el teléfono no tiene el sensor, aparece *El acelerómetro no está disponible en este dispositivo.* (o *El giroscopio…*) con **Reintentar**.
   - En escritorio, aparece *Los sensores solo funcionan en un teléfono (Android o iOS).*
   - La frecuencia es aproximada y solo se lee un sensor a la vez.
   - Los valores no se calibran ni se filtran.
   - Si se pulsa Guardar antes de Iniciar, aparece *Todavía no hay datos del sensor para guardar.*
10. **Evidencia.** Giroscopio en el Pixel 8 y en el teléfono de Josué, y acelerómetro en el teléfono de Josué. Ver [07, sección B](07-Evidencias-y-pruebas).

### F3 · Lectura de la ubicación GPS (M2, `ubicacion`)

1. **Nombre.** Ubicación.
2. **Descripción.** Lee una posición del GPS al pulsar un botón y muestra la latitud, la longitud, la precisión, la fecha y la hora. Antes de la primera captura de cada sesión, pide aceptar la política de uso de la ubicación.
3. **Objetivo.** Capturar y guardar coordenadas con consentimiento explícito y solo en primer plano.
4. **Componentes.** `UbicacionPage`, `UbicacionEstado`, `LocationService`, `UbicacionException`, `ProblemaUbicacion`, `PoliticaUbicacion`, `GuardarMedicionButton`. `MapaUbicacion` existe pero está vacío.
5. **Flujo.**
   1. El usuario pulsa **Obtener ubicación**.
   2. Si la política no se aceptó en esta sesión, aparece un diálogo con **Acepto** y **No acepto**. Si no acepta, el GPS no se lee.
   3. `LocationService` comprueba que el GPS esté activo, pide el permiso si hace falta y lee una posición.
   4. Mientras espera, la pantalla muestra «Esperando señal GPS…».
   5. Con la posición, aparecen los datos y el botón **Guardar medición**. Luego el botón principal cambia a **Actualizar ubicación**.
   6. El ícono del escudo en la barra superior vuelve a mostrar la política.
6. **Datos de entrada.** La aceptación de la política, el permiso de ubicación y la `Position` de `geolocator` (latitud, longitud, precisión y `timestamp`).
7. **Procesamiento.** Cada problema se traduce a `UbicacionException` con su categoría y una acción. `lecturaActual()` arma una `SensorReading` de tipo `gps`, sin `x`, `y` ni `z`.
8. **Resultado esperado.** Coordenadas con una precisión de pocos metros al aire libre, que se pueden guardar como un registro `gps`.
9. **Errores y limitaciones.**

   | Problema | Mensaje | Acción |
   |---|---|---|
   | GPS desactivado | *El GPS está desactivado. Actívalo para obtener la ubicación.* | **Abrir ajustes** del sistema |
   | Permiso denegado | *Se necesita permiso de ubicación para mostrar las coordenadas.* | **Reintentar** |
   | Permiso bloqueado | *El permiso de ubicación está bloqueado. Habilítalo desde los ajustes de la aplicación.* | **Abrir ajustes** de la app |
   | Sin señal en 20 s | *No se recibió señal GPS. Prueba al aire libre y reintenta.* | **Reintentar** |
   | Otro error | *No se pudo obtener la ubicación.* | **Reintentar** |

   Además: la política se vuelve a pedir cada vez que se abre la app, en interiores la señal puede no llegar, y el mapa no está implementado.
10. **Evidencia.** Captura de Ubicación en el teléfono de Josué, que coincide con el registro `id 5` de Supabase. Ver [07, secciones A y C](07-Evidencias-y-pruebas).

### F4 · Registro de mediciones en Supabase (M3, `registro`)

1. **Nombre.** Guardar medición.
2. **Descripción.** `registro` no tiene pantalla propia. Publica el widget `GuardarMedicionButton`, que Sensores y Ubicación colocan como botón flotante. El botón recibe una función que devuelve la lectura actual, así que no depende de quien lo usa.
3. **Objetivo.** Guardar una medición válida en la tabla compartida, con mensajes claros y sin duplicados por toques repetidos.
4. **Componentes.** `GuardarMedicionButton`, `RegistroEstado`, `ValidadorLectura`, `ReadingsRepository` y `SupabaseReadingsRepository`.
5. **Flujo.**
   1. Pide la lectura a `obtenerLectura()`. Si recibe `null`, avisa *Todavía no hay datos del sensor para guardar.*
   2. Comprueba que pasaron 2 s desde el último guardado. Si no, avisa *Espera N s antes de guardar otra medición.*
   3. Valida la lectura con `ValidadorLectura`.
   4. Cambia a *Guardando…* y deshabilita el botón.
   5. Llama a `ReadingsRepository.guardar`.
   6. Muestra un SnackBar: *Medición guardada.* o el error en rojo.
6. **Datos de entrada.** Una `SensorReading` con su tipo y sus valores, `recordedAt` y `capturadoPor`.
7. **Procesamiento.** Reglas de validación:

   | `sensor_type` | Debe traer | No debe traer |
   |---|---|---|
   | `accelerometer`, `gyroscope` | `x`, `y`, `z` finitos | `latitude`, `longitude`, `accuracy` |
   | `gps` | Latitud entre −90 y 90, longitud entre −180 y 180, precisión ≥ 0 | `x`, `y`, `z` |

   En todos los casos, `capturado_por` debe cumplir `^[a-z][a-z0-9_]{1,29}$`.
8. **Resultado esperado.** Una fila nueva en `sensor_readings` con los mismos valores que mostraba la pantalla, y el mensaje *Medición guardada.*
9. **Errores y limitaciones.** Los errores de conexión, permiso y validación se muestran en rojo y la app sigue funcionando. Si el usuario sale de la pantalla mientras se guarda, la operación termina igual, pero sin mensaje. Desde la app no se puede editar ni borrar un registro.
10. **Evidencia.** 8 registros en el panel de Supabase, guardados desde el teléfono de Josué. Falta una captura del SnackBar *Medición guardada.* Ver [07, sección C](07-Evidencias-y-pruebas).

### F5 · Historial y detalle (M4, `historial`)

1. **Nombre.** Historial.
2. **Descripción.** Lista las mediciones de los tres integrantes, de la más reciente a la más antigua, con filtros. Al tocar una fila, abre su detalle.
3. **Objetivo.** Consultar lo que se guardó y verificar cada campo.
4. **Componentes.** `HistorialPage`, `DetalleRegistroPage`, `HistorialEstado`, `DetalleRegistroEstado`, `HistorialConsulta`, `FiltrosHistorial`, `RegistroTile`, `formato_registro.dart` y `MensajeCentral`.
5. **Flujo.**
   1. Carga la primera página de 20 registros.
   2. Los filtros por tipo (*Todos*, *Acelerómetro*, *Giroscopio*, *GPS*) y *Solo míos* recargan la lista desde el principio.
   3. Al acercarse al final, se pide la página siguiente. También existe el botón **Cargar más**.
   4. Deslizar hacia abajo o pulsar ↻ actualiza la lista.
   5. Tocar una fila abre «Registro #id» con todos los campos.
6. **Datos de entrada.** Las filas de `sensor_readings` y el valor de `CAPTURADO_POR`, que se usa para el filtro *Solo míos*.
7. **Procesamiento.** Usa paginación por desplazamiento y descarta filas repetidas por `id`. Si el usuario cambia de filtro antes de que llegue una respuesta, esa respuesta se ignora. Las horas se convierten a hora local.
8. **Resultado esperado.** La lista coincide con la tabla de Supabase y el detalle muestra la hora local y la hora UTC guardada.
9. **Errores y limitaciones.**
   - Si falla la primera carga, muestra el mensaje y **Reintentar**.
   - Si falla una página siguiente, conserva la lista y muestra **Reintentar** al final.
   - Si no hay registros, muestra *Todavía no hay registros guardados.*, o *No hay registros con este filtro.* si hay un filtro activo.
   - Si el registro no existe, muestra *No existe el registro #id. Puede que lo hayan borrado.*
   - *Solo míos* no aparece si `CAPTURADO_POR` está vacío.
10. **Evidencia.** Captura del Historial con los 8 registros. Falta una captura del detalle. Ver [07, sección C](07-Evidencias-y-pruebas).

### F6 · Estadísticas y gráfico de evolución (M5, `estadisticas`)

1. **Nombre.** Estadísticas.
2. **Descripción.** Muestra el total de registros, el conteo por sensor, los mínimos y máximos del acelerómetro por eje, la última ubicación registrada y un gráfico de X, Y y Z en el tiempo.
3. **Objetivo.** Resumir los datos guardados por todo el equipo.
4. **Componentes.** `EstadisticasPage`, `EstadisticasEstado`, `EstadisticasCalculo` y `GraficoEvolucion` (`fl_chart`). Usa solo la interfaz `ReadingsRepository`.
5. **Flujo.**
   1. Al abrir la pantalla, se cargan en paralelo el resumen y la serie del gráfico.
   2. El selector del gráfico (Acelerómetro o Giroscopio) recarga solo la serie.
   3. Deslizar hacia abajo o pulsar ↻ recarga todo.
6. **Datos de entrada.** Los conteos por tipo, las lecturas del acelerómetro, la última lectura de GPS y las últimas 100 lecturas del sensor del gráfico.
7. **Procesamiento.** Ver [Procesamiento de las mediciones](#procesamiento-de-las-mediciones). Los datos no se filtran por integrante: incluyen a los tres.
8. **Resultado esperado.** Las cifras coinciden con consultas SQL sobre la tabla. Las consultas están en [06 Base de datos](06-Base-de-datos-Supabase).
9. **Errores y limitaciones.**
   - Si falla la conexión, muestra el mensaje y **Reintentar**.
   - El gráfico necesita al menos 2 mediciones.
   - Los máximos y mínimos se calculan en el teléfono sobre las últimas 5000 lecturas. Con más registros, pueden diferir de la consulta SQL.
10. **Evidencia.** Tres capturas: los conteos 8 = 4 + 2 + 2, los máximos y mínimos, la última ubicación y los gráficos de acelerómetro y giroscopio. Todo coincide con el panel de Supabase. Ver [07, sección C](07-Evidencias-y-pruebas).

[test-repo]: https://github.com/astalberto/SensorTrack/blob/main/test/shared/datos/supabase_readings_repository_test.dart
