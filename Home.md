# SensorTrack

App Flutter de la asignatura **Desarrollo de Plataformas Móviles**. Lee el acelerómetro, el giroscopio y el GPS del teléfono, guarda mediciones en una base de datos compartida de Supabase y muestra el historial y las estadísticas de los tres integrantes del equipo.

Esta wiki documenta el estado real del repositorio [astalberto/SensorTrack](https://github.com/astalberto/SensorTrack). Está organizada alrededor de los siete entregables del taller: cada uno tiene una página donde se explica y una ubicación en el repositorio donde se puede verificar.

## Entregables del taller

| # | Entregable | Estado | Página de la wiki | Ubicación en el repositorio |
|---|---|---|---|---|
| 1 | Código fuente completo del proyecto Flutter en GitHub, bien documentado | ✅ Completo | [02 Arquitectura](https://github.com/astalberto/SensorTrack/wiki/02-Arquitectura-del-sistema) · [03 Tecnologías](https://github.com/astalberto/SensorTrack/wiki/03-Tecnologías-y-herramientas) · [04 Instalación](https://github.com/astalberto/SensorTrack/wiki/04-Instalación-y-configuración) · [05 Funcionamiento](https://github.com/astalberto/SensorTrack/wiki/05-Funcionamiento-de-la-aplicación) | [`lib/`][lib] · [`test/`][test] · [`README.md`][readme] · [`docs/`][docs] |
| 2 | Evidencias de la aplicación ejecutándose en un dispositivo físico | 🟡 Parcial | [07 Evidencias y pruebas](https://github.com/astalberto/SensorTrack/wiki/07-Evidencias-y-pruebas), sección A | [`docs/evidencias/`][evidencias] · [`docs/images/`][images] |
| 3 | Evidencia de la captura de los sensores | 🟡 Parcial | [07 Evidencias y pruebas](https://github.com/astalberto/SensorTrack/wiki/07-Evidencias-y-pruebas), sección B | [`docs/evidencias/`][evidencias] · [`docs/images/`][images] |
| 4 | Evidencia de los registros almacenados en Supabase | 🟡 Parcial | [07 Evidencias y pruebas](https://github.com/astalberto/SensorTrack/wiki/07-Evidencias-y-pruebas), sección C | [`docs/images/Captura Base de Datos.png`][captura-bd] |
| 5 | Script SQL de creación de la tabla | ✅ Completo | [06 Base de datos – Supabase](https://github.com/astalberto/SensorTrack/wiki/06-Base-de-datos-Supabase) | [`supabase/migrations/20261125120000_crear_sensor_readings.sql`][migracion] |
| 6 | Informe técnico breve sobre la arquitectura y el funcionamiento | ✅ Redactado | [09 Informe técnico](https://github.com/astalberto/SensorTrack/wiki/09-Informe-técnico) | [`docs/informe_tecnico.md`][informe] (versión extensa) |
| 7 | Demostración práctica de la aplicación al docente | ⏳ Guía lista, demostración pendiente | [10 Demostración del proyecto](https://github.com/astalberto/SensorTrack/wiki/10-Demostración-del-proyecto) | — |

✅ completo · 🟡 hay evidencia, falta completar · ⏳ pendiente

### Qué falta para cerrar cada entregable

| # | Pendiente | Responsable sugerido |
|---|---|---|
| 1 | Nada bloqueante. | — |
| 2 | Captura de Home con «Conectado a Supabase», del detalle de un registro y de los estados de error (sin internet, permiso de ubicación denegado). Confirmar el modelo del teléfono de Josué. | Los tres |
| 3 | Video corto moviendo y girando el teléfono, planificado en el [documento de arquitectura][arquitectura] (sección 9). | Alberto |
| 4 | Registros de `alberto` y `cody`: los 8 registros actuales son de `josue`. Captura de las políticas RLS o del resultado de las consultas de verificación. | Josué |
| 5 | Confirmar con el docente las diferencias con el script base del taller: `id` entero en lugar de UUID y el campo `capturado_por`. Ver [06 Base de datos](https://github.com/astalberto/SensorTrack/wiki/06-Base-de-datos-Supabase). | Josué |
| 6 | Anotar los resultados de las pruebas en dispositivo físico. Exportarlo a PDF si el docente lo pide como archivo. | Alberto |
| 7 | Acordar el orden y los responsables de la demostración y ensayarla. | Los tres |

## Alcance de la aplicación

| Módulo | Pantalla | Qué hace | Responsable |
|---|---|---|---|
| M1 | Home | Estado de conexión con la base, sensores disponibles y menú | Alberto |
| M2 | Sensores | Acelerómetro y giroscopio en tiempo real | Alberto |
| M2 | Ubicación | Latitud, longitud, precisión y hora del GPS | Cody |
| M3 | Botón «Guardar medición» | Valida la lectura y la guarda en Supabase | Josué |
| M4 | Historial | Lista paginada con filtros y detalle de cada medición | Josué |
| M5 | Estadísticas | Conteos, máximos y mínimos, última ubicación y gráfico de evolución | Cody |

**No incluido en esta versión:** mapa de la ubicación (el widget existe pero está vacío), compilación para iOS (el repositorio no tiene carpeta `ios/`), captura en segundo plano, inicio de sesión, y edición o borrado de registros desde la app.

## Tecnologías principales

Flutter 3.47.9 · Dart 3.13.7 · `supabase_flutter` 2.18.3 · `sensors_plus` 7.1.1 · `geolocator` 14.1.2 · `fl_chart` 1.3.1 · Supabase (PostgreSQL y API REST). Detalle en [03 Tecnologías y herramientas](https://github.com/astalberto/SensorTrack/wiki/03-Tecnologías-y-herramientas).

## Estado del proyecto

Situación al 25/11/2026, sobre el commit [`5cdf93c`][commit] de `main`:

- Las seis features del mapa de módulos están implementadas.
- `flutter analyze` no reporta problemas y las **113 pruebas automáticas** pasan.
- La app se ejecutó en dos teléfonos Android físicos: un Pixel 8 (Alberto) y el teléfono de Josué.
- La tabla `sensor_readings` de Supabase tiene 8 registros de prueba: 4 de acelerómetro, 2 de giroscopio y 2 de GPS.
- Lo pendiente está en la tabla de entregables.

## Equipo

| Integrante | Features | Responsabilidades transversales |
|---|---|---|
| Alberto | `home`, `sensores` | Shell de la app (`main.dart`, `app/`), `core/`, convenciones y coordinación de entregables |
| Josué | `registro`, `historial` | Proyecto de Supabase, migraciones, RLS y `lib/shared/datos/` |
| Cody | `ubicacion`, `estadisticas` | Permisos de ubicación y gráficos |

## Páginas de la wiki

| Página | Contenido |
|---|---|
| [01 Introducción y objetivos](https://github.com/astalberto/SensorTrack/wiki/01-Introducción-y-objetivos) | Contexto, problema, objetivos y alcance |
| [02 Arquitectura del sistema](https://github.com/astalberto/SensorTrack/wiki/02-Arquitectura-del-sistema) | Arquitectura por features, componentes, dependencias y diagramas |
| [03 Tecnologías y herramientas](https://github.com/astalberto/SensorTrack/wiki/03-Tecnologías-y-herramientas) | Versiones, propósito y documentación oficial |
| [04 Instalación y configuración](https://github.com/astalberto/SensorTrack/wiki/04-Instalación-y-configuración) | Ejecutar el proyecto desde cero, credenciales, permisos y problemas frecuentes |
| [05 Funcionamiento de la aplicación](https://github.com/astalberto/SensorTrack/wiki/05-Funcionamiento-de-la-aplicación) | Captura, procesamiento, visualización y almacenamiento, funcionalidad por funcionalidad |
| [06 Base de datos – Supabase](https://github.com/astalberto/SensorTrack/wiki/06-Base-de-datos-Supabase) | Script SQL, estructura, restricciones, RLS y flujo de datos |
| [07 Evidencias y pruebas](https://github.com/astalberto/SensorTrack/wiki/07-Evidencias-y-pruebas) | Dispositivo físico, sensores, registros en Supabase y pruebas automáticas |
| [08 Manual de usuario](https://github.com/astalberto/SensorTrack/wiki/08-Manual-de-usuario) | Guía paso a paso para usar la app |
| [09 Informe técnico](https://github.com/astalberto/SensorTrack/wiki/09-Informe-técnico) | Síntesis de arquitectura y funcionamiento |
| [10 Demostración del proyecto](https://github.com/astalberto/SensorTrack/wiki/10-Demostración-del-proyecto) | Guion de la demostración al docente |

## Mantenimiento de esta wiki

La wiki describe el commit indicado en el pie de página. Cuando cambie el repositorio, actualiza estas páginas:

| Si cambia… | Actualiza |
|---|---|
| `supabase/migrations/` (migración nueva) | 06 (script completo y estructura), 09 |
| `pubspec.yaml` o `pubspec.lock` | 03, 04 |
| `lib/features/` o `lib/shared/` | 02, 05, 08 |
| `env/ejemplo.json` o `lib/core/config/supabase_config.dart` | 04 |
| `android/app/src/main/AndroidManifest.xml` | 04 (permisos) |
| Mensajes de error en el código | 04 (problemas frecuentes), 08 |
| Evidencias nuevas en `docs/` | 07 y la tabla de entregables de esta página |

[lib]: https://github.com/astalberto/SensorTrack/tree/main/lib
[test]: https://github.com/astalberto/SensorTrack/tree/main/test
[readme]: https://github.com/astalberto/SensorTrack/blob/main/README.md
[docs]: https://github.com/astalberto/SensorTrack/tree/main/docs
[evidencias]: https://github.com/astalberto/SensorTrack/tree/main/docs/evidencias
[images]: https://github.com/astalberto/SensorTrack/tree/main/docs/images
[captura-bd]: https://github.com/astalberto/SensorTrack/blob/main/docs/images/Captura%20Base%20de%20Datos.png
[migracion]: https://github.com/astalberto/SensorTrack/blob/main/supabase/migrations/20261125120000_crear_sensor_readings.sql
[informe]: https://github.com/astalberto/SensorTrack/blob/main/docs/informe_tecnico.md
[arquitectura]: https://github.com/astalberto/SensorTrack/blob/main/docs/SensorTrack_reparto_y_arquitectura_v3.md
[commit]: https://github.com/astalberto/SensorTrack/commit/5cdf93c1848133a28b3859e8594a24e9d14ebff2
