# pfSense System Dashboard para Grafana & VictoriaMetrics / Prometheus

Dashboard completo para **Grafana (v11 - v13+)** diseñado para monitorizar firewalls **pfSense** mediante **Telegraf** y **VictoriaMetrics** (compatible también con **Prometheus**).

> **Créditos:** Este proyecto está basado en el excelente diseño visual y estructura de [VictorRobellini/pfSense-Dashboard](https://github.com/VictorRobellini/pfSense-Dashboard), reescrito y adaptado desde cero para sustituir InfluxDB/InfluxQL por consultas **PromQL / MetricsQL** nativas para **VictoriaMetrics y Prometheus**, además de añadir nuevas visualizaciones y compatibilidad con el esquema JSON v2 de Grafana 13.

## ✨ ¿Qué incluye este Dashboard?

* **Estado del Hardware:** Usuarios activos, Uptime, Carga de CPU total y por núcleo, Load Average, Memoria RAM/SWAP, Uso de disco ZFS y Sensores de temperatura.
* **Estadísticas de pfBlockerNG:** Top 10 IPs bloqueadas (IN/OUT), Puertos y Protocolos más bloqueados, Mapa GeoIP de ataques entrantes y Top 10 dominios/feeds DNSBL bloqueados.
* **Salud de Red y Gateways:** Latencia RTT, Jitter y pérdida de paquetes (`dpinger`), además de tabla resumen en tiempo real con estado de enlace (`UP/DOWN`), tráfico de subida/bajada y errores por interfaz.
* **Desglose por Interfaz (WAN y LAN):** Filas dinámicas repetibles por cada interfaz con ancho de banda (bits/s), consumo mensual acumulado y tasa de paquetes/drops por segundo.

## 🛠️ Requisitos

1. **pfSense** con el paquete **Telegraf** configurado enviando métricas en formato Prometheus / Influx line protocol hacia VictoriaMetrics (incluyendo los scripts de recolección de interfaces, gateways y logs de pfBlockerNG).
2. **VictoriaMetrics** (o Prometheus) como base de datos de series temporales.
3. **Grafana** (probado en Grafana v13.0+, requiere el plugin oficial `victoriametrics-metrics-datasource` o el datasource nativo de Prometheus).

## 📂 Estructura del repositorio

```text
├── grafana/
│   └── pfsense-dashboard-victoriametrics.json
├── plugins/
│   ├── telegraf_pfifgw.php
│   └── telegraf_temperature.sh
├── telegraf/
│   └── telegraf_additional.conf
├── LICENSE
└── README.md
```

## ⚙️ Configuración y Despliegue

1. **Subir los scripts:** Copia los archivos de `plugins/` a `/usr/local/bin/` en pfSense y asigna permisos de ejecución (`chmod 755`).
2. **Configurar Telegraf:** Añade la configuración de entrada para los scripts y los logs de `pfBlockerNG` (`dnsbl.log` e `ip_block.log`) en la sección *Additional configuration for Telegraf* (disponible en `telegraf/telegraf_additional.conf`). Recuerda poner Telegraf Output a influxDB, y en influxDB server la ip de donde tienes alojado VictoriaMetrics y el puerto 8428 (por defecto) (http://<IP_VICTORIAMETRICS>:8428) , y un nombre a la base de datos.
3. En Grafana, ve a **Dashboards > New > Import** y sube el archivo `.json`.
4. Selecciona tu fuente de datos (**VictoriaMetrics** o **Prometheus**).
5. **Ajusta tus interfaces de red (Importante):**
   Ve a **Dashboard Settings > Variables** y adapta las expresiones regulares a los nombres de tarjeta de tu hardware:
   * **`WAN`:** Por defecto filtra `/^(igb0|pppoe0|ovpnc1)$/`. Cámbialo por tus interfaces WAN (ej. `/^(ix0|pppoe0)$/`).
   * **`LAN_Interfaces`:** Por defecto excluye las interfaces de sistema y WAN mediante `/^(?!lo0$|pflog0$|pfsync0$|enc0$|igb0$|pppoe0$|ovpnc1$).*/`. Actualiza las exclusiones según tu hardware.

## 📄 Licencia y Uso Comercial
Distribuido bajo un modelo de **Licencia Dual** (ver archivo `LICENSE`):


* **Uso Comunitario / No Comercial (`CC BY-NC-SA 4.0`):** Gratuito para uso personal, educativo o interno sin ánimo de lucro. Cualquier modificación o redistribución debe reconocer la autoría original (*"Basado en el trabajo de ChejovSuzdal - agr.suzdal@gmail.com"*) e indicar los cambios realizados.
* **Uso Comercial:** Si deseas utilizar esta herramienta con fines comerciales, integrarla en productos de pago o emplearla en servicios gestionados (MSP) o consultoría a terceros, contacta con el autor en **[agr.suzdal@gmail.com]** para acordar una licencia comercial.

