# Guía de Instalación - CrowdSec en Dokploy

Esta guía te permite instalar CrowdSec con Traefik, Prometheus y Grafana en cualquier servidor Dokploy.

## ⚠️ Importante

**Cada servidor necesita su propia instancia de CrowdSec**. El plugin de Traefik se comunica con el LAPI (Local API) de CrowdSec en el mismo servidor. No se puede compartir una instancia de CrowdSec entre múltiples servidores.

## 📋 Prerrequisitos

- Servidor con Dokploy instalado
- Acceso SSH al servidor
- Traefik configurado como reverse proxy en Dokploy
- GitHub repo clonado (este repo)

## 🚀 Pasos de Instalación

### Paso 1: Crear aplicación Docker Compose en Dokploy

1. En Dokploy UI, ir a **Applications → Create Application**
2. Seleccionar **Docker Compose**
3. Configurar:
   - **Name:** `crowdsec-security` (o el nombre que prefieras)
   - **Repository:** `git@github.com:JoyanLabs/sec.git`
   - **Branch:** `main`
   - **Docker Compose File:** `crowdsec/docker-compose.yml`

### Paso 2: Crear archivos de configuración

En el servidor, ejecutar:

```bash
# Ir al directorio de la aplicación
cd /var/lib/dokploy/compose/TU-APP-NAME/

# Crear estructura de directorios
mkdir -p files/crowdsec
mkdir -p files/prometheus
mkdir -p files/grafana/datasources

# Crear acquis.yaml
cat > files/crowdsec/acquis.yaml << 'EOF'
# CrowdSec Acquisition Configuration
# https://docs.crowdsec.net/docs/next/data_sources/intro

# Lectura de logs de Traefik desde Dokploy
filenames:
  - /var/log/traefik/access.log
labels:
  type: traefik

---
# AppSec Acquisition (WAF)
source: appsec
listen_addr: 0.0.0.0:7422
appsec_configs:
  - crowdsecurity/appsec-default
labels:
  type: appsec
EOF

# Crear prometheus.yml
cat > files/prometheus/prometheus.yml << 'EOF'
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'crowdsec'
    static_configs:
      - targets: ['crowdsec:6060']
        labels:
          machine: 'dokploy-server'
    metrics_path: /metrics
EOF

# Crear datasource.yml para Grafana
cat > files/grafana/datasources/datasource.yml << 'EOF'
apiVersion: 1

datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
    editable: false
EOF

# Verificar archivos
ls -la files/crowdsec/acquis.yaml
ls -la files/prometheus/prometheus.yml
ls -la files/grafana/datasources/datasource.yml
```

### Paso 3: Configurar Variables de Entorno

En **Dokploy UI → Tu App → Environment**, agregar:

```bash
# Generar después del primer deploy
CROWDSEC_BOUNCER_KEY=placeholder

# Grafana
GRAFANA_ADMIN_USER=admin
GRAFANA_ADMIN_PASSWORD=TU_PASSWORD_SEGURA_AQUI
```

### Paso 4: Configurar Traefik (en este servidor)

#### 4.1 Habilitar plugin en traefik.yml

En **Dokploy UI → Traefik**, editar `traefik.yml` y agregar al final:

```yaml
experimental:
  plugins:
    bouncer:
      moduleName: github.com/maxlerebourg/crowdsec-bouncer-traefik-plugin
      version: v1.3.5
```

#### 4.2 Crear middleware crowdsec.yml

En **Dokploy UI → Traefik → File System**, crear archivo `crowdsec.yml`:

```yaml
http:
  middlewares:
    crowdsec:
      plugin:
        bouncer:
          enabled: true
          crowdsecMode: stream
          crowdsecLapiHost: crowdsec:8080
          crowdsecLapiScheme: http
          crowdsecLapiKey: PLACEHOLDER_KEY
          crowdsecAppsecEnabled: true
          crowdsecAppsecHost: crowdsec:7422
          crowdsecAppsecFailureBlock: true
          crowdsecAppsecUnreachableBlock: true
          forwardedHeadersTrustedIPs:
            - 10.0.0.0/8
            - 172.16.0.0/12
            - 192.168.0.0/16
```

#### 4.3 Reiniciar Traefik

En **Dokploy UI → Traefik → Restart**

### Paso 5: Primer Deploy

1. En Dokploy UI, hacer click en **Deploy**
2. Esperar a que los contenedores inicien
3. Verificar logs de CrowdSec que no haya errores

### Paso 6: Generar Bouncer Key

```bash
# Generar key para este servidor
docker exec crowdsec cscli bouncers add traefik-bouncer

# Copiar la key generada (ejemplo: vteTfCC3QAOw2zeP8lD8I5w2YAWYfWIA4WR0irD9NAs)
```

### Paso 7: Actualizar configuración con la Key

#### 7.1 Actualizar variable de entorno

En **Dokploy UI → Environment**:
- Actualizar `CROWDSEC_BOUNCER_KEY` con la key generada

#### 7.2 Actualizar middleware de Traefik

En **Dokploy UI → Traefik → File System → crowdsec.yml**:
- Reemplazar `PLACEHOLDER_KEY` con la key real

### Paso 8: Reiniciar servicios

1. **Restart** en la app de CrowdSec (para aplicar la key)
2. **Restart** en Traefik (para aplicar el middleware)

### Paso 9: Verificar funcionamiento

```bash
# Verificar que CrowdSec está corriendo
docker ps | grep crowdsec

# Verificar que AppSec escucha en puerto 7422
docker exec crowdsec netstat -tlnp | grep 7422

# Ver métricas
docker exec crowdsec cscli metrics show appsec

# Probar bloqueo (debe dar 403)
curl -I https://tu-dominio.com/.env

# Ver logs
docker logs crowdsec --tail 50
```

### Paso 10: Aplicar middleware a servicios

En cada servicio que quieras proteger, agregar label:

```yaml
labels:
  - "traefik.http.routers.tu-app.middlewares=crowdsec@file"
```

O desde **Dokploy UI → Tu App → Domains → Middlewares**, agregar `crowdsec@file`

### Paso 11: Configurar Grafana (Opcional)

1. Acceder a Grafana via NetBird VPN:
   ```
   http://IP_DEL_SERVIDOR:9091
   ```

2. Login con:
   - Usuario: `admin`
   - Password: El configurado en `GRAFANA_ADMIN_PASSWORD`

3. Importar dashboards:
   - Ir a **Dashboards → Import**
   - Usar ID: `18283` (CrowdSec Overview)
   - Seleccionar datasource: **Prometheus**

## 🔧 Troubleshooting

### Error: "appsecQuery:unreachable"

**Causa:** AppSec no está escuchando en puerto 7422

**Solución:**
```bash
# Verificar acquis.yaml tiene configuración AppSec
docker exec crowdsec cat /etc/crowdsec/acquis.yaml | grep -A 5 "source: appsec"

# Si no está, recrear el archivo y restart
```

### Error: "cannot find crowdsec"

**Causa:** Traefik no puede resolver el nombre `crowdsec`

**Solución:**
```bash
# Reconectar Traefik a la red
docker network disconnect dokploy-network dokploy-traefik
docker network connect dokploy-network dokploy-traefik

# O reiniciar Traefik desde Dokploy UI
```

### Error: "is a directory"

**Causa:** Docker creó un directorio en lugar de archivo

**Solución:**
```bash
# Borrar y recrear el archivo
rm -rf /var/lib/dokploy/compose/TU-APP/files/crowdsec/acquis.yaml
cat > /var/lib/dokploy/compose/TU-APP/files/crowdsec/acquis.yaml << 'EOF'
# ... contenido ...
EOF
```

### Grafana no accesible via NetBird

**Causa:** Puerto bindeado solo a localhost

**Verificación:**
```bash
netstat -tlnp | grep 9091
# Debe mostrar 0.0.0.0:9091, NO 127.0.0.1:9091
```

**Solución:** Verificar que en docker-compose.yml está:
```yaml
ports:
  - 0.0.0.0:9091:9091  # NO 127.0.0.1:9091
```

## 📁 Estructura final en servidor

```
/var/lib/dokploy/compose/TU-APP/
├── code/                    # Repo clonado
│   └── crowdsec/
│       └── docker-compose.yml
└── files/
    ├── crowdsec/
    │   └── acquis.yaml
    ├── prometheus/
    │   └── prometheus.yml
    └── grafana/
        └── datasources/
            └── datasource.yml
```

## 🔒 Seguridad

- CrowdSec LAPI (puerto 8080): Solo localhost
- Prometheus (puerto 9090): Solo localhost
- Grafana (puerto 9091): Accesible via NetBird VPN
- AppSec (puerto 7422): Solo red interna Docker

## 📚 Referencias

- [CrowdSec Documentation](https://doc.crowdsec.net/)
- [Plugin Traefik](https://plugins.traefik.io/plugins/6335346ca4caa9ddeffda116/crowdsec-bouncer-traefik-plugin)
- [Grafana Dashboards](https://github.com/crowdsecurity/grafana-dashboards)
- [Dokploy Documentation](https://docs.dokploy.com/)

## ✅ Checklist

- [ ] Aplicación Docker Compose creada en Dokploy
- [ ] Archivos de configuración creados en `files/`
- [ ] Variables de entorno configuradas
- [ ] Plugin habilitado en Traefik
- [ ] Middleware crowdsec.yml creado
- [ ] Primer deploy exitoso
- [ ] Bouncer key generada
- [ ] Key actualizada en variables y middleware
- [ ] Servicios reiniciados
- [ ] Prueba de bloqueo exitosa (403 en .env)
- [ ] Middleware aplicado a servicios
- [ ] Grafana accesible via NetBird

---

**Nota:** Esta instalación es independiente por servidor. Cada servidor tiene su propia instancia de CrowdSec con sus propias métricas y configuraciones.
