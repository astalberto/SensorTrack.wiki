> **Entregable relacionado:** 7 (demostración práctica de la aplicación al docente).
>
> **Propuesta pendiente de acordar.** El orden y los responsables siguen la propiedad de cada módulo. El [documento de arquitectura][arquitectura] asigna esta guía a los tres integrantes, que deben confirmarla y ensayarla.

## 1. Preparación del dispositivo y del entorno

Un día antes:

- [ ] Instala la app desde `main` en el teléfono de la demostración, con `--dart-define-from-file=env/dev.json` y el `CAPTURADO_POR` de quien presenta ([04 Instalación](04-Instalación-y-configuración)).
- [ ] Haz un ensayo completo y comprueba que las mediciones aparecen en Supabase.
- [ ] Si la base tiene datos de prueba que no se quieren mostrar, pide a Josué que los limpie. Solo Josué o el docente borran datos.

Antes de empezar:

- [ ] El teléfono tiene la batería cargada, internet (datos o Wi‑Fi) y la ubicación activada.
- [ ] El modo **No molestar** está activado, para que no aparezcan notificaciones en pantalla.
- [ ] Home muestra «Conectado a Supabase», «Capturas a nombre de: …» y los tres sensores con ✓.
- [ ] Hay un lugar con señal GPS a mano, cerca de una ventana o al aire libre.
- [ ] En la computadora hay tres pestañas abiertas:
  - el panel de Supabase en *Table Editor → sensor_readings*;
  - el *SQL Editor* con las consultas de la sección 4;
  - esta wiki en [02 Arquitectura](02-Arquitectura-del-sistema).
- [ ] Si se proyecta la pantalla del teléfono, la duplicación está probada antes de empezar.

## 2. Orden recomendado

| Paso | Qué se muestra | Responsable propuesto | Resultado esperado |
|---|---|---|---|
| 1 | Objetivo de la app y arquitectura por features, con los diagramas de la página 02 | Alberto | El docente ve las capas, las features y el flujo de captura a almacenamiento |
| 2 | Home | Alberto | «Conectado a Supabase», el integrante que firma y los tres sensores disponibles |
| 3 | Sensores: acelerómetro y giroscopio en tiempo real, y frecuencia | Alberto | Los valores cambian al mover y al girar el teléfono (sección 5, escenarios 1 a 3) |
| 4 | Guardar una medición de cada sensor de movimiento | Josué | *Medición guardada.* en cada caso |
| 5 | Ubicación: política, permiso, coordenadas y guardado | Cody | Latitud, longitud, precisión y hora. Luego *Medición guardada.* |
| 6 | Verificación en Supabase | Josué | Las filas nuevas tienen los mismos valores, `recorded_at` en UTC y el `capturado_por` correcto |
| 7 | Historial: filtros, «Solo míos» y detalle | Josué | Las mediciones recién guardadas aparecen primero. El detalle muestra la hora local y la UTC |
| 8 | Estadísticas: conteos, máximos y mínimos, y gráfico | Cody | Las cifras coinciden con las consultas SQL del paso 6 |
| 9 | Manejo de errores | Cada responsable en su módulo | Mensajes en español, y la app no se cierra (sección 5, escenarios 4 a 9) |
| 10 | Script SQL y pruebas automáticas | Josué y Alberto | Restricciones y RLS de la tabla, y `flutter test` con 113 pruebas en verde |

## 3. Ejecución de la aplicación

Si la app ya está instalada, ábrela desde el teléfono. Si se ejecuta desde la computadora:

```bash
flutter devices
flutter run -d <id-del-dispositivo> --dart-define-from-file=env/dev.json
```

## 4. Verificación de registros en Supabase

Después del paso 5, en el *Table Editor* pulsa el botón de recargar, o ejecuta en el *SQL Editor*:

```sql
-- Últimos registros: deben aparecer primero las mediciones recién guardadas.
select * from sensor_readings order by recorded_at desc limit 20;

-- Conteo por tipo e integrante.
select sensor_type, capturado_por, count(*)
from sensor_readings
group by sensor_type, capturado_por
order by sensor_type, capturado_por;

-- Total y conteo por sensor: deben coincidir con la tarjeta Registros de Estadísticas.
select sensor_type, count(*) from sensor_readings group by sensor_type
union all
select 'total', count(*) from sensor_readings;

-- Máximos y mínimos del acelerómetro: deben coincidir con la tabla de Estadísticas.
select min(x), max(x), min(y), max(y), min(z), max(z), count(*)
from sensor_readings where sensor_type = 'accelerometer';

-- Última ubicación: debe coincidir con la tarjeta de Estadísticas.
select latitude, longitude, accuracy, recorded_at, capturado_por
from sensor_readings where sensor_type = 'gps'
order by recorded_at desc limit 1;
```

**Al comparar:**

- El panel muestra `recorded_at` en UTC y la app muestra la hora local. En las evidencias del equipo, la diferencia es de 5 horas (UTC−5).
- El Historial redondea los ejes a 3 decimales y las coordenadas a 5.
- Estadísticas calcula los máximos y mínimos sobre las últimas 5000 lecturas del acelerómetro. Con menos registros, el resultado es igual al de la consulta.

## 5. Escenarios de demostración

| # | Escenario | Pasos | Resultado esperado |
|---|---|---|---|
| 1 | Acelerómetro en reposo y en movimiento | Dejar el teléfono boca arriba sobre la mesa, pulsar **Iniciar**, y luego levantarlo e inclinarlo | En reposo, Z ≈ 9,8 m/s², y X e Y ≈ 0. Al inclinarlo, la gravedad pasa de Z a X o a Y |
| 2 | Giroscopio | Elegir Giroscopio y girar el teléfono sobre la mesa | Z se aleja de 0 mientras gira y vuelve a ≈ 0 al detenerse |
| 3 | Frecuencia | Cambiar de 5 Hz a 50 Hz con la lectura activa | La lectura sigue, y la hora de la última muestra se actualiza más seguido |
| 4 | Guardado repetido | Pulsar **Guardar medición** dos veces seguidas | La segunda vez: *Espera N s antes de guardar otra medición.* |
| 5 | Guardar sin datos | Entrar a Sensores y pulsar **Guardar medición** sin pulsar **Iniciar** | *Todavía no hay datos del sensor para guardar.* |
| 6 | Sin internet | Activar el modo avión, deslizar Home hacia abajo para actualizarla e intentar guardar | Home muestra «Sin conexión» con **Reintentar**. Los sensores siguen funcionando, guardar muestra un error de conexión y la app no se cierra |
| 7 | Segundo plano | Con la lectura activa, ir a la pantalla de inicio del teléfono y volver | La lectura se pausa y se reanuda sola |
| 8 | Permiso de ubicación denegado | Antes de la demostración, quitar el permiso de ubicación de la app y luego denegarlo al pedirlo | *Se necesita permiso de ubicación para mostrar las coordenadas.* y **Reintentar** |
| 9 | GPS desactivado | Apagar la ubicación del sistema y pulsar **Obtener ubicación** | *El GPS está desactivado. Actívalo para obtener la ubicación.* y **Abrir ajustes** |

Después de los escenarios 6 y 9, vuelve a activar internet o la ubicación antes de seguir.

## 6. Explicación de la arquitectura (guion breve)

1. **Organización.** Una carpeta por funcionalidad en `lib/features/`, con pantallas, estado y servicios. Cada feature tiene un dueño y un archivo de API pública.
2. **Comunicación entre features.** Solo por el modelo `SensorReading`, por el repositorio `ReadingsRepository` o por widgets públicos. Por ejemplo, `GuardarMedicionButton` es de `registro`, aparece en Sensores y en Ubicación, y no depende de ninguna de las dos.
3. **Datos.** Solo `lib/shared/datos/` habla con Supabase. Las pantallas usan la interfaz del repositorio, y por eso se pueden probar sin red.
4. **Del sensor a la base.** Muestra del sensor → `SensoresEstado` → `lecturaActual()` → límite de 2 s → validación → INSERT → CHECK y RLS → SnackBar. Diagrama de secuencia en la página 02.
5. **Seguridad.** Clave pública con RLS: solo SELECT e INSERT. Nadie puede modificar ni borrar los datos de otro integrante desde la app.

## 7. Preguntas probables

| Pregunta | Respuesta breve | Dónde está el detalle |
|---|---|---|
| ¿Por qué `id` es un entero y no un UUID como en el taller? | La tabla implementada usa `bigint` identity y el código depende de eso. La decisión no está documentada: hay que preparar la respuesta con Josué | [06 Base de datos](06-Base-de-datos-Supabase) |
| ¿Qué es `capturado_por`? | Un campo agregado para distinguir los datos de cada integrante, con formato validado en la app y en la base | [06 Base de datos](06-Base-de-datos-Supabase) |
| ¿Cómo evitan guardar miles de registros? | Solo se guarda al pulsar el botón, y como máximo una medición cada 2 s | [05 Funcionamiento](05-Funcionamiento-de-la-aplicación) |
| ¿Qué pasa sin internet? | Los sensores siguen funcionando. Guardar, Historial y Estadísticas muestran el error y la app no se cierra | [05 Funcionamiento](05-Funcionamiento-de-la-aplicación) |
| ¿Quién puede borrar datos? | Solo Josué o el docente, desde el panel. La app no tiene permiso de UPDATE ni de DELETE | [06 Base de datos](06-Base-de-datos-Supabase) |
| ¿Cómo prueban sin el teléfono? | 113 pruebas con fuentes de sensores y repositorios falsos | [07 Evidencias y pruebas](07-Evidencias-y-pruebas) |
| ¿La frecuencia de 50 Hz es exacta? | No: Android no garantiza el periodo pedido | [05 Funcionamiento](05-Funcionamiento-de-la-aplicación) |

## 8. Después de la demostración

- Guarda las capturas o el video de la demostración en `docs/evidencias/` y agrégalos a [07 Evidencias y pruebas](07-Evidencias-y-pruebas).
- Actualiza la tabla de entregables de [Inicio](Home): el entregable 7 pasa a ✅.

[arquitectura]: https://github.com/astalberto/SensorTrack/blob/main/docs/SensorTrack_reparto_y_arquitectura_v3.md
