> **Entregable relacionado:** 1 (código fuente documentado).

Las versiones salen de [`pubspec.yaml`][pubspec] (restricción declarada), de [`pubspec.lock`][lock] (versión resuelta) y de los archivos de Gradle. «No identificada» significa que el repositorio no fija la versión.

## Lenguaje, framework y paquetes de la app

| Tecnología | Versión identificada | Propósito en el proyecto | Dónde se usa | Documentación oficial |
|---|---|---|---|---|
| Flutter | 3.47.9, canal stable. `.metadata` registra la revisión `c197ca5199`. El README pide 3.47 o superior | Framework de interfaz. Compila la app Android | Todo `lib/` | [docs.flutter.dev](https://docs.flutter.dev) |
| Dart | 3.13.7 (`sdk: ^3.13.7`) | Lenguaje de la app y de las pruebas | Todo `lib/` y `test/` | [dart.dev](https://dart.dev/guides) |
| Material 3 | Incluido en Flutter (`useMaterial3: true`) | Componentes visuales y tema claro u oscuro según el sistema | `lib/core/tema/tema_app.dart` | [Material en Flutter](https://docs.flutter.dev/ui/design/material) |
| `supabase_flutter` | `^2.18.3` → 2.18.3. Trae `supabase` 2.16.5 y `postgrest` 2.9.1 | Cliente de Supabase: inicialización, inserciones y consultas por la API REST | `lib/shared/datos/`, `lib/main.dart` | [pub.dev/packages/supabase_flutter](https://pub.dev/packages/supabase_flutter) · [Referencia Dart de Supabase](https://supabase.com/docs/reference/dart/introduction) |
| `sensors_plus` | `^7.1.1` → 7.1.1 | Streams del acelerómetro y del giroscopio con periodo de muestreo configurable | `lib/features/sensores/servicios/sensor_service.dart` | [pub.dev/packages/sensors_plus](https://pub.dev/packages/sensors_plus) |
| `geolocator` | `^14.1.2` → 14.1.2. En Android, `geolocator_android` 5.2.1 | Estado del servicio de ubicación, permisos y posición actual | `lib/features/ubicacion/servicios/location_service.dart`, `lib/features/home/servicios/detector_sensores.dart` | [pub.dev/packages/geolocator](https://pub.dev/packages/geolocator) |
| `fl_chart` | `^1.3.1` → 1.3.1 | Gráfico de líneas con la evolución de X, Y y Z | `lib/features/estadisticas/widgets/grafico_evolucion.dart` | [pub.dev/packages/fl_chart](https://pub.dev/packages/fl_chart) |
| `cupertino_icons` | `^1.0.8` → 1.0.9 | Viene de la plantilla de Flutter. No se usa en `lib/` | — | [pub.dev/packages/cupertino_icons](https://pub.dev/packages/cupertino_icons) |

## Pruebas y calidad

| Tecnología | Versión identificada | Propósito en el proyecto | Dónde se usa | Documentación oficial |
|---|---|---|---|---|
| `flutter_test` | Incluido en el SDK de Flutter | Pruebas unitarias y de widgets (113 pruebas) | `test/` | [Pruebas en Flutter](https://docs.flutter.dev/testing/overview) |
| `flutter_lints` | `^6.0.0` → 6.0.0 | Reglas de análisis estático para `flutter analyze` | `analysis_options.yaml` | [pub.dev/packages/flutter_lints](https://pub.dev/packages/flutter_lints) |
| `http` | `^1.6.0` → 1.6.0 (solo desarrollo) | `MockClient`: un servidor simulado para probar `SupabaseReadingsRepository` sin tocar la base compartida | `test/shared/datos/supabase_readings_repository_test.dart` | [pub.dev/packages/http](https://pub.dev/packages/http) |

## Backend

| Tecnología | Versión identificada | Propósito en el proyecto | Dónde se usa | Documentación oficial |
|---|---|---|---|---|
| Supabase | Servicio en la nube. El panel muestra el plan Free | Proyecto compartido por el equipo: PostgreSQL, API REST y Row Level Security | Tabla `public.sensor_readings` | [supabase.com/docs](https://supabase.com/docs) |
| PostgreSQL | No identificada (la administra Supabase) | Motor de la tabla, restricciones CHECK, índices y políticas RLS | `supabase/migrations/` | [postgresql.org/docs](https://www.postgresql.org/docs/) |
| PostgREST | No identificada (la administra Supabase) | API REST que traduce las peticiones de `supabase_flutter` a SQL | Todas las operaciones de `lib/shared/datos/` | [postgrest.org](https://postgrest.org) |
| Supabase CLI | No identificada. Es opcional | Alternativa al SQL Editor para aplicar migraciones (`supabase db push`) | [`docs/supabase_configuracion.md`][guia-supabase] | [Supabase CLI](https://supabase.com/docs/guides/cli) |

## Compilación Android

| Tecnología | Versión identificada | Propósito en el proyecto | Dónde se usa | Documentación oficial |
|---|---|---|---|---|
| Android SDK | `compileSdk` 36, `targetSdk` 36, `minSdk` 24 (Android 7.0). Son los valores por defecto de Flutter 3.47.9: `build.gradle.kts` usa `flutter.*` | Plataforma de destino | `android/app/build.gradle.kts` | [developer.android.com](https://developer.android.com/guide) |
| Android Gradle Plugin | 9.1.0 | Compilación del proyecto Android | `android/settings.gradle.kts` | [developer.android.com/build](https://developer.android.com/build) |
| Gradle | 9.3.1 (wrapper) | Sistema de compilación | `android/gradle/wrapper/gradle-wrapper.properties` | [docs.gradle.org](https://docs.gradle.org) |
| Kotlin | 2.4.0 (plugin de Gradle) | Lenguaje de `MainActivity` | `android/` | [kotlinlang.org/docs](https://kotlinlang.org/docs/home.html) |
| Java | Destino 17 (`JavaVersion.VERSION_17`, `JvmTarget.JVM_17`) | Compatibilidad de bytecode de la compilación Android | `android/app/build.gradle.kts` | [Configuración de Java en Android](https://developer.android.com/build/jdks) |

## Herramientas del equipo

| Tecnología | Versión identificada | Propósito en el proyecto | Dónde se usa | Documentación oficial |
|---|---|---|---|---|
| Git | No identificada | Control de versiones. Convenciones de ramas y commits en [`docs/convenciones.md`][convenciones] | Todo el repositorio | [git-scm.com/doc](https://git-scm.com/doc) |
| GitHub | — | Repositorio, pull requests y esta wiki | [astalberto/SensorTrack](https://github.com/astalberto/SensorTrack) | [docs.github.com](https://docs.github.com) |
| Visual Studio Code | No identificada. Es opcional | Configuraciones de ejecución «SensorTrack (env/dev.json)» y «SensorTrack (sin Supabase)» | `.vscode/launch.json` | [code.visualstudio.com/docs](https://code.visualstudio.com/docs) |
| Mermaid | La que usa GitHub | Diagramas de esta wiki | Páginas 02 y 06 | [mermaid.js.org](https://mermaid.js.org) |

## Dependencias y configuraciones críticas

Hay que revisar estos puntos cuando se actualice un paquete:

| Punto | Por qué es crítico |
|---|---|
| `Supabase.initialize(url:, publishableKey:)` en `supabase_service.dart` | La firma depende de la versión de `supabase_flutter`. Si cambia, la app no compila |
| Reintentos de lectura de `supabase` 2.16.5 | Según la [guía de Supabase del equipo][guia-supabase], esta versión ignora `retryEnabled`: sin internet, las lecturas reintentan 3 veces y el error tarda unos 7 s en aparecer |
| `SensorInterval` de `sensors_plus` | Las frecuencias de 5, 15 y 50 Hz usan `normalInterval`, `uiInterval` y `gameInterval` |
| `LocationSettings(timeLimit:)` de `geolocator` | Define la espera máxima de 20 s del GPS |
| `--dart-define` | `SUPABASE_URL`, `SUPABASE_KEY` y `CAPTURADO_POR` se fijan al compilar. Sin ellas la app arranca, pero no guarda (ver [04 Instalación](04-Instalación-y-configuración)) |
| Permiso `INTERNET` en el manifiesto principal | Sin esta línea, la APK de *release* no puede conectarse a Supabase |

No se usan paquetes de gestión de estado, inyección de dependencias ni navegación: el estado usa `ChangeNotifier` y las rutas usan `MaterialApp.routes`.

[pubspec]: https://github.com/astalberto/SensorTrack/blob/main/pubspec.yaml
[lock]: https://github.com/astalberto/SensorTrack/blob/main/pubspec.lock
[guia-supabase]: https://github.com/astalberto/SensorTrack/blob/main/docs/supabase_configuracion.md
[convenciones]: https://github.com/astalberto/SensorTrack/blob/main/docs/convenciones.md
