# Repeater y Room Server de MeshCore en Puerto Rico

Para infraestructura fija (techos, torres, montañas, equipos solares), configurada desde la app de Android o iOS.

- Autor: WP4TZV
- Malla: Puerto Rico, región US (902–928 MHz)
- Firmware estable: **v1.19.0**
- Última revisión: diciembre 2026

## 1. Resumen rápido

| Pregunta | Respuesta corta |
|---|---|
| ¿Quiero extender la cobertura de la malla? | Repeater |
| ¿Un grupo necesita mensajes que queden guardados (club, CERT, evento, huracán)? | Room Server |
| ¿Puedo usar un solo equipo como Repeater y Room Server? | Se puede, pero no se recomienda. Usa dos equipos |
| ¿El nodo se va a mover (mochila, carro)? | Companion, nunca Repeater |
| ¿Ya hay un repeater fuerte en el mismo techo o cerro? | No pongas otro ahí; busca otro punto alto |
| ¿Dónde se administra? | App MeshCore → Contacts → el repeater → Remote Management |

La altura y la energía estable valen más que la potencia. Un repeater en un cerro con línea de vista sirve más que diez en techos de urbanización.

## Tu primer Repeater, paso a paso

Si es tu primer Repeater, sigue estos pasos en orden. El resto de la guía es para consultar.

**Necesitas dos nodos.** El Repeater no se conecta por Bluetooth. Tu teléfono habla con tu Companion, y el Companion habla con el Repeater por radio:

```text
Teléfono  ── Bluetooth ──  Companion  ── radio LoRa ──  Repeater
```

### Paso 1. Prepara los nodos

1. Ten tu Companion listo y conectado a la app. Si no lo tienes, empieza por la [guía de Companion](meshcore-companion-pr.md#tu-primer-companion-paso-a-paso).
2. Busca el nodo que va a ser Repeater, un cable USB que pase datos y una computadora con Chrome o Edge.
3. **Conecta la antena del Repeater antes de darle energía.** Transmitir sin antena puede dañar el radio.

**Debes ver:** tu Companion conectado en la app.

### Paso 2. Instala el firmware

1. Conecta el Repeater a la computadora por USB.
2. Abre <https://flasher.meshcore.io/> y escoge tu nodo.
3. Escoge Repeater y la versión v1.19.0.
4. Si el nodo es nuevo o tenía otro firmware, usa *Erase*. Borra todo lo que tenía guardado.
5. Instala y espera a que termine. No desconectes el cable.

**Debes ver:** el instalador termina sin errores.

**Si la computadora no encuentra el nodo:** prueba otro cable. Muchos cables USB solo cargan.

### Paso 3. Configúralo por USB

No te saltes este paso. Si el radio del Repeater no es igual al de tu Companion, no se escuchan y no puedes entrar desde la app.

1. Con el cable todavía conectado, abre <https://config.meshcore.io/> y conecta el Repeater.
2. Pon estos valores:

| Ajuste | Qué poner |
|---|---|
| Preset | USA/Canada (Recommended) |
| Nombre | `PR-<PUEBLO>-<SITIO>`, por ejemplo `PR-JAY-CerroPunta` |
| Contraseña de admin | Una tuya. La de fábrica es `password` y todo el mundo la sabe |

3. Guarda los cambios. Anota la contraseña: la necesitas en el paso 4.
4. Cierra esa página, vuelve a <https://flasher.meshcore.io/> y abre la consola (*Console*). Escribe estos comandos, uno a la vez:

```text
set path.hash.mode 1
get path.hash.mode
get radio
```

**Debes ver:** `1` en el path hash (quiere decir 2 bytes) y 910.525, 62.5, 7 y 5 en el radio.

### Paso 4. Entra desde la app

1. Deja el Repeater encendido cerca de ti. Escribe `advert` en la consola para que se anuncie.
2. En la app, abre Contacts y busca el nombre de tu Repeater.
3. Tócalo y luego toca Remote Management. Espera el temporizador y toca Continue.
4. Escribe la contraseña de admin y toca Login.

**Debes ver:** la pantalla de administración de tu Repeater.

**Si no aparece o no te deja entrar:** ve a §9.

### Paso 5. Termina los ajustes

En Remote Management → Settings:

1. **Latitude / Longitude:** las coordenadas de donde lo vas a montar. Si es tu casa, usa 2 decimales para que el mapa no enseñe tu calle.
2. **Owner info:** tu indicativo o un contacto.
3. **Guest password:** una contraseña distinta a la de admin.
4. **Advert interval:** 240 minutos. **Flood advert interval:** 12 horas.
5. **Repeat:** On.
6. Toca Save.
7. Toca Sync Clock y después Advert.

Deja los demás ajustes como vienen. Los tiempos de espera (§6.4) se ajustan después.

**Debes ver:** si sales y vuelves a entrar, los valores siguen ahí.

### Paso 6. Pruébalo en la casa

1. Desconecta el USB de la computadora y dale la energía que va a usar cuando lo montes.
2. Entra otra vez a Remote Management y toca Sync Clock.
3. Abre Status.

**Debes ver:** la batería y el tiempo encendido. Déjalo así un día antes de subirlo: es más fácil arreglarlo en la mesa que en el techo.

### Paso 7. Móntalo y prueba otra vez

1. Apágalo, móntalo, conecta la antena y por último dale energía.
2. Entra desde la app, toca Sync Clock y después Advert.
3. Baja y prueba que puedes entrar desde donde lo vas a administrar.
4. Envía un mensaje de canal y mantenlo presionado en la app.

**Debes ver:** tu Repeater entre los que retransmitieron el mensaje. En las próximas horas deben salir otros repeaters en Remote Management → Settings → Neighbours. Si no hay ninguno al alcance, la lista se queda vacía.

**Después de una semana:** cuenta los vecinos y ajusta los tiempos de espera con la [calculadora de repetidores](#/calculadora).

## 2. Qué hace cada rol

| | Repeater | Room Server | Companion |
|---|---|---|---|
| Retransmite paquetes de otros | Sí | No (por defecto) | No |
| Guarda mensajes para quien se conecte después | No | Sí | No |
| Se administra a distancia desde la app | Sí | Sí | No aplica |
| Lleva un teléfono conectado | No | No | Sí |
| Dónde suele estar | Fijo, en un sitio alto | Fijo, con buena cobertura | Contigo |

- Un Room Server funciona como un buzón o un BBS: cuando alguien entra, recibe los mensajes que no ha visto, hasta 32 a la vez.
- Un Room Server puede activar "Repeat", pero la documentación oficial no lo recomienda porque no tiene todas las funciones de administración del firmware Repeater. Es mejor tener dos equipos separados.

## 3. Radio de la isla (igual en todos los nodos)

| Ajuste | Valor en PR |
|---|---|
| Preset | USA/Canada (Recommended) |
| Frecuencia | 910.525 MHz |
| Bandwidth | 62.5 kHz |
| Spreading factor | 7 |
| Coding rate | 5 |
| Path hash | 2 bytes |
| Firmware | **v1.19.0** (1.14 como mínimo para rutas de 2 bytes) |

Si el repeater no tiene exactamente la misma configuración de radio que los companions, no se oyen. Es la razón más común detrás de "no veo mi repeater".

## 4. Antes de empezar

### 4.1 Lo que necesitas

- Un Companion BLE aparte, porque el Repeater no se conecta por Bluetooth. Tiene que estar configurado para PR (ver `meshcore-companion-pr.md`) y conectado a la app.
- La app MeshCore (de Liam Cottle) en Android o iOS, actualizada.
- El equipo que va a ser repeater o room server, con la antena conectada antes de encenderlo.

### 4.2 Hardware recomendado

| Uso | Equipo |
|---|---|
| Solar, sin mantenimiento | nRF52840: RAK4631 (WisBlock), SenseCAP Solar P1 Pro, Heltec T114 |
| Con electricidad de la casa | ESP32-S3: Heltec V3/V4, XIAO S3 con Wio-SX1262 |
| Antena | Externa de 915 MHz, con cable corto de baja pérdida |

### 4.3 Android y iOS

La app y sus menús son iguales en las dos plataformas. Lo que cambia son los permisos:

| | Android | iOS |
|---|---|---|
| Permiso de Bluetooth | "Dispositivos cercanos" (Android 12 o más nuevo) | "Bluetooth" |
| Permiso de ubicación | Hace falta para el mapa y la posición | Hace falta para el mapa y la posición |
| En segundo plano | Saca la app de la optimización de batería para que no corte el Bluetooth | Deja la app abierta mientras administras el equipo; iOS puede pausar el Bluetooth en segundo plano |

En las dos plataformas, Remote Management hace esperar unos segundos antes de entrar. Esa espera desaparece si apoyas a los desarrolladores de la app.

## 5. Primer arranque (una sola vez)

1. **Instala el firmware** desde una computadora con Chrome o Edge en <https://flasher.meshcore.io/>:
   - Escoge tu dispositivo, luego Repeater o Room Server, y la versión v1.19.0.
   - Marca *Erase* si es una instalación nueva.
   - Si el instalador te deja escoger la región, escoge USA/Canada (Recommended).
2. Haz la configuración inicial por USB en <https://config.meshcore.io/>. Es una página con formularios, no una consola. No te saltes este paso: con otro radio, el Companion no lo escucha. Pon el preset USA/Canada, cambia la contraseña de admin, guarda y presiona Send Advert.
3. Desde aquí en adelante todo se hace desde el teléfono.

**La contraseña de admin de fábrica es pública (`password`).** Cámbiala la primera vez que entres, sea por la web o por la app.

## 6. Configurar un Repeater desde la app (Android e iOS)

Antes de empezar, conecta tu companion a la app por Bluetooth. La primera vez, el repeater tiene que estar encendido cerca; en la misma habitación está bien.

### 6.1 Encontrar el repeater

1. Abre la app y ve a la pestaña Contacts.
2. Si no aparece, espera a que el repeater recién encendido envíe su advert, o toca en la app el ícono de advert (el de señal) para anunciarte y refresca.
3. El repeater aparece con un ícono de torre.

### 6.2 Entrar a Remote Management

1. Toca el repeater y luego Remote Management (o el ícono de torre).
2. Espera que termine el temporizador y toca Continue.
3. Escribe la contraseña de admin y toca Login.
4. Marca Remember password solo si tu teléfono tiene bloqueo de pantalla.

### 6.3 Ajustes del Repeater

Dentro de Remote Management, en Settings:

| Ajuste en la app | Valor recomendado en PR | Nota |
|---|---|---|
| Name | `PR-<PUEBLO>-<SITIO>` (por ejemplo `PR-SJU-Hatorey` o `PR-JAY-CerroPunta`) | Así es más fácil leer rutas y mapas |
| Latitude / Longitude | Las coordenadas exactas del sitio | Si está en tu casa, redondea a 2 decimales (ver abajo) |
| Owner info | Tu indicativo o un contacto (por ejemplo `@CoquiDelCerro en Discord`) | Para que te encuentren si hay un problema |
| Admin password | Una contraseña fuerte que no uses en otro sitio | Nunca dejes la de fábrica |
| Guest password | Una contraseña que compartas con la comunidad | Con guest solo se ven estadísticas |
| Radio / Preset | USA/Canada (Recommended) | El equipo se reinicia al aplicarlo |
| TX power | 22 dBm (el máximo normal de un SX1262) | Si usas un amplificador, ver §10 |
| Advert interval (local, zero-hop) | 240 min (4 h) | |
| Flood advert interval | 12 h | Más seguido gasta tiempo de aire en toda la isla |
| Path hash size | 2 bytes | Si no sale en la app, usa el comando `set path.hash.mode 1` en Command Line |
| Repeat | On | Es su trabajo |

**Precisión de la posición:** los mapas dibujan las rutas y los vecinos con la posición de cada repeater. MeshCore no tiene una barra de precisión: la precisión depende de cuántos decimales escribas. En Puerto Rico:

| Decimales | Ejemplo | Precisión aproximada |
|---|---|---|
| 4 | `18.2208, -66.5901` | 11 m (36 ft) |
| 3 | `18.221, -66.590` | 110 m (365 ft) |
| 2 | `18.22, -66.59` | 1.1 km (0.7 millas) |

- **Cerro, torre o techo que no es una casa:** las coordenadas exactas. Si la posición está a una milla de donde está de verdad, las líneas salen torcidas y no sabes qué repeater escucha a cuál.
- **En tu casa:** 2 decimales. El mapa enseña el sector, pero no tu calle.

Al terminar:

1. Toca Save.
2. Ve a Settings → Sync Clock. La hora se toma del teléfono.
3. Ve a Settings → Advert para anunciar el repeater en la malla.

### 6.4 Tiempos de espera según la función y los vecinos

**Si el Repeater es nuevo, sáltate esta sección.** Funciona con los valores de fábrica. Vuelve después de una semana, cuando sepas qué vecinos oye.

Antes de retransmitir, cada repeater espera un tiempo al azar para no chocar con sus vecinos. Mientras más vecinos oye, más espacio necesita. Son tres ajustes:

| Ajuste | En la app | Qué hace | De fábrica |
|---|---|---|---|
| `txdelay` | TX delay | Espera antes de retransmitir mensajes de canal | 0.5 |
| `direct.txdelay` | Direct TX delay | Espera antes de retransmitir mensajes directos | 0.3 |
| `rxdelay` | RX delay | Espera antes de atender lo recibido, para dar prioridad a las señales fuertes | 0 (no espera) |

Para volver a los valores de fábrica, ponlos como salen en esta tabla.

La forma más fácil es la [calculadora de repetidores](#/calculadora): pegas la lista de vecinos y te da los valores, los comandos y una prueba para comparar antes y después. Usa estas mismas tablas.

Primero, escoge según para qué sirve el repeater:

| Función | Ejemplos en PR | txdelay | direct.txdelay | rxdelay |
|---|---|---|---|---|
| Cobertura local | Balcón, interior, azotea baja que da señal a Companions cerca | 0.5 | 0.3 | 0 |
| Enlace entre repeaters | Cerro Punta, Monte Jayuya, Maravilla, picos de El Yunque | Tabla de abajo | Tabla de abajo | Tabla de abajo |
| Las dos cosas | Torres en lomas, edificios altos en Hato Rey o Condado | Tabla de abajo | Tabla de abajo | 0 |

Para enlace y para las dos cosas, los valores dependen de los **vecinos que cuentan**: los otros repeaters que el tuyo escucha bien y hace poco. Míralos en Remote Management → Settings → Neighbours. Un vecino cuenta si cumple las tres condiciones:

- **Directo:** tu Repeater lo escucha sin otro repeater en el medio. Todos los que salen en Neighbours son directos.
- **Buena señal:** su SNR es mayor de 0 dB. El SNR compara la señal con el ruido; mientras más alto, mejor se escucha.
- **Reciente:** lo escuchó en los últimos 14 días.

Por ejemplo, ves 6 vecinos. Dos tienen SNR negativo y otro lleva un mes sin escucharse. Esos 3 no cuentan, así que buscas el **3** en esta tabla:

| Vecinos que cuentan | txdelay | direct.txdelay | rxdelay (solo enlace) |
|---|---|---|---|
| 0 | 1.0 | 0.4 | 2 |
| 1 | 1.1 | 0.5 | 2 |
| 2–3 | 1.2 | 0.6 | 3 |
| 4 | 1.3 | 0.7 | 3 |
| 5 | 1.4 | 0.7 | 3 |
| 6 | 1.5 | 0.7 | 4 |
| 7 | 1.6 | 0.8 | 4 |
| 8 | 1.7 | 0.8 | 4 |
| 9 | 1.8 | 0.8 | 5 |
| 10 | 1.9 | 0.9 | 6 |
| 11 | 2.0 | 0.9 | 7 |
| 12 o más | 2.0 | 0.9 | 8 |

- Los valores por vecinos salen del [white paper de ajuste de radio](https://cdme.sh/repeaters/radio-tuning-whitepaper) (rev. 1.1, §9.4.2). Con 12 vecinos o más sugiere `txdelay` de 2.1 a 2.5, pero MeshCore acepta hasta 2.0.
- Para cobertura local, `rxdelay 0` deja que el repeater atienda enseguida los mensajes débiles que quizá solo él escucha. Si oye 4 repeaters o más, mide la entrega de canal antes de subir `txdelay`.
- En un repeater temporal (trípode en un evento o una emergencia), escoge la función que va a cumplir y recalcula cuando ya esté puesto.
- Cambia un ajuste a la vez y comprueba si llegan más mensajes. La calculadora trae una prueba de campo para eso.
- Revisa Neighbours después de una semana y recalcula si oye más o menos vecinos de lo esperado.

### 6.5 Regiones (opcional)

Desde la app puedes descubrir y administrar las regiones del repeater en Remote Management → Settings → Manage Regions. Úsalo solo cuando la comunidad acuerde nombres de región para la isla. Mientras tanto, déjalo como viene.

### 6.6 Comandos CLI (opcional)

Con estos comandos configuras el Repeater sin buscar cada menú. Escríbelos **uno a la vez** en uno de estos sitios:

- **Por USB:** la consola (*Console*) de <https://flasher.meshcore.io/>. Úsala la primera vez.
- **A distancia:** Remote Management → Command Line, en la app.

**Configuración para PR.** Cambia lo que está entre `< >` y no escribas esos símbolos:

```text
set radio 910.525,62.5,7,5
set tx 22
password <contraseña de admin>
set guest.password <contraseña de guest>
set name PR-<PUEBLO>-<SITIO>
set lat 18.22
set lon -66.59
set owner.info <tu indicativo>
set path.hash.mode 1
set advert.interval 240
set flood.advert.interval 12
set repeat on
reboot
```

- **Ten cuidado con `set radio` a distancia.** Si te equivocas en un número, pierdes contacto con el Repeater y tienes que arreglarlo por USB.
- **`set tx 22`** es para un nodo sin amplificador. Si el tuyo tiene uno, por dentro o por fuera, busca el valor en su manual y mira §10.
- **`set lat` y `set lon`:** pon las coordenadas de tu sitio. Si es tu casa, usa 2 decimales.
- **`password`** repite la contraseña en la respuesta. No compartas capturas de esa pantalla.
- **`reboot`** no contesta. Es normal.

**Después de reiniciar:**

| Comando | Qué hace |
|---|---|
| `ver` | Enseña la versión del firmware |
| `get radio` | Enseña el radio. Debe decir 910.525, 62.5, 7 y 5 |
| `get name` | Enseña el nombre |
| `get path.hash.mode` | Debe decir `1`, que son 2 bytes |
| `clock` | Enseña la hora en UTC, 4 horas más que en PR |
| `clock sync` | Pone la hora de tu Companion. Úsalo desde la app; por USB, usa `time` (§9) |
| `advert` | Anuncia el Repeater en toda la malla |
| `neighbors` | Enseña hasta 8 vecinos |

Los comandos para los tiempos de espera te los da la [calculadora de repetidores](#/calculadora). La lista completa está en la [referencia oficial](https://docs.meshcore.io/cli_commands).

## 7. Configurar un Room Server desde la app (Android e iOS)

### 7.1 Administración

1. En Contacts, toca el Room Server, luego Remote Management, escribe la contraseña de admin y toca Login.
2. En Settings:

| Ajuste en la app | Valor recomendado | Nota |
|---|---|---|
| Name | `PR-<GRUPO>-Room` (por ejemplo `PR-ARES-Room` o `PR-Yunque-Room`) | |
| Latitude / Longitude | Donde está el equipo | Igual que en el Repeater: exactas, o 2 decimales si está en una casa |
| Owner info | El contacto de quien lo administra | |
| Admin password | Fuerte, que no uses en otro sitio | |
| Guest password | La clave del grupo | Nunca la dejes vacía (ver abajo) |
| Read-only | Off: solo entra quien tiene la contraseña, y puede escribir. On: además, cualquiera sin la contraseña puede entrar a leer | Para un boletín, ponlo en On y no compartas la guest password |
| Repeat | Off | Usa un repeater aparte |
| Radio / Preset | USA/Canada (Recommended) | |

3. Toca Save, luego Sync Clock y luego Advert.

**Nunca dejes la Guest password vacía.** Hay un problema conocido: si guest está en blanco, quien entra sin contraseña puede escribir aunque actives Read-only. Pon siempre una contraseña, aunque no la compartas.

### 7.2 Cómo entra un usuario al room

1. En Contacts, toca el room (tiene ícono de grupo).
2. Escribe la guest password del grupo y toca Login.
3. Se descargan los mensajes que no ha visto. Desde ahí puede leer y publicar.

### 7.3 Para qué se usa en PR

- Clubes de radio, ARES/RACES, CERT municipal.
- Boletín durante huracanes: refugios, agua, estado de las carreteras.
- Eventos: carreras, triatlones, actividades de la comunidad.
- Coordinación entre quienes mantienen repeaters.

### 7.4 Comandos CLI para un Room Server (opcional)

Escríbelos **uno a la vez** en los mismos sitios que los del Repeater (§6.6). Los avisos sobre `set radio`, `set tx` y `password` también aplican aquí. Cambia lo que está entre `< >` y no escribas esos símbolos:

```text
set radio 910.525,62.5,7,5
set tx 22
password <contraseña de admin>
set guest.password <contraseña del grupo>
set allow.read.only off
set repeat off
set name PR-<GRUPO>-Room
set lat 18.22
set lon -66.59
set owner.info <contacto de quien lo administra>
set path.hash.mode 1
set advert.interval 240
set flood.advert.interval 12
reboot
```

- **`set guest.password`:** quien tenga esta contraseña puede leer y escribir. Nunca la dejes vacía ni uses `hello`, la que sale en la documentación.
- **Para un boletín:** usa `set allow.read.only on` y no compartas la guest password. Cualquiera puede leer, y solo escribe quien tenga una contraseña.

**Después de reiniciar:**

| Comando | Qué hace |
|---|---|
| `ver` | Enseña la versión del firmware |
| `get radio` | Enseña el radio. Debe decir 910.525, 62.5, 7 y 5 |
| `get repeat` | Debe decir `off` |
| `get allow.read.only` | `off` para un grupo, `on` para un boletín |
| `clock sync` | Pone la hora de tu Companion. Úsalo desde la app; por USB, usa `time` (§9) |
| `advert` | Anuncia el Room Server en toda la malla |
| `room.post <mensaje>` | Publica un mensaje a nombre del Room Server, por ejemplo `room.post Refugio abierto en la escuela` |

## 8. Verificación

Desde tu companion, con el equipo ya instalado en su sitio:

| Prueba | Dónde en la app | Qué debe pasar |
|---|---|---|
| Aparece en los contactos | Contacts | Sale con ícono de torre (repeater) o de room |
| Entrada remota | El contacto → Remote Management | Entras con la contraseña de admin |
| Estado | Remote Management → Status | Ves batería, tiempo encendido, paquetes y errores |
| Vecinos | Remote Management → Settings → Neighbours | Ves otros repeaters que oye, con su barra de señal |
| Ruta | El contacto → Path trace | El repeater aparece en la ruta |
| Mensajes del canal | Mantén presionado un mensaje del canal | Muestra qué repeaters lo retransmitieron |

## 9. Errores comunes

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| No aparece en Contacts | Radio distinta a la del companion | Confirma el preset USA/Canada en los dos |
| No aparece en Contacts | No ha enviado su advert | Con los dos encendidos cerca, escribe `advert` en la consola USB |
| No aparece en Contacts | El Repeater tiene la hora incorrecta | Corrígela con el comando `time` por USB, con los segundos de [epochconverter.com](https://www.epochconverter.com) (por ejemplo `time 1796600000`) |
| No sale por Bluetooth | Es normal: un Repeater no usa Bluetooth | Conecta el teléfono a tu Companion y entra por Remote Management |
| No te deja entrar | Contraseña equivocada o estás fuera de alcance | Acércate y revisa la contraseña |
| Hora incorrecta después de reiniciar | El equipo no tiene reloj con batería | Settings → Sync Clock |
| Se desconecta mientras lo administras (iOS) | iOS pausa el Bluetooth en segundo plano | Deja la app abierta |
| Se desconecta mientras lo administras (Android) | Optimización de batería | Saca la app de la optimización |
| Cualquiera puede escribir en el room | Guest password vacía | Pon una guest password |
| Muchos errores en Status | Colisiones con los vecinos | Vuelve a contar los vecinos y ajusta los tiempos de espera (§6.4) |

## 10. Energía y sitio

| Sitio | Qué hacer |
|---|---|
| Montaña sin electricidad | nRF52 con panel solar y batería LiFePO4 o 18650 (3000 mAh o más cada una), caja IP65 o mejor, panel mirando al sur |
| Techo con electricidad | Batería de respaldo; en un huracán la luz se va por días |
| Torre comercial | Permiso del dueño, protección contra rayos, equipo identificado |
| Temporal | Trípode o mástil telescópico, batería grande |

**FCC (902–928 MHz, §15.247):** el máximo es 30 dBm conducidos y 36 dBm EIRP. Con 22 dBm y antenas de 3 a 8 dBi quedas muy por debajo. Si usas un amplificador externo, suma también la ganancia de la antena.

**Huracanes:** lo que hace valiosa la malla en PR es que siga funcionando durante apagones largos. Calcula la batería para varios días nublados seguidos, no para una sola noche.

## 11. Checklist

- [ ] Firmware v1.19.0
- [ ] Contraseña de admin cambiada; guest password puesta
- [ ] Preset USA/Canada (Recommended) en el repeater y en tu companion
- [ ] Path hash en 2 bytes
- [ ] Nombre `PR-<PUEBLO>-<SITIO>`, coordenadas y owner info
- [ ] Advert cada 4 h y flood advert cada 12 h
- [ ] Después de una semana: tiempos de espera según la función y los vecinos (§6.4)
- [ ] Sync Clock y Advert hechos
- [ ] Room Server: Repeat en Off y Read-only decidido
- [ ] Probado desde el companion: Login, Status, Neighbours y Path trace
- [ ] Antena conectada antes de darle energía
- [ ] Energía calculada para un apagón largo

## 12. Fuentes

- [MeshCore: versiones publicadas (v1.19.0, 3 de diciembre de 2026)](https://github.com/meshcore-dev/MeshCore/releases)
- [MeshCore: preguntas frecuentes (Room Server, administración remota)](https://github.com/meshcore-dev/MeshCore/blob/main/docs/faq.md)
- [MeshCore: referencia de comandos (contraseñas por defecto)](https://docs.meshcore.io/cli_commands)
- [Gulf Coast Mesh: instalación de un repeater (pasos en la app)](https://dev-lameshsite.vercel.app/docs/meshcore-repeater-setup)
- [Puget Mesh: Remote Management](https://github.com/pugetmesh/pugetmesh.github.io/issues/52)
- [MichMesh: perfiles de tiempos de espera](https://michmesh.net/docs/MeshCore/Repeater-Setup)
- [MeshCore, issue #2123: valores de espera](https://github.com/meshcore-dev/MeshCore/issues/2123)
- [MeshCore, PR #2938: Room Server sin guest password](https://github.com/meshcore-dev/MeshCore/pull/2938)
- [App MeshCore: lista de cambios (regiones e identidad por Remote Management)](https://www.apkmirror.com/?p=12449508)
