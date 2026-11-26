> **Entregable relacionado:** 5 (script SQL de creación de la tabla). También es la base del entregable 4 (registros en Supabase).

## Resumen

| Aspecto | Valor |
|---|---|
| Servicio | Supabase: PostgreSQL administrado con API REST |
| Proyecto | Uno solo, compartido por los tres integrantes. En el panel se llama `Taller_Grupal` |
| Tabla | `public.sensor_readings`, la única del proyecto |
| Script de creación | [`supabase/migrations/20261125120000_crear_sensor_readings.sql`][migracion] (migración 001, Josué, 25/11/2026) |
| Acceso desde la app | Clave pública con el rol `anon`. Solo SELECT e INSERT, protegidos con RLS |
| Dueño del esquema | Josué. Los cambios se hacen solo con migraciones nuevas |

## Script SQL: el del taller y el implementado

### Script base del enunciado del taller

Este es el script que propone el taller. Se conserva como referencia:

```sql
CREATE TABLE sensor_readings (
id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
sensor_type TEXT NOT NULL,
x DOUBLE PRECISION,
y DOUBLE PRECISION,
z DOUBLE PRECISION,
latitude DOUBLE PRECISION,
longitude DOUBLE PRECISION,
accuracy DOUBLE PRECISION,
recorded_at TIMESTAMPTZ DEFAULT NOW()
);
```

### Diferencias con el script implementado

El script implementado conserva todas las columnas del taller, con los mismos nombres y los mismos tipos salvo `id`. Además agrega una columna, restricciones, índices y seguridad:

| Aspecto | Script del taller | Script implementado | Motivo |
|---|---|---|---|
| `id` | `UUID` con `gen_random_uuid()` | `bigint generated always as identity` | **No figura en el registro de decisiones.** El código depende de este cambio: `SensorReading.id` es `int?` y el detalle se abre con un `id` entero |
| `recorded_at` | `TIMESTAMPTZ DEFAULT NOW()`, admite nulos | `not null default now()` | La app envía siempre la hora real de la captura. El valor por defecto solo cubre inserciones manuales desde el panel |
| `capturado_por` | No existe | `text not null` con CHECK de formato | Decisión «Atribución» (sección 4.2 del [documento de arquitectura][arquitectura]): distinguir los datos de cada integrante. **Falta confirmarla con el docente** |
| Tipos de sensor | Texto libre | CHECK: `accelerometer`, `gyroscope` o `gps` | Mejora de la sección 4.4 |
| Campos por tipo | Sin control | CHECK `sensor_readings_campos_por_tipo` | Una fila de acelerómetro no puede traer coordenadas, ni una de GPS traer ejes |
| Rangos de coordenadas | Sin control | CHECK `sensor_readings_coordenadas_validas` | Latitud entre −90 y 90, longitud entre −180 y 180, precisión ≥ 0 |
| Índices | Solo la clave primaria | Dos índices más | Historial ordenado por fecha y conteos por tipo |
| Permisos | Los del proyecto por defecto | `REVOKE ALL` y `GRANT SELECT, INSERT` a `anon` y `authenticated` | Decisión «Permisos de la tabla»: en el proyecto, `anon` no tenía permisos (la API respondía 401) |
| RLS | No | Activado, con 2 políticas | Decisión «Escritura»: solo INSERT y SELECT desde la app |
| Tabla creada a mano | — | Bloque `do $$`: la reemplaza solo si está vacía y se detiene si tiene datos | Decisión «Tabla creada a mano» |

> **Compatibilidad.** La app no funciona con el script del taller tal cual. Cada INSERT envía la columna `capturado_por`, que ese script no crea, y la lectura de registros convierte `id` a entero. Para reproducir el proyecto hay que ejecutar el script implementado.

### Script implementado (completo)

Contenido literal de [`supabase/migrations/20261125120000_crear_sensor_readings.sql`][migracion]:

```sql
-- =============================================================================
-- Migración 001: tabla compartida `sensor_readings`
-- Fecha:       2026-11-25
-- Responsable: Josué (dueño del esquema)
--
-- Crea la tabla del taller con el campo adicional `capturado_por` y aplica las
-- mejoras de la sección 4.4 del documento de arquitectura:
--   1. `sensor_type` solo acepta accelerometer, gyroscope o gps.
--   2. Cada tipo trae solo sus campos (x, y, z  o  latitude, longitude, accuracy).
--   3. Índices para el historial (más recientes primero) y el filtro por tipo.
--   4. RLS activado: la app (rol anon) solo puede hacer INSERT y SELECT.
--
-- Cómo aplicarla: docs/supabase_configuracion.md, sección 3.
-- El SQL Editor y `supabase db push` ejecutan el archivo como una sola
-- transacción: si algún paso falla, no queda ningún cambio a medias.
-- =============================================================================

-- -----------------------------------------------------------------------------
-- 0. Tabla previa creada a mano
-- -----------------------------------------------------------------------------
-- Si alguien ya creó `sensor_readings` desde el panel siguiendo el taller, se
-- reemplaza por la versión de esta migración, pero SOLO si está vacía. Si tiene
-- filas, la migración se detiene sin borrar nada.
do $$
begin
  if to_regclass('public.sensor_readings') is not null then
    if exists (select 1 from public.sensor_readings) then
      raise exception 'La tabla sensor_readings ya existe y tiene datos. Respáldalos y vacíala antes de aplicar esta migración (ver docs/supabase_configuracion.md).';
    end if;
    drop table public.sensor_readings;
  end if;
end
$$;

-- -----------------------------------------------------------------------------
-- 1. Tabla
-- -----------------------------------------------------------------------------
create table public.sensor_readings (
  -- La base genera el id; la app nunca lo envía.
  id            bigint generated always as identity primary key,

  sensor_type   text             not null,

  -- Acelerómetro (m/s²) y giroscopio (rad/s).
  x             double precision,
  y             double precision,
  z             double precision,

  -- GPS: grados decimales y precisión en metros.
  latitude      double precision,
  longitude     double precision,
  accuracy      double precision,

  -- Hora real de la captura. La app la envía siempre; el valor por defecto
  -- solo cubre inserciones manuales desde el panel.
  recorded_at   timestamptz      not null default now(),

  -- Integrante que hizo la captura (sección 4.2). Valores acordados:
  -- alberto, josue, cody.
  capturado_por text             not null,

  constraint sensor_readings_sensor_type_valido
    check (sensor_type in ('accelerometer', 'gyroscope', 'gps')),

  -- Tabla 4.4: cada tipo de sensor llena solo sus columnas.
  constraint sensor_readings_campos_por_tipo check (
    (
      sensor_type in ('accelerometer', 'gyroscope')
      and x is not null and y is not null and z is not null
      and latitude is null and longitude is null and accuracy is null
    )
    or
    (
      sensor_type = 'gps'
      and latitude is not null and longitude is not null and accuracy is not null
      and x is null and y is null and z is null
    )
  ),

  constraint sensor_readings_coordenadas_validas check (
    (latitude  is null or latitude  between  -90 and  90)
    and (longitude is null or longitude between -180 and 180)
    and (accuracy  is null or accuracy >= 0)
  ),

  -- Minúsculas, sin tildes ni espacios, para que los conteos por persona de
  -- estadísticas no se dividan entre "Josué", "josue" y "Josue ".
  constraint sensor_readings_capturado_por_valido
    check (capturado_por ~ '^[a-z][a-z0-9_]{1,29}$')
);

comment on table public.sensor_readings is
  'Lecturas de acelerómetro, giroscopio y GPS capturadas por el equipo SensorTrack.';
comment on column public.sensor_readings.capturado_por is
  'Integrante que hizo la captura (alberto, josue, cody). Lo envía la app desde CAPTURADO_POR.';
comment on column public.sensor_readings.recorded_at is
  'Hora real de la captura en el dispositivo, en UTC.';

-- -----------------------------------------------------------------------------
-- 2. Índices
-- -----------------------------------------------------------------------------
-- Historial sin filtro: más recientes primero.
create index sensor_readings_recorded_at_idx
  on public.sensor_readings (recorded_at desc);

-- Historial filtrado por tipo y conteos por tipo de estadísticas.
create index sensor_readings_tipo_recorded_at_idx
  on public.sensor_readings (sensor_type, recorded_at desc);

-- -----------------------------------------------------------------------------
-- 3. Permisos
-- -----------------------------------------------------------------------------
-- No se depende de los permisos por defecto del proyecto: sin este GRANT la
-- API respondía "permission denied for table sensor_readings" al rol anon.
-- Se quitan todos los permisos (incluido TRUNCATE, que no pasa por RLS) y se
-- dan solo SELECT e INSERT.
-- (Las columnas identity no necesitan permiso sobre su secuencia.)
revoke all on table public.sensor_readings from anon, authenticated;
grant select, insert on table public.sensor_readings to anon, authenticated;

-- -----------------------------------------------------------------------------
-- 4. Row Level Security
-- -----------------------------------------------------------------------------
-- | Rol                 | Operación | Condición                        |
-- |---------------------|-----------|----------------------------------|
-- | anon, authenticated | SELECT    | todas las filas (ver datos de 3) |
-- | anon, authenticated | INSERT    | cualquier fila que pase los CHECK|
-- | anon, authenticated | UPDATE    | no permitido (sin política)      |
-- | anon, authenticated | DELETE    | no permitido (sin política)      |
--
-- El borrado de datos de prueba lo hace Josué o el docente desde el panel,
-- que usa el rol postgres y no pasa por RLS.
alter table public.sensor_readings enable row level security;

create policy "app_lee_todas_las_lecturas"
  on public.sensor_readings
  for select
  to anon, authenticated
  using (true);

create policy "app_inserta_lecturas"
  on public.sensor_readings
  for insert
  to anon, authenticated
  with check (true);
```

## Estructura de la base de datos

```mermaid
erDiagram
    SENSOR_READINGS {
        bigint id PK "identity, lo genera la base"
        text sensor_type "accelerometer, gyroscope o gps"
        float8 x "solo acelerómetro y giroscopio"
        float8 y "solo acelerómetro y giroscopio"
        float8 z "solo acelerómetro y giroscopio"
        float8 latitude "solo GPS, grados"
        float8 longitude "solo GPS, grados"
        float8 accuracy "solo GPS, metros"
        timestamptz recorded_at "hora real de captura, UTC"
        text capturado_por "alberto, josue o cody"
    }
```

### Campos y tipos

| Columna | Tipo | Nulo | Por defecto | Descripción |
|---|---|---|---|---|
| `id` | `bigint` (identity, `generated always`) | No | Lo genera la base | Clave primaria. La app nunca lo envía |
| `sensor_type` | `text` | No | — | `accelerometer`, `gyroscope` o `gps` |
| `x`, `y`, `z` | `double precision` | Sí | — | Ejes del acelerómetro (m/s²) o del giroscopio (rad/s) |
| `latitude`, `longitude` | `double precision` | Sí | — | Coordenadas en grados decimales (solo GPS) |
| `accuracy` | `double precision` | Sí | — | Precisión del GPS en metros |
| `recorded_at` | `timestamptz` | No | `now()` | Hora real de la captura en el dispositivo, en UTC |
| `capturado_por` | `text` | No | — | Integrante que hizo la captura |

### Claves, restricciones y relaciones

- **Clave primaria:** `id`.
- **Claves foráneas:** ninguna.
- **Relaciones:** ninguna. Es la única tabla del proyecto y no existe una tabla de integrantes: `capturado_por` es texto validado por un CHECK.

| Restricción | Regla |
|---|---|
| `sensor_readings_sensor_type_valido` | `sensor_type` es `accelerometer`, `gyroscope` o `gps` |
| `sensor_readings_campos_por_tipo` | Acelerómetro y giroscopio: `x`, `y` y `z` no nulos, y `latitude`, `longitude` y `accuracy` nulos. GPS: al revés |
| `sensor_readings_coordenadas_validas` | Latitud entre −90 y 90, longitud entre −180 y 180, precisión ≥ 0 |
| `sensor_readings_capturado_por_valido` | `capturado_por ~ '^[a-z][a-z0-9_]{1,29}$'`: minúsculas, empieza con letra y tiene entre 2 y 30 caracteres |

| `sensor_type` | `x`, `y`, `z` | `latitude`, `longitude` | `accuracy` |
|---|---|---|---|
| `accelerometer` | Obligatorios | Nulos | Nula |
| `gyroscope` | Obligatorios | Nulos | Nula |
| `gps` | Nulos | Obligatorios | Obligatoria |

### Índices

| Índice | Columnas | Uso |
|---|---|---|
| Clave primaria (implícito) | `id` | Detalle de un registro |
| `sensor_readings_recorded_at_idx` | `recorded_at desc` | Historial sin filtro, más recientes primero |
| `sensor_readings_tipo_recorded_at_idx` | `sensor_type, recorded_at desc` | Historial filtrado por tipo y conteos de Estadísticas |

## Seguridad: permisos y RLS

La app usa la *publishable key*, así que la base ejecuta sus peticiones con el rol `anon`. RLS está activado.

| Rol | SELECT | INSERT | UPDATE | DELETE | TRUNCATE |
|---|---|---|---|---|---|
| `anon`, `authenticated` | Todas las filas (política `app_lee_todas_las_lecturas`) | Filas que cumplan los CHECK (política `app_inserta_lecturas`) | No hay permiso ni política | No hay permiso ni política | Se quitó con `REVOKE ALL` |

El borrado de datos de prueba lo hacen Josué o el docente desde el panel. El panel usa el rol `postgres`, que no pasa por RLS.

## Flujo de inserción y consulta

La app no envía SQL: `supabase_flutter` hace peticiones REST y PostgREST las convierte en estas consultas.

| Operación de la app | Consulta equivalente | Política |
|---|---|---|
| `guardar` | `insert into sensor_readings (sensor_type, x, y, z, latitude, longitude, accuracy, recorded_at, capturado_por) values (...)` | `app_inserta_lecturas` y los CHECK |
| `listar` | `select * from sensor_readings [where sensor_type = ... and capturado_por = ...] order by recorded_at desc, id desc limit 20 offset n` | `app_lee_todas_las_lecturas` |
| `obtenerPorId` | `select * from sensor_readings where id = ...` | `app_lee_todas_las_lecturas` |
| `contarPorTipo` | `select count(*) from sensor_readings where sensor_type = ...`, una vez por tipo (petición HEAD) | `app_lee_todas_las_lecturas` |
| `hayConexion` | `select id from sensor_readings limit 1` | `app_lee_todas_las_lecturas` |

Este es el cuerpo JSON que envía `guardar` para una lectura de GPS. Los valores son los del registro `id 5`, tal como se ven en el panel:

```json
{
  "sensor_type": "gps",
  "x": null,
  "y": null,
  "z": null,
  "latitude": -3.9874064,
  "longitude": -79.1990962,
  "accuracy": 14.5229997634888,
  "recorded_at": "2026-11-26T00:36:23.996Z",
  "capturado_por": "josue"
}
```

La app muestra esa misma medición con hora local: 25/11/2026 19:36:23 (UTC−5).

```mermaid
sequenceDiagram
    participant App as App · SupabaseReadingsRepository
    participant API as PostgREST
    participant PG as PostgreSQL

    App->>API: POST /rest/v1/sensor_readings con la clave pública
    API->>PG: INSERT como rol anon
    PG->>PG: GRANT INSERT, política app_inserta_lecturas y CHECK
    alt Fila válida
        PG-->>API: Fila creada con id generado
        API-->>App: Éxito
    else Viola un CHECK, código 23514
        PG-->>API: Error
        API-->>App: AppException validacion
    end
    App->>API: GET con filtros, orden y rango
    API->>PG: SELECT como rol anon, política app_lee_todas_las_lecturas
    PG-->>API: Filas
    API-->>App: Lista de SensorReading
```

## Crear la base desde cero

1. Crea un proyecto en [supabase.com](https://supabase.com).
2. Abre *SQL Editor → New query*, pega el [script implementado](#script-implementado-completo) y pulsa **Run**. Debe terminar con `Success. No rows returned`. El SQL Editor ejecuta el archivo como una sola transacción: si un paso falla, no queda ningún cambio a medias.
3. Comprueba el resultado con estas consultas:

```sql
-- Columnas y tipos.
select column_name, data_type, is_nullable, column_default
from information_schema.columns
where table_name = 'sensor_readings'
order by ordinal_position;

-- Restricciones CHECK y clave primaria.
select conname, pg_get_constraintdef(oid)
from pg_constraint
where conrelid = 'public.sensor_readings'::regclass;

-- Índices.
select indexname, indexdef from pg_indexes where tablename = 'sensor_readings';

-- Políticas RLS: deben salir 2.
select policyname, cmd, roles from pg_policies where tablename = 'sensor_readings';

-- Permisos del rol anon: solo INSERT y SELECT.
select privilege_type from information_schema.role_table_grants
where table_name = 'sensor_readings' and grantee = 'anon';
```

Si la tabla ya existía con datos, la migración se detiene con *La tabla sensor_readings ya existe y tiene datos…* sin modificar nada. Los pasos para ese caso están en la [guía de Supabase del equipo][guia-supabase] (sección 3).

## Verificación contra la base desplegada

| Elemento | Script implementado | Panel de Supabase ([captura][captura-bd]) | Estado |
|---|---|---|---|
| Columnas y tipos | 10 columnas | `id int8`, `sensor_type text`, `x`, `y`, `z float8`, `latitude`, `longitude`, `accuracy float8`, `recorded_at timestamptz`, `capturado_por text` | ✅ Coinciden (`int8` = `bigint`, `float8` = `double precision`) |
| Políticas RLS | 2 | «2 RLS policies» | ✅ Coincide el número |
| CHECK, índices y permisos | Definidos | No se ven en la captura | ⏳ Falta ejecutar las consultas de la sección anterior y guardar el resultado como evidencia |

## Mantenimiento

- Las migraciones ya aplicadas no se editan. Cada cambio va en un archivo nuevo `supabase/migrations/<AAAAMMDDHHMMSS>_<descripcion>.sql`, que Josué aplica mediante un PR.
- Si se agrega una migración, actualiza el script completo y las tablas de esta página.
- Si se agrega un tipo de sensor, hay que ampliar a la vez el enum `TipoSensor`, el CHECK `sensor_readings_sensor_type_valido` y `ValidadorLectura`.

[migracion]: https://github.com/astalberto/SensorTrack/blob/main/supabase/migrations/20261125120000_crear_sensor_readings.sql
[arquitectura]: https://github.com/astalberto/SensorTrack/blob/main/docs/SensorTrack_reparto_y_arquitectura_v3.md
[guia-supabase]: https://github.com/astalberto/SensorTrack/blob/main/docs/supabase_configuracion.md
[captura-bd]: https://github.com/astalberto/SensorTrack/blob/main/docs/images/Captura%20Base%20de%20Datos.png
