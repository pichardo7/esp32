# P4mini — Notas técnicas del ESP32-P4 (JC4880P443)

Registro de todo lo que confirmamos que funciona (y lo que no) durante el desarrollo del dashboard en la pantalla. Sirve como referencia para seguir experimentando sin repetir los mismos errores.

**Enfoque final (el que está en `esp32-p4.yaml`):** el ESP32 no descarga imágenes. Cada 45s pide un JSON pequeño ya procesado a un webhook de n8n (que a su vez le pregunta directo a Postgres vía la API de Grafana) y pinta los datos con widgets nativos de LVGL — labels, badges de color, todo en una sola pantalla scrolleable verticalmente. Se abandonó a propósito un enfoque anterior que renderizaba capturas de pantalla del dashboard de Grafana (ver sección "Enfoque de imagen (abandonado)" al final).

## Hardware

- **Chip:** ESP32-P4 (rev 1.0), RISC-V dual-core @ 360MHz. No tiene WiFi propio.
- **WiFi:** co-procesador ESP32-C6 vía SDIO, componente `esp32_hosted`. Pines: reset=GPIO54, cmd=GPIO19, clk=GPIO18, d0-d3=GPIO14-17, slot 1.
- **Pantalla:** panel MIPI-DSI Guition/JCM **JC4880P443**, nativamente **480×800 (vertical)**. Con `rotation: 270` en LVGL queda lógicamente en 800×480 horizontal.
- **Touch:** GT911 por I2C, dirección 0x5D. Bus I2C también tiene dispositivos en 0x14, 0x18, 0x36 (otros periféricos de la placa — codec de audio, etc.).
- **PSRAM:** 32MB confirmados disponibles (`speed: 200MHz`).
- **Flash:** 16MB.
- **Reset pin del display:** GPIO5. LDO channel 3 a 2.5V alimenta la fase del MIPI-DSI.
- **Backlight:** PWM vía LEDC en GPIO23.

## Componentes ESPHome confirmados funcionando

### Display MIPI-DSI
```yaml
display:
  - platform: mipi_dsi
    id: main_display
    model: JC4880P443   # SIN la "C" al final — con "C" no compila/falla el driver
    update_interval: never
    auto_clear_enabled: false   # true si NO usas LVGL y dibujas por lambda
```
- El soporte de este modelo está en el **core** de ESPHome desde ~2025.12 (PR #12068). **No hace falta** `external_components` ni PRs externas.
- **Importante:** si usas `lvgl:`, la propiedad `rotation:` va en el bloque `lvgl:`, NO en `display:`. Si la pones en `display:` con LVGL activo, falla la validación.

### Touchscreen GT911 — transform confirmado

```yaml
touchscreen:
  - platform: gt911
    calibration:
      x_min: 0
      y_max: 480
      y_min: 0
      x_max: 800
    id: touch_screen
    transform:
      swap_xy: false
      mirror_x: false
      mirror_y: false
```
Con `lvgl: rotation: 270`, la combinación que **sí** funciona para scroll vertical es **los tres flags en `false`** — contraintuitivo, porque la "teoría" de rotación 90/270° sugeriría `swap_xy: true`. Se encontró por prueba y error en hardware real: con `swap_xy: true, mirror_x: true` el scroll vertical respondía al dedo moviéndose izquierda/derecha en vez de arriba/abajo.

⚠️ **No verificado:** el eje horizontal (swipe izquierda/derecha) — al momento de escribir esto ningún widget lo usa, así que si más adelante se agrega algo con gestos horizontales y sale invertido, hay que volver a probar combinaciones ahí.

### WiFi (esp32_hosted)
```yaml
esp32_hosted:
  variant: ESP32C6
  reset_pin: GPIO54
  cmd_pin: GPIO19
  clk_pin: GPIO18
  d0_pin: GPIO14
  d1_pin: GPIO15
  d2_pin: GPIO16
  d3_pin: GPIO17
  active_high: true
  slot: 1
```
- El primer intento de conexión en frío casi siempre falla ("No AP found with compatible security"); conecta bien en el 2do intento (~15-20s). Es normal, se autorecupera.
- La red de prueba es un mesh con dos APs del mismo SSID — se observan "Roam scan" y reconexiones a un BSSID distinto sin que sea un problema real.
- `min_auth_mode: WPA3` se dejó así (la red del sitio lo soporta); si en otra red da problemas de asociación, es sospechoso #1 a probar quitando esa línea.

### Framework / sdkconfig
```yaml
esp32:
  board: esp32-p4
  variant: ESP32P4
  cpu_frequency: 360MHz
  flash_size: 16MB
  framework:
    type: esp-idf
    advanced:
      enable_idf_experimental_features: yes
    sdkconfig_options:
      CONFIG_SPIRAM_RODATA: y
      CONFIG_FATFS_LFN_STACK: "y"
      CONFIG_LWIP_SO_RCVBUF: "y"
      CONFIG_LWIP_MAX_SOCKETS: "16"
      CONFIG_SPIRAM_USE_CAPS_ALLOC: y
      CONFIG_SPIRAM_USE_MALLOC: y
      CONFIG_ESP_TASK_WDT_TIMEOUT_S: "30"
```
- **No fijes** `framework.version`/`platform_version` a mano (esptool roto en versiones viejas de pioarduino).
- **`CONFIG_ESP_TASK_WDT_TIMEOUT_S`**: se subió a 30s porque la primera petición HTTPS en frío puede tardar. **NO intentes `CONFIG_ESP_TASK_WDT: n`** para desactivarlo del todo — el core de ESPHome referencia ese símbolo directamente en un `static_assert`, y si el padre está apagado el símbolo no existe → error de compilación.
- Confirmado en hardware real: incluso con WDT en 30s, una llamada HTTP que se cuelga (ej. servidor no responde) puede tardar más de 30s en total entre el timeout del `http_request` + limpieza interna, y sí llega a disparar el watchdog y reiniciar el equipo. Por eso el `http_request: timeout:` se bajó a 10s (el JSON normal responde en <1s, así que 10s ya es margen de sobra) — deja bastante colchón antes de tocar los 30s del WDT.

## LVGL — layout de una sola página con scroll

En vez de `tabview` con pestañas, todo vive en **un solo `obj` de pantalla completa scrolleable**, con las 4 secciones (Resumen / Problemas / Incidentes / Ancho de Banda) apiladas verticalmente y coordenadas `y` que exceden los 480px de la pantalla — LVGL scrollea solo, sin necesitar más configuración que `scrollable: true` + `scroll_dir: VER`.

```yaml
lvgl:
  rotation: 270
  byte_order: little_endian
  widgets:
    - obj:
        width: 100%
        height: 100%
        scrollable: true
        scroll_dir: VER
        scrollbar_mode: AUTO
        pad_all: 0
        bg_color: 0x111217
        widgets:
          - label: {x: 16, y: 8, text: "RESUMEN", text_font: font_tiny, text_color: 0x9198A1}
          # ...resto de secciones, ver esp32-p4.yaml completo
```

Este mismo patrón (un `obj` a pantalla completa, `scrollable: true`, contenido más alto que la pantalla) también sirvió para el enfoque de imagen abandonado (ver abajo) — es la técnica general para "cualquier cosa más alta que 480px con scroll" en este proyecto.

### Actualizar widgets desde una lambda — el patrón que sí es confiable

La primera versión (con arrays `globals` + funciones lambda anidadas como intermediarios) tenía un bug nunca diagnosticado: varias filas no se actualizaban aunque los datos sí llegaban. Se reescribió sin esa capa intermedia: el callback de `json::parse_json` escribe **directo** sobre los widgets de LVGL, sin pasar por `globals`. Patrón final:

```cpp
lv_obj_t *prob_cc[5] = {id(prob_row0_cc), id(prob_row1_cc), id(prob_row2_cc), id(prob_row3_cc), id(prob_row4_cc)};
for (int i = 0; i < 5; i++) {
  if (i < (int) problemas.size()) {
    JsonObject row = problemas[i];
    lv_label_set_text(prob_cc[i], (row["cc"] | std::string("")).c_str());
    // ...
  } else {
    lv_label_set_text(prob_cc[i], "");  // fila sin datos → vacía
  }
}
```
Los `id(widgetX)` de cada fila se guardan en un array de `lv_obj_t*` **dentro de la misma lambda** (esto sí es válido — es indexado normal en C++ en tiempo de ejecución), y luego se usa un `for` para no repetir el cuerpo 5 veces. Lo que **no** se puede hacer es generar los `id()` dinámicamente a partir de un índice en tiempo de compilación — por eso el array de punteros se arma a mano una sola vez, listando los 5 ids explícitos.

**Gotcha de sintaxis YAML:** las acciones tipo `lvgl.widget.update:`/`lvgl.image.update:` SIEMPRE necesitan la clave `id:` explícita como diccionario, nunca un valor directo.

### tabview — sintaxis correcta (si en algún momento se vuelve a usar pestañas)
```yaml
lvgl:
  widgets:
    - tabview:
        id: main_tabview
        position: bottom
        size: 15%
        tabs:                  # NO "widgets" — la clave se llama "tabs"
          - name: "Mi Pestaña"  # cada tab es un mapping plano: name + widgets, sin wrapper "tab:"
            widgets: [...]
```
La doc pública de ESPHome tenía info desactualizada sobre esto; la fuente de verdad fue el código fuente (`esphome/components/lvgl/widgets/tabview.py`).

### Fuentes
`gfonts://Roboto` funciona directo, sin necesidad de subir archivos .ttf.

## http_request

- El default de `capture_response` es 1KB — el JSON de stats puede pesar más de eso con las 3 listas llenas, así que se usa `max_response_buffer_size: 4096` **en la acción** (`http_request.get:`), no en el bloque `http_request:` de arriba.
- `verify_ssl: true` funciona bien (el ESP32 genera su propio bundle de certificados en compilación — se ve en el log de build: "Generating assembly for certificate bundle").

## Parsing de JSON
```cpp
json::parse_json(body, [](JsonObject root) -> bool {
    int valor = root["campo"] | 0;              // con valor default
    JsonArray arr = root["lista"];
    for (int i = 0; i < (int) arr.size(); i++) {
      std::string x = arr[i]["campo"] | "";
    }
    return true;
});
```
Para valores que pueden venir `null` desde Postgres (ej. `isp1_pct` cuando el CC está "SIN DATOS"), usar `JsonVariant` y `.isNull()` antes de castear a número, si no se corre el riesgo de castear un null a 0.0 silenciosamente sin poder distinguirlo de un valor real de 0.

## Enfoque de imagen (abandonado)

La primera versión mostraba el dashboard de Grafana completo como screenshot (`online_image` + LVGL `image` widget, con scroll para ver todo el alto). Se abandonó por dos motivos:

1. **Carga en Grafana**: había que renderizar un screenshot completo cada 2 minutos (headless Chromium del lado de Grafana) para mantener una caché fresca — con el tiempo eso empezó a notarse como carga extra en la instancia de Grafana.
2. **Confiabilidad de red**: en pruebas de ~70 minutos, cerca de la mitad de los ciclos de descarga de imagen fallaban o se colgaban ~20s antes de fallar, y en una ocasión eso escaló a disparar el watchdog y reiniciar el equipo. El JSON, al ser mucho más chico (unos cientos de bytes vs ~100KB+ de la imagen), es muchísimo más confiable.

Dos hallazgos técnicos de esa etapa, por si se retoma en el futuro:

- **El bug real de "la imagen se descarga pero nunca aparece"**: la acción correcta para refrescar un widget `image` de LVGL enlazado a un `online_image` es `lvgl.image.update` (con `id` **y** `src` explícitos) — `lvgl.widget.update` NO vuelve a asignar el buffer de píxeles de un widget de imagen, solo actualiza estilos. Confirmado tanto en el código fuente del componente como en un caso idéntico reportado en el foro de Home Assistant.
- **`online_image` requiere `Content-Length` real en la respuesta**, no `Transfer-Encoding: chunked` — si el servidor no lo manda, `online_image` interpreta tamaño 0 y corrompe memoria (crash "Instruction address misaligned"). Si se sirve una imagen desde n8n, hay que forzar el header manualmente en el nodo de respuesta.

Los workflows de n8n de esa etapa (**Cache Updater** y **Serve Cached Image**) se dejaron **desactivados** en vez de borrados, por si se quiere retomar el enfoque híbrido (ej. una pestaña con imagen + el resto con JSON).

## Secrets necesarios (`secrets.yaml`, ver `secrets.yaml.example`)
```yaml
wifi_password: "..."
grafana_dashboard_token: "..."   # X-Auth-Token del webhook de stats en n8n
```

## Ideas pendientes
- Verificar el eje horizontal del touch si algún widget futuro lo necesita (ver sección de touchscreen arriba).
- Ver si se puede evitar el "Grafana Assistant" modal por config (solo relevante si se retoma el enfoque de imagen).
- Explorar umbrales de color dinámicos en las tarjetas de Resumen (hoy el color es fijo por tarjeta, no reacciona al valor).
