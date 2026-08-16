# n8n — ESP32 P4 Dashboard - Grafana Stats

Workflow que el ESP32 consulta cada 45s (vía `interval:` en `esp32-p4.yaml`). Es el único backend activo — no renderiza nada, solo consulta Postgres directo a través de la API de Grafana, así que no le agrega carga al servidor de Grafana sin importar la frecuencia.

**Webhook:** `GET https://n8n.apg.dev/webhook/esp32-dashboard/grafana-render`
**Auth:** header `X-Auth-Token` (debe coincidir con `grafana_dashboard_token` en `secrets.yaml`)

## Nodos

1. **Grafana Stats Webhook** (`n8n-nodes-base.webhook`) — recibe el GET, valida el header.
2. **Query Stats** (`n8n-nodes-base.httpRequest`) — `POST` a `https://grapaha.podemos.co/api/ds/query` con credencial de Service Account de Grafana (Header Auth, rol Viewer). Body: una sola query SQL contra el datasource Postgres (`ruijie-monitoring-pg`) que arma el JSON completo del lado del servidor con `json_build_object`/`json_agg`, para no tener que ensamblar nada en el ESP32.
3. **Respond With Stats** (`n8n-nodes-base.respondToWebhook`) — responde `{{ $json.results.A.frames[0].data.values[0][0] }}` (el objeto JSON construido por la query).

## Forma del JSON de respuesta

```json
{
  "resumen": {
    "ccs_reportando": 14,
    "ccs_con_degradacion": 0,
    "ccs_sin_datos": 2,
    "incidentes_abiertos": 4
  },
  "problemas": [
    {"cc": "ATIZAPAN", "estado": "SIN DATOS", "isp1_pct": null, "isp2_pct": null, "lan_pct": null}
  ],
  "incidentes": [
    {"cc": "ATIZAPAN", "enlace": "ISP2", "metric": "agent_silence_seconds", "sev": "critical"}
  ],
  "ancho_banda": [
    {"cc": "CCZUM", "enlace": "ISP1", "diagnostico": "Laptop a 10Mbps"}
  ]
}
```

`problemas`, `incidentes` y `ancho_banda` vienen limitados a 5 filas cada uno (`LIMIT 5` en el SQL) para que quepan cómodo en la pantalla sin tener que paginar.

## Query SQL (resumen)

La query real vive en el nodo "Query Stats" del workflow en n8n (`workflow ID 0jdCCrFsIgNQ9bhO`, proyecto en `https://n8n.apg.dev`). En resumen calcula, por centro (`monitoring.sites`), el estado de cada enlace a partir de `monitoring.ping` (ventana de 5 minutos, pérdida de paquetes/RTT contra 1.1.1.1, 8.8.8.8, 9.9.9.9 para WAN y el resto para LAN), clasifica cada CC en `OK / DEGRADADO / CRITICO / CAIDO / SIN DATOS`, cuenta incidentes abiertos desde `monitoring.incidents`, y calcula el ancho de banda tope (`monitoring.speedtest`, ventana 7 días) para detectar cables/puertos topados.

## Workflows retirados (abandonados a propósito)

Hubo dos workflows adicionales — **"ESP32 P4 Dashboard - Cache Updater"** (Schedule cada 2 min, renderizaba el dashboard completo de Grafana a imagen) y **"ESP32 P4 Dashboard - Serve Cached Image"** (webhook que servía esa imagen cacheada al ESP32) — que quedaron **desactivados** intencionalmente. Ver la sección "Enfoque de imagen (abandonado)" en `docs/p4mini-notas.md` para el porqué.
