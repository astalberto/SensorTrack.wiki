> **Entregables relacionados:** 1 (código documentado) y 6 (informe técnico).

## Arquitectura implementada

La app usa una **arquitectura por features** (*feature-first*): cada funcionalidad del taller es una carpeta en [`lib/features/`][features] con sus pantallas, su estado y sus servicios. Lo que comparten varias features vive en `core/` (configuración, errores, constantes y tema) y en `shared/` (el modelo de datos y el acceso a Supabase).

Dentro de cada feature, el código se separa en tres responsabilidades:

| Responsabilidad | Carpeta | Qué contiene | Ejemplo en `sensores` |
|---|---|---|---|
| Presentación | `pantallas/`, `widgets/` | `StatefulWidget` que crea su estado, lo escucha con `ListenableBuilder` y lo libera en `dispose()` | `SensoresPage`, `TarjetaEje` |
| Estado | `estado/` | `ChangeNotifier` con el estado de la pantalla y la lógica de presentación | `SensoresEstado` |
| Servicios | `servicios/` | Acceso a sensores, GPS o datos, y cálculos propios de la feature | `SensorService` |

Cada feature publica lo que otras pueden usar en un único archivo de entrada (`home.dart`, `sensores.dart`, `registro.dart`…). El resto es interno.

### Patrones utilizados

| Patrón | Dónde | Cómo se aplica |
|---|---|---|
| Repositorio | `lib/shared/datos/` | Las features dependen de la interfaz `ReadingsRepository`. La única implementación real es `SupabaseReadingsRepository` |
| Estado con `ChangeNotifier` | `estado/` de cada feature | Un `ChangeNotifier` por pantalla, sin paquetes de gestión de estado: Provider, Bloc y Riverpod no están en `pubspec.yaml` |
| Inyección de dependencias por constructor | Estados y servicios | Cada dependencia tiene un valor real por defecto. Las pantallas aceptan `crearEstado` para que las pruebas usen fuentes falsas |
| API pública por feature | `features/<nombre>/<nombre>.dart` | Exporta con `export ... show` solo las clases que otras features necesitan |

**Lo que no es.** No es Clean Architecture: no hay capa de dominio ni casos de uso, y las features llaman directamente a la interfaz del repositorio. Tampoco es MVC. El estado (`ChangeNotifier`) cumple un papel parecido al de un ViewModel, pero el proyecto no lo llama MVVM.

## Justificación

Las decisiones están registradas en la sección 8 del [documento de arquitectura][arquitectura] y en la sección 10 del [informe técnico extenso][informe]:

| Tema | Decisión | Alternativa descartada | Motivo |
|---|---|---|---|
| Organización | Por features, con API pública por feature | Carpetas globales de modelos, vistas y controladores | Cada integrante trabaja en sus propias carpetas y hay menos conflictos |
| Acceso a datos | Repositorio con interfaz en `shared/datos/` | Llamar a Supabase desde las pantallas | Permite probar con repositorios falsos y no acopla la interfaz a Supabase |
| Estado | `ChangeNotifier` propio de cada feature | Bloc, Riverpod | Curva de aprendizaje baja |
| Base de datos | Una tabla y un proyecto compartidos | Un proyecto por integrante | Simplifica el historial y las estadísticas de los tres |
| Escritura | Solo INSERT desde la app | INSERT, UPDATE y DELETE | Un integrante no puede alterar los datos de otro |
| Frecuencia de guardado | Solo cuando el usuario pulsa «Guardar medición» | Guardar cada evento del sensor | Evita miles de registros innecesarios |

## Componentes y responsabilidades

### Componentes transversales

| Componente | Archivo | Responsabilidad | Responsable |
|---|---|---|---|
| Arranque | [`lib/main.dart`][main] | Inicializa Supabase. Si falla, la app arranca igual | Alberto |
| Shell | [`lib/app/app.dart`][app] | `MaterialApp`, tema claro y oscuro, tabla de rutas | Alberto |
| Rutas | [`lib/app/rutas.dart`][rutas] | `/`, `/sensores`, `/ubicacion`, `/historial`, `/historial/detalle`, `/estadisticas` | Alberto |
| Configuración | [`lib/core/config/supabase_config.dart`][config] | Lee `SUPABASE_URL`, `SUPABASE_KEY` y `CAPTURADO_POR` con `String.fromEnvironment` | Josué |
| Tipos de sensor | [`lib/core/constantes/tipos_sensor.dart`][tipos] | Enum `TipoSensor` (`accelerometer`, `gyroscope`, `gps`) con etiqueta en español y unidad | Alberto |
| Errores | [`lib/core/errores/app_exception.dart`][errores] | `AppException` con categoría (`conexion`, `permiso`, `sensor`, `validacion`) y mensaje en español | Alberto |
| Tema | [`lib/core/tema/tema_app.dart`][tema] | Material 3 con color semilla verde azulado (`Colors.teal`) | Alberto |
| Modelo | [`lib/shared/modelos/sensor_reading.dart`][modelo] | `SensorReading`: una fila de `sensor_readings`, con `toMap()` y `fromMap()` | Los tres |
| Interfaz de datos | [`lib/shared/datos/readings_repository.dart`][repo] | `guardar`, `listar`, `obtenerPorId`, `contarPorTipo` | Josué |
| Implementación de datos | [`lib/shared/datos/supabase_readings_repository.dart`][repo-supa] | Consultas a `sensor_readings`, tiempo máximo de 15 s y traducción de errores a `AppException` | Josué |
| Cliente | [`lib/shared/datos/supabase_service.dart`][servicio] | Inicializa el cliente y comprueba la conexión en 5 s como máximo | Josué |

### Features

| Feature | Pantalla | Estado | Servicios | Publica |
|---|---|---|---|---|
| `home` | `HomePage` | `HomeEstado` | `DetectorSensores` | `HomePage`, `HomeEstado`, `EstadoConexion`, `DisponibilidadSensor` |
| `sensores` | `SensoresPage` | `SensoresEstado` | `SensorService` | `SensoresPage`, `SensorService` |
| `ubicacion` | `UbicacionPage` | `UbicacionEstado` | `LocationService` | `UbicacionPage`, `UbicacionEstado`, `LocationService`, `UbicacionException` |
| `registro` | — (solo un botón) | `RegistroEstado` | `ValidadorLectura` | `GuardarMedicionButton` |
| `historial` | `HistorialPage`, `DetalleRegistroPage` | `HistorialEstado`, `DetalleRegistroEstado` | `HistorialConsulta` | `HistorialPage`, `DetalleRegistroPage` |
| `estadisticas` | `EstadisticasPage` | `EstadisticasEstado` | `EstadisticasCalculo` | `EstadisticasPage`, `EstadisticasEstado`, `EstadisticasCalculo` |

## Estructura de directorios

```
SensorTrack/
├── lib/                      código de la app (48 archivos .dart)
├── test/                     15 archivos de prueba y 3 de ayuda (fuentes y repositorios falsos)
├── supabase/migrations/      script SQL de la tabla (migración 001)
├── docs/                     documentación del equipo y evidencias
├── env/ejemplo.json          plantilla de credenciales (env/dev.json no se sube)
├── android/                  proyecto Android: permisos en app/src/main/AndroidManifest.xml
├── web/, windows/            plataformas generadas por Flutter; no se usan en el taller
├── .vscode/launch.json       configuraciones de ejecución con y sin credenciales
├── pubspec.yaml              dependencias
└── analysis_options.yaml     reglas de análisis (flutter_lints)
```

```
lib/
├── main.dart
├── app/
│   ├── app.dart
│   └── rutas.dart
├── core/
│   ├── config/supabase_config.dart
│   ├── constantes/tipos_sensor.dart
│   ├── errores/app_exception.dart
│   └── tema/tema_app.dart
├── shared/
│   ├── modelos/sensor_reading.dart
│   └── datos/
│       ├── readings_repository.dart
│       ├── supabase_readings_repository.dart
│       └── supabase_service.dart
└── features/
    ├── home/
    │   ├── home.dart
    │   ├── estado/home_estado.dart
    │   ├── servicios/detector_sensores.dart
    │   ├── pantallas/home_page.dart
    │   └── widgets/  menu_navegacion · tarjeta_conexion · tarjeta_sensores
    ├── sensores/
    │   ├── sensores.dart
    │   ├── estado/sensores_estado.dart
    │   ├── servicios/sensor_service.dart
    │   ├── pantallas/sensores_page.dart
    │   └── widgets/tarjeta_eje.dart
    ├── ubicacion/
    │   ├── ubicacion.dart
    │   ├── estado/ubicacion_estado.dart
    │   ├── servicios/location_service.dart
    │   ├── pantallas/ubicacion_page.dart
    │   └── widgets/  mapa_ubicacion (vacío) · politica_ubicacion
    ├── registro/
    │   ├── registro.dart
    │   ├── estado/registro_estado.dart
    │   ├── servicios/validador_lectura.dart
    │   └── widgets/guardar_medicion_button.dart
    ├── historial/
    │   ├── historial.dart
    │   ├── estado/  historial_estado · detalle_registro_estado
    │   ├── servicios/historial_consulta.dart
    │   ├── pantallas/  historial_page · detalle_registro_page
    │   └── widgets/  filtros_historial · formato_registro · mensaje_central · registro_tile
    └── estadisticas/
        ├── estadisticas.dart
        ├── estado/estadisticas_estado.dart
        ├── servicios/estadisticas_calculo.dart
        ├── pantallas/estadisticas_page.dart
        └── widgets/grafico_evolucion.dart
```

Las pruebas siguen la misma ruta que el código: las de `lib/features/sensores/` están en `test/features/sensores/`.

## Relaciones y dependencias

Reglas de dependencia, tomadas de la sección 2.1 del documento de arquitectura:

1. Una feature no importa archivos internos de otra. Solo usa `core/`, `shared/` o la API pública de la otra feature.
2. Las pantallas no hablan con Supabase ni con los sensores. Lo hacen los servicios de la feature o el repositorio compartido.
3. Solo `lib/shared/datos/` usa el cliente de Supabase.
4. Las suscripciones a streams se cancelan al salir de la pantalla que las abrió.

Dependencias reales entre carpetas, revisadas en los `import` del código:

```mermaid
flowchart TD
    main["main.dart"] --> app["app/ · shell y rutas"]
    main --> datos["shared/datos"]
    app --> home["home"]
    app --> sensores["sensores"]
    app --> ubicacion["ubicacion"]
    app --> historial["historial"]
    app --> estadisticas["estadisticas"]
    home -->|"sensores.dart · SensorService"| sensores
    sensores -->|"registro.dart · GuardarMedicionButton"| registro["registro"]
    ubicacion -->|"registro.dart · GuardarMedicionButton"| registro
    home -.->|"app/rutas.dart"| app
    home --> datos
    registro --> datos
    historial --> datos
    estadisticas --> datos
    datos --> supa[("Supabase")]
```

- Las tres dependencias entre features pasan por el archivo de API pública: `home` → `sensores.dart`, `sensores` → `registro.dart` y `ubicacion` → `registro.dart`.
- Todas las features usan `core/` y el modelo `SensorReading` de `shared/modelos/`. Esas flechas se omiten para no saturar el diagrama.
- `home` importa `app/rutas.dart` para su menú (línea punteada). Es la única dependencia de una feature hacia el shell, y la sección 2.1 no la contempla.
- `registro` no conoce a `sensores` ni a `ubicacion`. Recibe la lectura por una función (`obtenerLectura`), así que no depende de quien la usa.

## Diagrama general de arquitectura

```mermaid
flowchart TB
    subgraph Telefono["Teléfono Android · app Flutter"]
        subgraph UI["Presentación"]
            HP["HomePage"]
            SP["SensoresPage"]
            UP["UbicacionPage"]
            HIP["HistorialPage y DetalleRegistroPage"]
            EP["EstadisticasPage"]
            GB["GuardarMedicionButton"]
        end
        subgraph EST["Estado · ChangeNotifier"]
            HE["HomeEstado"]
            SE["SensoresEstado"]
            UE["UbicacionEstado"]
            RE["RegistroEstado"]
            HIE["HistorialEstado y DetalleRegistroEstado"]
            EE["EstadisticasEstado"]
        end
        subgraph SER["Servicios de las features"]
            DS["DetectorSensores"]
            SS["SensorService"]
            LS["LocationService"]
            VL["ValidadorLectura"]
            HC["HistorialConsulta"]
            EC["EstadisticasCalculo"]
        end
        subgraph SH["Datos compartidos · shared/datos"]
            RR["ReadingsRepository · interfaz"]
            SRR["SupabaseReadingsRepository"]
            SSV["SupabaseService"]
        end
        subgraph PK["Paquetes"]
            SPLUS["sensors_plus"]
            GEO["geolocator"]
            SUPA["supabase_flutter"]
        end
    end
    subgraph Nube["Supabase · nube"]
        API["API REST · PostgREST"]
        DB[("PostgreSQL · sensor_readings")]
    end
    HP --> HE
    HE --> DS
    HE --> SSV
    DS --> SS
    DS --> GEO
    SP --> SE
    SE --> SS
    SS --> SPLUS
    UP --> UE
    UE --> LS
    LS --> GEO
    SP --> GB
    UP --> GB
    GB --> RE
    RE --> VL
    RE --> RR
    HIP --> HIE
    HIE --> HC
    HC --> RR
    EP --> EE
    EE --> EC
    EC --> RR
    SRR -. implementa .-> RR
    SRR --> SUPA
    SSV --> SUPA
    SUPA -- HTTPS --> API
    API --> DB
```

## Flujo de información: de la captura al almacenamiento

Ejemplo con el acelerómetro. El giroscopio sigue el mismo camino. El GPS cambia solo la captura: `UbicacionEstado` pide una posición a `LocationService` (geolocator) y arma una `SensorReading` de tipo `gps`. Desde «Guardar medición» el recorrido es el mismo.

```mermaid
sequenceDiagram
    actor U as Usuario
    participant SP as SensoresPage
    participant SE as SensoresEstado
    participant SS as SensorService
    participant PL as sensors_plus
    participant GB as GuardarMedicionButton
    participant RE as RegistroEstado
    participant VL as ValidadorLectura
    participant RR as SupabaseReadingsRepository
    participant DB as Supabase · sensor_readings

    U->>SP: Pulsa Iniciar
    SP->>SE: iniciar()
    SE->>SS: stream(tipo, intervalo)
    SS->>PL: accelerometerEventStream(samplingPeriod)
    loop Cada muestra, a 5, 15 o 50 Hz aproximados
        PL-->>SS: evento con x, y, z
        SS-->>SE: MuestraSensor con x, y, z y la hora del dispositivo
        SE-->>SP: notifyListeners() y se redibujan las tarjetas X, Y, Z
    end
    U->>GB: Pulsa Guardar medición
    GB->>SE: lecturaActual()
    SE-->>GB: SensorReading con tipo, x, y, z, recordedAt y capturadoPor
    GB->>RE: guardar(lectura)
    RE->>RE: Comprueba que pasaron 2 s desde el último guardado
    RE->>VL: validar(lectura)
    RE->>RR: guardar(lectura)
    RR->>DB: INSERT con toMap(), recorded_at en UTC
    DB->>DB: Restricciones CHECK y política RLS de INSERT
    DB-->>RR: Respuesta o error de PostgREST
    RR-->>RE: Éxito o AppException con mensaje en español
    RE-->>GB: Estado exito o error y mensaje
    GB-->>U: SnackBar con «Medición guardada.» o el error en rojo
```

## Diagrama de flujo del funcionamiento principal

```mermaid
flowchart TD
    A(["Abrir la app"]) --> B{"¿Hay SUPABASE_URL y SUPABASE_KEY?"}
    B -- No --> D["Home: Supabase sin configurar"]
    B -- Sí --> C["Inicializar Supabase"]
    C --> E{"¿sensor_readings responde en menos de 5 s?"}
    E -- Sí --> F["Home: Conectado a Supabase"]
    E -- No --> G["Home: Sin conexión y botón Reintentar"]
    D --> H["Home detecta acelerómetro, giroscopio y GPS"]
    F --> H
    G --> H
    H --> M{"Módulo elegido"}
    M -- Sensores --> S1["Elegir sensor y frecuencia y pulsar Iniciar"]
    S1 --> S2["X, Y, Z en tiempo real"]
    M -- Ubicación --> U1{"¿Política aceptada en esta sesión?"}
    U1 -- No --> U2["Mostrar la política de ubicación"]
    U2 --> U3{"¿Acepta?"}
    U3 -- No --> M
    U3 -- Sí --> U4["Pedir permiso y leer una posición, máximo 20 s"]
    U1 -- Sí --> U4
    U4 --> U5["Latitud, longitud, precisión y hora"]
    S2 --> GU["Pulsar Guardar medición"]
    U5 --> GU
    GU --> V{"¿Hay datos, pasaron 2 s y la lectura es válida?"}
    V -- No --> X["SnackBar con el motivo"]
    V -- Sí --> I["INSERT en sensor_readings"]
    I --> R{"¿La base acepta la fila?"}
    R -- Sí --> OK["SnackBar: Medición guardada."]
    R -- No --> X
    M -- Historial --> HI["Lista paginada con filtros y detalle"]
    M -- Estadísticas --> ES["Conteos, máximos y mínimos, última ubicación y gráfico"]
```

El funcionamiento de cada paso está en [05 Funcionamiento de la aplicación](05-Funcionamiento-de-la-aplicación).

[features]: https://github.com/astalberto/SensorTrack/tree/main/lib/features
[arquitectura]: https://github.com/astalberto/SensorTrack/blob/main/docs/SensorTrack_reparto_y_arquitectura_v3.md
[informe]: https://github.com/astalberto/SensorTrack/blob/main/docs/informe_tecnico.md
[main]: https://github.com/astalberto/SensorTrack/blob/main/lib/main.dart
[app]: https://github.com/astalberto/SensorTrack/blob/main/lib/app/app.dart
[rutas]: https://github.com/astalberto/SensorTrack/blob/main/lib/app/rutas.dart
[config]: https://github.com/astalberto/SensorTrack/blob/main/lib/core/config/supabase_config.dart
[tipos]: https://github.com/astalberto/SensorTrack/blob/main/lib/core/constantes/tipos_sensor.dart
[errores]: https://github.com/astalberto/SensorTrack/blob/main/lib/core/errores/app_exception.dart
[tema]: https://github.com/astalberto/SensorTrack/blob/main/lib/core/tema/tema_app.dart
[modelo]: https://github.com/astalberto/SensorTrack/blob/main/lib/shared/modelos/sensor_reading.dart
[repo]: https://github.com/astalberto/SensorTrack/blob/main/lib/shared/datos/readings_repository.dart
[repo-supa]: https://github.com/astalberto/SensorTrack/blob/main/lib/shared/datos/supabase_readings_repository.dart
[servicio]: https://github.com/astalberto/SensorTrack/blob/main/lib/shared/datos/supabase_service.dart
