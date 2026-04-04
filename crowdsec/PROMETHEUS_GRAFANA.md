# Prometheus + Grafana para CrowdSec

Stack de monitoreo para visualizar métricas de CrowdSec.

## 📊 Componentes

- **Prometheus**: Recolector de métricas (puerto 9090)
- **Grafana**: Dashboards y visualización (puerto 3000)
- **CrowdSec**: Métricas expuestas en puerto 6060

## 🚀 Instalación

### 1. Crear archivos de configuración

Los archivos de configuración deben crearse via **Dokploy File Mounts** antes del deploy:

```bash
# En el servidor Dokploy
mkdir -p /var/lib/dokploy/compose/tu-app/files/prometheus
mkdir -p /var/lib/dokploy/compose/tu-app/files/grafana/datasources
mkdir -p /var/lib/dokploy/compose/tu-app/files/grafana/dashboards

# Copiar archivos de configuración
cp files/prometheus/prometheus.yml /var/lib/dokploy/compose/tu-app/files/prometheus/
cp files/grafana/datasources/prometheus.yml /var/lib/dokploy/compose/tu-app/files/grafana/datasources/
cp files/grafana/dashboards/dashboards.yml /var/lib/dokploy/compose/tu-app/files/grafana/dashboards/
```

### 2. Configurar variables de entorno

En **Dokploy UI → Environment**, agregar:

```
GRAFANA_ADMIN_USER=admin
GRAFANA_ADMIN_PASSWORD=tu-password-segura
```

### 3. Deploy

Click en **Deploy** en Dokploy UI.

### 4. Acceder a Grafana

- URL: `http://localhost:3000` (desde el servidor)
- O configurar dominio en Dokploy
- Usuario: `admin`
- Password: El que configuraste en variables de entorno

## 📈 Importar Dashboards Oficiales

### Opción A: Importar manualmente

1. Descargar dashboards desde:
   https://github.com/crowdsecurity/grafana-dashboards/tree/master/dashboards_v5

2. En Grafana → Dashboards → Import

3. Subir los archivos .json descargados

### Opción B: Provisionar automáticamente

Colocar los archivos .json en:
```
files/grafana/dashboards/
```

Y reiniciar Grafana.

## 🔗 URLs de acceso

| Servicio | URL | Descripción |
|----------|-----|-------------|
| Prometheus | `http://localhost:9090` | Métricas raw |
| Grafana | `http://localhost:3000` | Dashboards |
| CrowdSec Metrics | `http://localhost:6060/metrics` | Métricas en formato Prometheus |

## 📊 Métricas disponibles

- `cs_active_decisions` - IPs bloqueadas actualmente
- `cs_alerts` - Alertas generadas
- `cs_appsec_reqs_total` - Requests procesados por AppSec
- `cs_appsec_block_total` - Requests bloqueados por AppSec
- `cs_buckets` - Escenarios activos
- `cs_parser_hits_total` - Líneas de log procesadas
- `cs_lapi_route_requests_total` - Llamadas a la API

## 🔧 Troubleshooting

### Prometheus no conecta con CrowdSec

Verificar que el hostname `crowdsec` se resuelve:
```bash
docker exec prometheus nslookup crowdsec
```

### Grafana no muestra datos

1. Verificar datasource:
   - Grafana → Configuration → Data Sources
   - Debe estar configurado `Prometheus` apuntando a `http://prometheus:9090`

2. Verificar métricas:
   ```bash
   curl http://localhost:6060/metrics
   ```

## 📚 Referencias

- [CrowdSec Prometheus Metrics](https://doc.crowdsec.net/docs/observability/prometheus)
- [Grafana Dashboards Oficiales](https://github.com/crowdsecurity/grafana-dashboards)
- [Prometheus Documentation](https://prometheus.io/docs/)
