# p4mini — Dashboard de monitoreo en ESP32-P4

Pantalla ESP32-P4 (board JC4880P443, 480×800 MIPI-DSI + touch GT911) configurada con ESPHome para mostrar en tiempo real el estado de un dashboard de monitoreo de red (Grafana + Postgres, proyecto Podemos) — completamente independiente de Home Assistant.

## Arquitectura

```
ESP32-P4 (LVGL)  --45s--> n8n webhook  --SQL-->  Grafana /api/ds/query  -->  Postgres
     ^ dibuja JSON en widgets nativos (labels, badges de color)
```

El ESP32 **nunca** habla directo con Grafana ni con Postgres. Cada 45 segundos hace un `GET` autenticado (header `X-Auth-Token`) a un webhook de n8n, que a su vez le pide a Grafana los datos ya procesados (agregados/formateados en SQL con `json_build_object`) y responde un JSON pequeño. El ESP32 solo parsea ese JSON y actualiza texto/colores de widgets LVGL ya existentes — no descarga imágenes ni renderiza nada pesado.

Se evaluó y **se abandonó a propósito** un enfoque anterior que mostraba un screenshot del dashboard completo (ver "Enfoque de imagen (abandonado)" en `docs/p4mini-notas.md`) por carga extra en Grafana y por ser menos confiable en red que el JSON.

## Archivos

- [`esp32-p4.yaml`](esp32-p4.yaml) — configuración completa de ESPHome (hardware, LVGL, polling de datos).
- [`secrets.yaml.example`](secrets.yaml.example) — plantilla de secrets (copiar a `secrets.yaml`, nunca commitear el real).
- [`p4mini-notas.md`](p4mini-notas.md) — bitácora técnica: qué funciona, qué no, y por qué (bugs de watchdog, sintaxis de LVGL, transform de touch, etc.).
- [`n8n/stats-workflow.md`](n8n/stats-workflow.md) — documentación del workflow de n8n que sirve el JSON (webhook, query SQL, forma de la respuesta).

## Setup

1. Copia `secrets.yaml.example` a `secrets.yaml` y llena `wifi_password` y `grafana_dashboard_token` (este último debe coincidir con la credencial `X-Auth-Token` del webhook en n8n).
2. Compila y sube con ESPHome (`esphome run esp32-p4.yaml`), o desde la integración de ESPHome en Home Assistant.
3. El backend en n8n (`https://n8n.apg.dev/webhook/esp32-dashboard/grafana-render`) ya debe estar publicado — ver `n8n/stats-workflow.md`.

## Hardware

- ESP32-P4 (RISC-V, sin WiFi propio) + co-procesador ESP32-C6 vía `esp32_hosted` para WiFi.
- Panel MIPI-DSI JC4880P443, 480×800 nativo, rotado a 800×480 lógico vía LVGL.
- Touch capacitivo GT911.

Detalles completos de pines, gotchas de compilación y decisiones de diseño en [`docs/p4mini-notas.md`](docs/p4mini-notas.md).
