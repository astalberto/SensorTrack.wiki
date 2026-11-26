> **Entregable relacionado:** 1 (código fuente). Con esta página, cualquier persona puede compilar y ejecutar el proyecto desde cero.

## 1. Requisitos previos

| Requisito | Detalle |
|---|---|
| Flutter | 3.47 o superior, canal stable. El equipo usa 3.47.9, que trae Dart 3.13.7 |
| Android SDK | Se instala con Android Studio. El proyecto compila contra la API 36 |
| JDK | 17 o superior. Android Studio incluye uno |
| Git | Para clonar el repositorio |
| Teléfono Android | Android 7.0 (API 24) o superior, con acelerómetro, giroscopio y GPS, y un cable USB de datos |
| Supabase | La URL y la clave pública del proyecto compartido (las entrega Josué), o un proyecto propio con la migración aplicada (sección 6) |
| Editor (opcional) | Visual Studio Code con la extensión de Flutter, o Android Studio |

> **iOS no está configurado.** El repositorio no tiene carpeta `ios/`, así que hoy no se puede compilar para iPhone. Ver la sección 7.

## 2. Instalar y comprobar Flutter

1. Instala Flutter con la guía oficial para tu sistema: [docs.flutter.dev/get-started/install](https://docs.flutter.dev/get-started/install).
2. Acepta las licencias de Android y revisa el entorno:

   ```bash
   flutter doctor --android-licenses
   flutter doctor
   ```

3. Comprueba la versión:

   ```bash
   flutter --version
   ```

   Debe indicar Flutter 3.47.x y Dart 3.13.x. `pubspec.yaml` exige Dart `^3.13.7`.

## 3. Clonar el repositorio e instalar dependencias

```bash
git clone https://github.com/astalberto/SensorTrack.git
cd SensorTrack
flutter pub get
```

Para comprobar que el proyecto quedó bien, ejecuta el análisis y las pruebas. No hace falta un teléfono ni Supabase:

```bash
flutter analyze
flutter test
```

Resultado esperado: `No issues found!` y `All tests passed!` (113 pruebas al 25/11/2026).

## 4. Configurar las variables de entorno

La app lee tres valores al compilar, con `--dart-define`. La plantilla está en [`env/ejemplo.json`][ejemplo]:

```json
{
  "SUPABASE_URL": "https://TU-PROYECTO.supabase.co",
  "SUPABASE_KEY": "TU-CLAVE-PUBLICA",
  "CAPTURADO_POR": "alberto | josue | cody"
}
```

1. Copia la plantilla como `env/dev.json`. Git ignora ese archivo (`/env/*` en `.gitignore`):

   ```bash
   # macOS, Linux o Git Bash
   cp env/ejemplo.json env/dev.json
   ```

   ```powershell
   # Windows PowerShell
   Copy-Item env\ejemplo.json env\dev.json
   ```

2. Completa los tres valores:

| Variable | Valor | Si falta |
|---|---|---|
| `SUPABASE_URL` | `https://<ref>.supabase.co` | Home muestra «Supabase sin configurar». Guardar, Historial y Estadísticas muestran *Supabase no está configurado…* |
| `SUPABASE_KEY` | La *publishable key* del proyecto (empieza con `sb_publishable_`) | Igual que la fila anterior |
| `CAPTURADO_POR` | `alberto`, `josue` o `cody`: minúsculas, sin tildes ni espacios | Home avisa *Falta CAPTURADO_POR: no se podrán guardar mediciones.*, el guardado se rechaza y Historial oculta el filtro «Solo míos» |

`CAPTURADO_POR` debe cumplir la expresión `^[a-z][a-z0-9_]{1,29}$`. La app la valida antes de enviar y la base la vuelve a comprobar con un CHECK.

> **Nunca uses la *secret key* (`sb_secret_...`) ni la `service_role`.** Esas claves saltan RLS. La clave pública puede ir en la app porque las políticas RLS solo permiten leer e insertar.

Los valores quedan fijos al compilar. Si cambias `env/dev.json`, detén la app y vuelve a ejecutar `flutter run`: la recarga en caliente no los actualiza.

## 5. Ejecutar la app

### En un dispositivo físico (recomendado)

1. En el teléfono, activa las **Opciones de desarrollador**: *Ajustes → Acerca del teléfono →* toca siete veces *Número de compilación*.
2. Activa la **Depuración por USB** en *Ajustes → Sistema → Opciones de desarrollador*.
3. Conecta el teléfono por USB y acepta el aviso de autorización de la computadora.
4. Comprueba que Flutter lo detecta:

   ```bash
   flutter devices
   ```

5. Ejecuta la app con las credenciales:

   ```bash
   flutter run -d <id-del-dispositivo> --dart-define-from-file=env/dev.json
   ```

   En Visual Studio Code, usa la configuración **SensorTrack (env/dev.json)** de `.vscode/launch.json`.

También se pueden pasar los valores uno por uno:

```bash
flutter run --dart-define=SUPABASE_URL=... --dart-define=SUPABASE_KEY=... --dart-define=CAPTURADO_POR=...
```

**Instalar una APK.** Para dejar la app instalada sin el cable:

```bash
flutter build apk --debug --dart-define-from-file=env/dev.json
# La APK queda en build/app/outputs/flutter-apk/app-debug.apk
flutter install -d <id-del-dispositivo> --debug
```

Las credenciales quedan dentro de la APK, así que no compartas una APK compilada con una clave distinta a la pública. La compilación *release* usa las claves de firma de depuración de la plantilla, así que no está lista para publicarse en una tienda.

**Comprobación rápida.** Con internet y credenciales correctas, Home debe mostrar «Conectado a Supabase», «Capturas a nombre de: \<tu valor\>» y los tres sensores marcados como disponibles.

### En un emulador

El repositorio no tiene evidencias de pruebas en emulador. Las evidencias del taller se toman en un teléfono físico. Si necesitas ejecutar la app sin teléfono:

```bash
flutter emulators                        # lista los emuladores creados en Android Studio
flutter emulators --launch <id-emulador>
flutter run -d emulator-5554 --dart-define-from-file=env/dev.json
```

El emulador de Android tiene sensores virtuales y una ubicación simulada (*Extended controls → Virtual sensors* y *Location*). Los valores de esos controles son sintéticos, así que no sirven como evidencia.

**Escritorio (Windows).** La app abre, pero la pantalla Sensores muestra *Los sensores solo funcionan en un teléfono (Android o iOS).* La configuración **SensorTrack (sin Supabase)** ejecuta la app sin credenciales.

## 6. Configurar Supabase

### Opción A: usar el proyecto compartido del equipo

1. Pide a Josué la URL y la *publishable key*, y ponlas en `env/dev.json`.
2. Si necesitas ver la tabla en el panel, Josué te invita desde *Organization settings → Team → Invite* con el rol **Developer**.
3. No cambies el esquema desde el panel. Los cambios se piden en un issue y Josué los aplica con una migración nueva.

### Opción B: crear un proyecto propio desde cero

1. Entra a [supabase.com](https://supabase.com) y crea un proyecto (*New project*).
2. Abre *SQL Editor → New query*, pega el archivo completo [`supabase/migrations/20261125120000_crear_sensor_readings.sql`][migracion] y pulsa **Run**. Debe terminar con `Success. No rows returned`.
3. Comprueba las políticas y los permisos:

   ```sql
   -- Deben salir 2 políticas (select e insert).
   select policyname, cmd, roles from pg_policies where tablename = 'sensor_readings';

   -- El rol anon debe tener solo INSERT y SELECT.
   select privilege_type from information_schema.role_table_grants
   where table_name = 'sensor_readings' and grantee = 'anon';
   ```

4. Copia la URL y la *publishable key* desde *Project Settings → API Keys* a `env/dev.json`.

Alternativa con la CLI de Supabase:

```bash
supabase link --project-ref <ref-del-proyecto>
supabase db push
```

La estructura, las restricciones y la seguridad de la tabla están en [06 Base de datos – Supabase](06-Base-de-datos-Supabase). La guía completa del equipo está en [`docs/supabase_configuracion.md`][guia-supabase].

## 7. Permisos para acceder a los sensores

| Permiso | Declarado en | Cuándo se pide | Para qué |
|---|---|---|---|
| `INTERNET` | [`android/app/src/main/AndroidManifest.xml`][manifest] | No se pide: Android lo concede al instalar | Conectarse a Supabase |
| `ACCESS_FINE_LOCATION` y `ACCESS_COARSE_LOCATION` | El mismo manifiesto | Al pulsar «Obtener ubicación» por primera vez, después de aceptar la política de ubicación de la app | Leer la posición del GPS |
| Acelerómetro y giroscopio | — | Nunca: Android no exige permiso para estos sensores | — |
| `ACCESS_BACKGROUND_LOCATION` | No se declara | — | La app no captura en segundo plano |

Si el usuario deniega el permiso, la pantalla ofrece **Reintentar**. Si lo bloquea («No volver a preguntar»), ofrece **Abrir ajustes** de la app.

**iOS (pendiente).** Hay que generar la plataforma con `flutter create --platforms=ios .` y declarar `NSLocationWhenInUseUsageDescription` en `ios/Runner/Info.plist`. El README marca como pendiente la guía de permisos de ubicación de Cody. Estos pasos no se han probado en el proyecto.

## 8. Solución de problemas frecuentes

| Síntoma o mensaje | Causa | Solución |
|---|---|---|
| Home: «Supabase sin configurar» | Se ejecutó sin `--dart-define-from-file=env/dev.json` | Sección 5 |
| *Supabase no está configurado. Ejecuta la app con --dart-define-from-file=env/dev.json (ver README).* | Igual que la fila anterior, al guardar o al abrir Historial o Estadísticas | Sección 5 |
| Home: «Sin conexión» | No hay internet, o la tabla no respondió en 5 s | Revisa la conexión y pulsa **Reintentar** |
| *La clave de Supabase no es válida. Revisa SUPABASE_KEY.* | La clave está mal copiada o fue revocada | Vuelve a copiarla (sección 6) |
| *La tabla sensor_readings no existe. Aplica la migración inicial.* | Falta la migración | Sección 6, opción B, paso 2 |
| *La base de datos no permite esta operación. Revisa que la migración esté aplicada.* | Faltan el GRANT o las políticas RLS | Vuelve a aplicar la migración |
| *Falta configurar CAPTURADO_POR en env/dev.json (alberto, josue o cody).* | `CAPTURADO_POR` vacío | Sección 4 |
| *CAPTURADO_POR debe ir en minúsculas, sin tildes ni espacios…* | Valor como `Josué` o `josue ` | Usa `alberto`, `josue` o `cody` |
| *No se pudo conectar con la base de datos. Revisa tu conexión a internet.* | Sin internet, o un problema de DNS o TLS | Revisa la conexión del teléfono |
| El error de conexión tarda unos 7 s en aparecer | La librería reintenta las lecturas 3 veces. El repositorio corta cada operación a los 15 s | Es el comportamiento esperado |
| *Espera N s antes de guardar otra medición.* | Se pulsó Guardar dos veces seguidas | Límite de una medición cada 2 s |
| *Los sensores solo funcionan en un teléfono (Android o iOS).* | La app se ejecutó en escritorio | Usa un teléfono (sección 5) |
| *El acelerómetro no está disponible en este dispositivo.* (o *El giroscopio…*) | El teléfono no tiene ese sensor | Usa otro teléfono |
| *El GPS está desactivado. Actívalo para obtener la ubicación.* | La ubicación del sistema está apagada | **Abrir ajustes** y activarla |
| *Se necesita permiso de ubicación para mostrar las coordenadas.* | Se denegó el permiso | **Reintentar** y conceder el permiso |
| *El permiso de ubicación está bloqueado…* | El permiso se denegó para siempre | **Abrir ajustes** de la app y concederlo |
| *No se recibió señal GPS. Prueba al aire libre y reintenta.* | No hubo posición en 20 s, algo común en interiores | Acércate a una ventana o sal al aire libre |
| `flutter devices` no muestra el teléfono | Depuración USB desactivada, cable solo de carga o falta de autorización | Revisa la sección 5. En Windows, instala el controlador USB del fabricante |
| Windows: aviso *Building with plugins requires symlink support* | Windows no tiene activado el Modo de desarrollador | Ábrelo con `start ms-settings:developers` y actívalo |

[ejemplo]: https://github.com/astalberto/SensorTrack/blob/main/env/ejemplo.json
[migracion]: https://github.com/astalberto/SensorTrack/blob/main/supabase/migrations/20261125120000_crear_sensor_readings.sql
[guia-supabase]: https://github.com/astalberto/SensorTrack/blob/main/docs/supabase_configuracion.md
[manifest]: https://github.com/astalberto/SensorTrack/blob/main/android/app/src/main/AndroidManifest.xml
