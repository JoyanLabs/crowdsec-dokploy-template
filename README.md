# CrowdSec Security Stack for Dokploy

Configuración completa de CrowdSec con Traefik, Prometheus y Grafana para Dokploy Server.

## 📋 Componentes

- **CrowdSec Security Engine**: Análisis de logs y detección de amenazas
- **AppSec (WAF)**: Protección contra SQL Injection, XSS, Path Traversal
- **Traefik Plugin**: Middleware de bloqueo integrado
- **Prometheus**: Recolector de métricas
- **Grafana**: Dashboards y visualización

## 🏗️ Arquitectura

```
Internet → Traefik (Dokploy) 
           ↓ [Plugin CrowdSec]
           ├── IP Reputation Check (cache stream)
           ├── AppSec WAF Check
           ↓
         Backend Services
           ↓
         Logs → CrowdSec Agent → Prometheus → Grafana
```

## 📁 Configuración via File Mounts

**IMPORTANTE:** Todos los archivos de configuración se manejan via **Dokploy File Mounts** (Advanced → Mounts), NO via volúmenes en el docker-compose.

Esto es necesario porque Dokploy realiza `git clone` en cada deployment, eliminando archivos del repositorio.

### Archivos necesarios:

| Archivo | File Path en Dokploy UI | Descripción |
|---------|------------------------|-------------|
| `acquis.yaml` | `/etc/crowdsec/acquis.yaml` | Configuración de lectura de logs |
| `prometheus.yml` | `/etc/prometheus/prometheus.yml` | Configuración de Prometheus |
| `datasource.yml` | `/etc/grafana/provisioning/datasources/datasource.yml` | Datasource de Prometheus en Grafana |

Los contenidos de estos archivos están en la carpeta `files-config/` de este repositorio.

## 🚀 Instalación

### 1. Crear File Mounts

En **Dokploy UI → Advanced → Mounts**, crear:

**Mount 1 - CrowdSec Acquisition:**
- Mount Type: `File Mount`
- File Path: `/etc/crowdsec/acquis.yaml`
- Content: Copiar de `files-config/acquis.yaml`

**Mount 2 - Prometheus Config:**
- Mount Type: `File Mount`
- File Path: `/etc/prometheus/prometheus.yml`
- Content: Copiar de `files-config/prometheus.yml`

**Mount 3 - Grafana Datasource:**
- Mount Type: `File Mount`
- File Path: `/etc/grafana/provisioning/datasources/datasource.yml`
- Content: Copiar de `files-config/grafana-datasource.yml`

### 2. Variables de Entorno

En **Dokploy UI → Environment**, agregar:

```
CROWDSEC_BOUNCER_KEY=(generar después del primer deploy)
GRAFANA_ADMIN_USER=admin
GRAFANA_ADMIN_PASSWORD=tu-password-segura
```

### 3. Deploy

Click en **Deploy** en Dokploy UI.

### 4. Generar Bouncer Key

```bash
docker exec crowdsec cscli bouncers add traefik-bouncer
# Copiar la key generada
```

Actualizar `CROWDSEC_BOUNCER_KEY` en las variables de entorno y hacer **Restart**.

### 5. Configurar Middleware Traefik

En **Dokploy → Traefik → File System**, crear `crowdsec.yml` con el contenido de `traefik/dynamic/crowdsec.yml`, reemplazando `${CROWDSEC_BOUNCER_KEY}` con la key real.

### 6. Habilitar Plugin

En **Dokploy → Traefik → Configuración**, agregar:

```yaml
experimental:
  plugins:
    bouncer:
      moduleName: github.com/maxlerebourg/crowdsec-bouncer-traefik-plugin
      version: v1.3.5
```

### 7. Reiniciar Traefik

**Dokploy → Traefik → Restart**

### 8. Aplicar Middleware

En tus servicios, agregar label:
```yaml
labels:
  - "traefik.http.routers.mi-app.middlewares=crowdsec@file"
```

### 9. Acceder a Grafana

Via NetBird VPN (si está configurado):
- URL: `http://joyan-dokploy:3000` (o la IP del servidor)
- User: `admin`
- Password: La que configuraste en `GRAFANA_ADMIN_PASSWORD`

Importar dashboards oficiales desde: https://github.com/crowdsecurity/grafana-dashboards

## 📊 Métricas Disponibles

- `cs_active_decisions` - IPs bloqueadas
- `cs_alerts` - Alertas generadas
- `cs_appsec_reqs_total` - Requests procesados por WAF
- `cs_appsec_block_total` - Requests bloqueados por WAF
- `cs_buckets` - Escenarios activos
- `cs_parser_hits_total` - Líneas de log procesadas

## 🔧 Health Checks

```bash
# Estado general
docker exec crowdsec cscli metrics

# Métricas de AppSec
docker exec crowdsec cscli metrics show appsec

# Bouncers registrados
docker exec crowdsec cscli bouncers list

# IPs bloqueadas
docker exec crowdsec cscli decisions list
```

## 📚 Referencias

- [Plugin CrowdSec Traefik](https://plugins.traefik.io/plugins/6335346ca4caa9ddeffda116/crowdsec-bouncer-traefik-plugin)
- [CrowdSec Documentation](https://doc.crowdsec.net/)
- [Grafana Dashboards](https://github.com/crowdsecurity/grafana-dashboards)
- [Dokploy File Mounts](https://docs.dokploy.com/docs/core/docker-compose#method-1-bind-mounts-files-folder)
