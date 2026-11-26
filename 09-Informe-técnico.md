> **Entregable relacionado:** 6 (informe técnico breve sobre la arquitectura y el funcionamiento).
>
> **Asignatura:** Desarrollo de Plataformas Móviles · **Integrantes:** Alberto, Josué y Cody · **Fecha:** 25/11/2026 · **Versión del código:** commit [`5cdf93c`][commit]
>
> La versión extensa, con una sección por feature redactada por su responsable y el registro completo de decisiones, está en [`docs/informe_tecnico.md`][informe-extenso].

## 1. Descripción del proyecto

SensorTrack es una app Flutter para teléfonos Android. Lee el acelerómetro, el giroscopio y el GPS, guarda las mediciones que elige el usuario en una tabla compartida de Supabase, y muestra un historial y estadísticas con los datos de los tres integrantes.

## 2. Objetivos

**General.** Capturar datos de los sensores en un dispositivo físico, almacenarlos en una base de datos en la nube y consultarlos.

**Específicos (módulos del taller):**

1. **M1:** pantalla principal con el estado de la conexión y los sensores disponibles.
2. **M2:** lectura en tiempo real del acelerómetro, del giroscopio y del GPS.
3. **M3:** registro de mediciones en Supabase.
4. **M4:** historial con detalle.
5. **M5:** estadísticas y gráfico de evolución.

## 3. Arquitectura implementada

**Arquitectura por features.** Cada módulo es una carpeta en `lib/features/` (`home`, `sensores`, `ubicacion`, `registro`, `historial`, `estadisticas`) con tres responsabilidades separadas: pantallas, estado (`ChangeNotifier`) y servicios. Lo común está en `core/` (configuración, errores, constantes y tema) y en `shared/` (el modelo `SensorReading` y el repositorio de datos).

**Reglas:**

- Las features solo se comunican por su archivo de API pública, por el modelo compartido o por el repositorio compartido.
- Las pantallas no acceden directamente a Supabase ni a los sensores.
- Los errores se traducen a `AppException`, con una categoría y un mensaje en español.

**Patrones:**

- Repositorio: la interfaz `ReadingsRepository` y su implementación `SupabaseReadingsRepository`.
- Estado con `ChangeNotifier` y `ListenableBuilder`.
- Inyección de dependencias por constructor.

No es Clean Architecture ni MVVM formal. Los diagramas están en [02 Arquitectura del sistema](02-Arquitectura-del-sistema).

## 4. Tecnologías utilizadas

Flutter 3.47.9 y Dart 3.13.7, con Material 3. `sensors_plus` 7.1.1 para el acelerómetro y el giroscopio, `geolocator` 14.1.2 para el GPS, `supabase_flutter` 2.18.3 para Supabase y `fl_chart` 1.3.1 para el gráfico. Supabase (PostgreSQL, PostgREST y RLS) como base de datos. Para las pruebas, `flutter_test` y `http` (`MockClient`). Detalle en [03 Tecnologías y herramientas](03-Tecnologías-y-herramientas).

## 5. Funcionamiento de los sensores

- **Acelerómetro y giroscopio.** `SensorService` se suscribe a los streams de `sensors_plus` a 5, 15 o 50 Hz aproximados. Lee un sensor a la vez. La suscripción se cancela al salir de la pantalla y se pausa en segundo plano. Cada muestra lleva la hora del dispositivo al llegar. Los valores se muestran sin filtrar, a 3 decimales y con una barra centrada en cero.
- **GPS.** `LocationService` lee una sola posición por pulsación (precisión alta, 20 s como máximo), después de que el usuario acepta la política de ubicación y concede el permiso. No hay captura continua ni en segundo plano.
- **Guardado bajo pedido.** El botón «Guardar medición» toma la última muestra, respeta un máximo de una medición cada 2 s y valida la lectura antes de enviarla.

Detalle en [05 Funcionamiento de la aplicación](05-Funcionamiento-de-la-aplicación).

## 6. Integración con Supabase

- Solo `lib/shared/datos/` usa el cliente de Supabase.
- La URL, la clave pública y `CAPTURADO_POR` se pasan al compilar con `--dart-define-from-file=env/dev.json`, un archivo que no se sube al repositorio.
- La app inserta y consulta por la API REST con el rol `anon`. El conteo por tipo usa peticiones HEAD, para no descargar filas.
- Cada operación tiene un tiempo máximo de 15 s. Los errores de PostgreSQL, de PostgREST y de red se traducen a mensajes en español.
- Sin credenciales o sin internet, la app arranca igual y lo informa en Home.

## 7. Estructura de la base de datos

Una tabla, `public.sensor_readings`, creada por la migración [`20261125120000_crear_sensor_readings.sql`][migracion]:

- **Columnas:** `id` (`bigint` identity, clave primaria), `sensor_type`, `x`, `y`, `z`, `latitude`, `longitude`, `accuracy`, `recorded_at` (`timestamptz`) y `capturado_por`.
- **Restricciones:** 4 CHECK (tipo válido, campos según el tipo, rangos de coordenadas y formato de `capturado_por`).
- **Índices:** 2 (por fecha, y por tipo y fecha).
- **Seguridad:** RLS con 2 políticas (SELECT e INSERT) y un `GRANT` explícito que quita UPDATE, DELETE y TRUNCATE.

Respecto del script base del taller, cambia el tipo de `id` (`UUID` → `bigint`) y se agrega `capturado_por`. Ambos cambios están pendientes de confirmar con el docente. Detalle en [06 Base de datos – Supabase](06-Base-de-datos-Supabase).

## 8. Resultados obtenidos

| Resultado | Evidencia |
|---|---|
| Análisis estático sin problemas y 113 pruebas automáticas en verde | `flutter analyze` y `flutter test` ejecutados el 25/11/2026 |
| La app funciona en dos teléfonos Android físicos | Capturas del Pixel 8 y del teléfono de Josué |
| Lectura en vivo del acelerómetro, del giroscopio y del GPS | Capturas con valores y hora de la última muestra |
| 8 mediciones guardadas en Supabase (4 de acelerómetro, 2 de giroscopio y 2 de GPS) | Captura del panel de la tabla `sensor_readings` |
| Lo que muestra la app coincide con lo guardado en la base | Historial, Estadísticas y Ubicación coinciden con las 8 filas del panel |
| Plan de pruebas en dispositivo: 6 de 15 pruebas con evidencia completa, 5 parciales y 4 pendientes | Tabla E de [07 Evidencias y pruebas](07-Evidencias-y-pruebas) |

## 9. Conclusiones técnicas

1. **La arquitectura por features permitió trabajar en paralelo.** Entre features hay solo tres dependencias, todas por la API pública: `home` → `sensores`, `sensores` → `registro` y `ubicacion` → `registro`. `registro` recibe la lectura por una función, así que no depende de quien lo usa.
2. **El repositorio con interfaz desacopla la interfaz de usuario de Supabase.** Por eso las 113 pruebas se ejecutan sin red, sin sensores y sin GPS, con fuentes y repositorios falsos.
3. **Validar dos veces da mensajes claros y datos consistentes.** La app explica el problema antes de enviar, y los CHECK de la base garantizan que ninguna versión de la app guarde filas inconsistentes.
4. **Guardar bajo pedido mantiene la tabla pequeña y verificable.** La pantalla recibe entre 5 y 50 muestras por segundo, pero solo se guarda lo que el usuario elige. Así, las 8 filas de prueba pueden revisarse una por una contra la app.
5. **Limitaciones conocidas:**
   - La frecuencia de muestreo es aproximada.
   - Los máximos y mínimos se calculan en el teléfono, con un tope de 5000 lecturas.
   - No hay soporte para iOS.
   - El esquema difiere del script del taller (falta confirmación).
   - Faltan evidencias en dispositivo (video de sensores, registros de los tres integrantes y estados de error).

[commit]: https://github.com/astalberto/SensorTrack/commit/5cdf93c1848133a28b3859e8594a24e9d14ebff2
[informe-extenso]: https://github.com/astalberto/SensorTrack/blob/main/docs/informe_tecnico.md
[migracion]: https://github.com/astalberto/SensorTrack/blob/main/supabase/migrations/20261125120000_crear_sensor_readings.sql
