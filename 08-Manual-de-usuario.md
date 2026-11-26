> Guía para quien usa la app. Para instalarla, ver [04 Instalación y configuración](04-Instalación-y-configuración).

## Requisitos

- Un teléfono Android 7.0 o superior con acelerómetro, giroscopio y GPS.
- La app instalada con la configuración del equipo: la dirección y la clave de la base de datos, y tu nombre de integrante (`alberto`, `josue` o `cody`).
- Internet, para guardar y consultar mediciones. Los sensores funcionan sin internet.
- La ubicación del teléfono activada, si vas a usar el GPS.

## Iniciar la app

1. Abre **SensorTrack**.
2. Mira la primera tarjeta:
   - **Conectado a Supabase**: todo está listo.
   - **Sin conexión**: revisa tu internet y pulsa **Reintentar**.
   - **Supabase sin configurar**: la app se instaló sin la configuración del equipo. Puedes ver los sensores, pero no guardar. Pide una instalación nueva.
3. Debajo debe decir **Capturas a nombre de: \<tu nombre\>**. Si dice *Falta CAPTURADO_POR*, no podrás guardar mediciones.
4. Revisa la tarjeta **Sensores del dispositivo**: cada sensor con ✓ está disponible.

<img src="https://raw.githubusercontent.com/astalberto/SensorTrack/main/docs/evidencias/home_pixel8.png" alt="Pantalla principal con la tarjeta de conexión, los sensores y el menú de módulos" width="220">

## La interfaz

La pantalla principal tiene tres partes:

| Parte | Qué muestra |
|---|---|
| Tarjeta de conexión | Si la app puede guardar en la base, y a nombre de quién |
| Sensores del dispositivo | Acelerómetro, giroscopio y GPS, con ✓ si están disponibles |
| Módulos | Accesos a **Sensores**, **Ubicación**, **Historial** y **Estadísticas** |

- Para volver a la pantalla anterior, usa la flecha ← de la barra superior o el gesto de atrás del teléfono.
- Para actualizar Home, Historial o Estadísticas, desliza la pantalla hacia abajo.
- El botón **Guardar medición** aparece abajo a la derecha en Sensores y en Ubicación.

## Medir con el acelerómetro o el giroscopio

1. En Home, toca **Sensores**.
2. Arriba, elige **Acelerómetro** o **Giroscopio**.
3. Si quieres, cambia la **Frecuencia de muestreo**: 5, 15 o 50 Hz. A más frecuencia, los valores se actualizan más seguido.
4. Toca **Iniciar**. Debajo de las tarjetas aparecerá «Leyendo · última muestra» con la hora.
5. Mueve o gira el teléfono. Los valores X, Y y Z y sus barras cambian en tiempo real:
   - El acelerómetro mide en m/s². Con el teléfono quieto y boca arriba, Z vale cerca de 9,8, que es la gravedad.
   - El giroscopio mide en rad/s. Quieto vale cerca de 0 y crece mientras lo giras.
6. Para guardar, toca **Guardar medición**. Se guardan los valores que se ven en pantalla en ese momento, y aparece *Medición guardada.*
7. Toca **Detener** cuando termines. Si sales de la pantalla o la app pasa a segundo plano, la lectura se detiene sola. Si vuelves a la app sin salir de la pantalla, la lectura continúa.

## Obtener y guardar la ubicación

1. En Home, toca **Ubicación**.
2. Toca **Obtener ubicación**.
3. La primera vez que lo hagas desde que abriste la app, aparece la política de uso de la ubicación. Léela y toca **Acepto**. Si tocas **No acepto**, la app no lee el GPS.
4. Si Android pide permiso de ubicación, concédelo.
5. Espera mientras aparece «Esperando señal GPS…». Puede tardar hasta 20 segundos. En interiores, acércate a una ventana.
6. Verás la latitud, la longitud, la precisión en metros, la fecha y la hora.
7. Toca **Guardar medición** para guardarla.
8. Para tomar otra posición, toca **Actualizar ubicación**.

Para volver a leer la política, toca el ícono del escudo arriba a la derecha.

## Consultar el historial

1. En Home, toca **Historial**. Verás las mediciones de todo el equipo, de la más reciente a la más antigua.
2. Usa los filtros de arriba: **Todos**, **Acelerómetro**, **Giroscopio** o **GPS**. Toca **Solo míos** para ver solo tus mediciones.
3. Baja por la lista y se cargarán más mediciones solas. Al final aparece «No hay más registros».
4. Toca una medición para ver su detalle: todos los valores con sus unidades, la hora local y la hora UTC.

## Ver las estadísticas

1. En Home, toca **Estadísticas**.
2. Revisa las secciones:
   - **Registros**: el total y la cantidad por sensor.
   - **Acelerómetro: máximos y mínimos**: el valor más bajo y el más alto de cada eje.
   - **Última ubicación registrada**.
   - **Evolución de las mediciones**: un gráfico de X (rojo), Y (verde) y Z (azul) en el tiempo.
3. Toca **Acelerómetro** o **Giroscopio**, sobre el gráfico, para cambiar de sensor.
4. Toca un punto del gráfico para ver su valor.
5. Toca ↻ o desliza hacia abajo para actualizar.

## Terminar

1. En Sensores, toca **Detener**.
2. Vuelve a Home con la flecha ←.
3. Cierra la app como cualquier otra. SensorTrack no lee sensores ni ubicación en segundo plano.

## Mensajes frecuentes

| Mensaje | Qué hacer |
|---|---|
| *Todavía no hay datos del sensor para guardar.* | Toca **Iniciar** antes de guardar |
| *Espera N s antes de guardar otra medición.* | Espera unos segundos: se guarda una medición cada 2 s como máximo |
| *Medición guardada.* | La medición quedó en la base |
| *No se pudo conectar con la base de datos…* | Revisa tu internet y vuelve a intentarlo |
| *El GPS está desactivado…* | Toca **Abrir ajustes** y activa la ubicación |
| *Se necesita permiso de ubicación…* | Toca **Reintentar** y concede el permiso |
| *El permiso de ubicación está bloqueado…* | Toca **Abrir ajustes** y permite la ubicación para SensorTrack |
| *No se recibió señal GPS…* | Sal al aire libre o acércate a una ventana y toca **Reintentar** |

La lista completa está en [04 Instalación y configuración](04-Instalación-y-configuración), sección 8.

## Consideraciones y limitaciones

- Solo se guarda lo que tú decides guardar: una medición por toque y como máximo una cada 2 segundos.
- Desde la app no se pueden editar ni borrar mediciones.
- **Todo el equipo ve tus mediciones, incluidas tus ubicaciones.**
- La frecuencia de muestreo es aproximada y depende del teléfono.
- Sin internet, los sensores funcionan, pero no puedes guardar ni ver el historial o las estadísticas.
- Las estadísticas incluyen las mediciones de los tres integrantes. Los máximos y mínimos se calculan sobre las últimas 5000 mediciones del acelerómetro, y el gráfico muestra las últimas 100.
- La app no tiene mapa: la ubicación se muestra en coordenadas.
