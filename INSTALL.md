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

### ⚠️ Orden de ejecución (CRÍTICO)

**Seguir los pasos en este orden exacto.** Si configurás CrowdSec antes que Traefik, los logs no van a fluir y vas a perder horas debugueando:

```
1. Configurar Traefik primero (accessLog + plugin + middleware)
   ↓
2. Reiniciar Traefik
   ↓
3. Recién ahí deployar CrowdSec
   ↓
4. Generar bouncer key
   ↓
5. Actualizar key en env vars + middleware
   ↓
6. Reiniciar CrowdSec
   ↓
7. Verificar que todo funciona
   ↓
8. Aplicar middleware crowdsec@file a las apps que querés proteger
```

**Por qué este orden:**
- Traefik tiene que estar logueando ANTES de que CrowdSec intente leer los logs (si no, `metrics acquisition` muestra 0)
- El plugin del bouncer tiene que estar cargado ANTES de que el middleware funcione
- El middleware se referencia en el bouncer, pero se aplica DESPUÉS (a las apps de Conasin/Hogar/etc, no a CrowdSec)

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

### Paso 3.5: Habilitar access logs en Traefik (REQUERIDO)

**⚠️ Este paso es OBLIGATORIO y no estaba documentado en versiones anteriores del template.** Sin esto, CrowdSec no puede analizar las requests HTTP y todos los escenarios (brute force, path traversal, scanners, etc.) quedan inactivos. Solo funcionaría la reputación de IP del bouncer.

En **Dokploy UI → Traefik → traefik.yml**, agregar ANTES del bloque `experimental:`:

```yaml
accessLog:
  filePath: /etc/dokploy/traefik/dynamic/access.log
  format: json
  bufferingSize: 100
  filters:
    retryAttempts: true
    minDuration: 10ms
```

**Explicación de cada campo:**

| Campo | Por qué |
|---|---|
| `filePath` | Tiene que matchear el bind-mount del `docker-compose.yml`. **No crear el archivo a mano** — Traefik lo crea solo al primer log. |
| `format: json` | **Crítico.** CrowdSec NO parsea el formato default (CLF). Sin JSON, los logs son líneas de texto inútiles. |
| `bufferingSize: 100` | Performance. Traefik acumula 100 líneas en memoria antes de flushear al disco. |
| `filters.retryAttempts: true` | Loguea requests que requirieron retry (útil para detectar issues de backend). |
| `filters.minDuration: 10ms` | No loguea requests que terminaron en <10ms. Reduce ruido de healthchecks. |

> **Por qué se documenta acá:** Traefik no loguea access logs por default. Quien configura CrowdSec contra Traefik descubre esto recién cuando ve que `cscli metrics show acquisition parsers` muestra 0 líneas leídas.

### Paso 4: Configurar Traefik (en este servidor)

#### 4.1 Habilitar plugin en traefik.yml

En **Dokploy UI → Traefik**, editar `traefik.yml` y agregar al final (después del bloque `accessLog:` del Paso 3.5):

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

### Paso 12: Verificación completa con cscli

Después del deploy, correr este set de comandos para confirmar que todo está OK capa por capa. Si algo falla, sabés en qué capa está el problema.

#### 12.1 Smoke tests (¿el servicio vive?)

```bash
# Versión y LAPI
docker exec crowdsec cscli version
docker exec crowdsec cscli lapi status
# Esperado: "Local API is up"

# Containers corriendo
docker ps | grep -E 'crowdsec|prometheus|grafana'
# Esperado: 3 contenedores "Up", crowdsec "Up (healthy)"
```

#### 12.2 Capas de protección instaladas

```bash
# Colecciones (deberían estar las 3 declaradas + sus dependencias)
docker exec crowdsec cscli collections list
# Esperado: traefik, appsec-virtual-patching, appsec-generic-rules, + base-http-scenarios, http-cve, etc.

# Escenarios (reglas de detección)
docker exec crowdsec cscli scenarios list
# Esperado: ~50+ escenarios habilitados

# Parsers
docker exec crowdsec cscli parsers list
# Esperado: traefik-logs, http-logs, sshd-logs, etc.
```

#### 12.3 ¿Está leyendo los logs? (TEST CRÍTICO)

```bash
# Hacer un par de requests primero
curl -I https://<app-tuya>/

# Verificar acquisition
docker exec crowdsec cscli metrics show acquisition parsers
# Esperado: "Lines read" > 0, "Lines parsed" > 0
# Si todo es 0 → accessLog no está bien configurado (ver Paso 3.5)
```

#### 12.4 AppSec (WAF) funcionando

```bash
# Verificar que AppSec escucha
docker exec crowdsec netstat -tlnp | grep 7422
# Esperado: ":7422 LISTEN"

# Métricas de AppSec
docker exec crowdsec cscli metrics show appsec
# Esperado: "Appsec rules loaded: <N>", "Appsec requests processed" creciendo
```

**Test funcional del WAF** (todos deben dar 403):
```bash
curl -I "https://<app>/?id=1' OR '1'='1"    # SQLi
curl -I "https://<app>/../../../../etc/passwd"  # Path traversal
curl -I "https://<app>/?q=<script>alert(1)</script>"  # XSS
```

#### 12.5 Bouncer Traefik registrado

```bash
docker exec crowdsec cscli bouncers list
# Esperado: traefik-bouncer con "Valid: ✔" y "Last API pull" reciente
# Si está vacío → la key no se aplicó en el middleware de Traefik
```

#### 12.6 IP Reputation (blocklist community)

```bash
# Blocklist community de CrowdSec
docker exec crowdsec cscli decisions list --origin CAPI

# Decisiones totales activas (combinadas)
docker exec crowdsec cscli decisions list
```

#### 12.7 Test end-to-end (forzar una alerta local)

```bash
# Disparar escenario de probing con muchos requests a paths sensibles
for i in {1..30}; do
  curl -s -o /dev/null "https://<app>/wp-admin.php?test=$i"
  curl -s -o /dev/null "https://<app>/.env?test=$i"
  curl -s -o /dev/null "https://<app>/config.php?test=$i"
done

# Esperar 1-2 minutos y revisar
docker exec crowdsec cscli alerts list
# Esperado: alertas de http-probing, http-bad-user-agent, etc.

# Ver decisiones activas (tu IP de test debería aparecer)
docker exec crowdsec cscli decisions list

# Limpiar la decisión de test
docker exec crowdsec cscli decisions delete --ip <tu-ip>
```

#### 12.8 Tabla de diagnóstico rápido

| Síntoma | Causa probable | Dónde mirar |
|---|---|---|
| `lapi status` falla | Container crowdsec no arrancó | `docker logs crowdsec` |
| `bouncers list` vacío | Key mal en el middleware, o Traefik no se reinició | `crowdsec.yml` en Traefik |
| `metrics acquisition` todo en 0 | accessLog no configurado, o path no matchea | Paso 3.5 |
| `metrics appsec` todo en 0 | AppSec no escucha en 7422 | `acquis.yaml` en `files/crowdsec/` |
| `collections list` vacío | No hay red saliente (¿firewall bloqueando GitHub?) | `cscli hub status` |
| `decisions list --origin CAPI` siempre vacío | Rate limit o CAPI no accesible | `docker logs crowdsec \| grep capi` |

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

### Error: "is a directory" en el bind-mount

**Causa:** Docker "memoriza" el tipo de archivo al crear el container. Si el path del host era directorio cuando arrancó, sigue mostrando directorio aunque lo borres y crees un archivo.

**Aplica a:**
- `/etc/dokploy/traefik/dynamic/access.log` (si alguien lo creó como carpeta antes de que Traefik arranque)
- `/var/lib/dokploy/compose/TU-APP/files/crowdsec/acquis.yaml` (si el path padre no existía)

**Solución:**
```bash
# 1. Borrar el directorio mal creado en el host
rm -rf /path/al/directorio/problemático

# 2. NO crear el archivo a mano si es un log (dejar que Traefik lo cree)
#    Para archivos de config (acquis.yaml, etc.), crearlos con touch/heredoc

# 3. CRÍTICO: --force-recreate el container para que Docker re-monte el bind
cd /var/lib/dokploy/compose/TU-APP/code/
docker compose -p <APP-NAME> -f crowdsec/docker-compose.yml up -d --force-recreate crowdsec

# 4. Verificar que el container ahora ve un archivo (no directorio)
docker exec crowdsec ls -la /var/log/traefik/access.log
# Esperado: -rw-r--r-- (archivo), NO drwxr-xr-x (directorio)
```

**Por qué pasa:** El paso de Traefik (`accessLog`) crea el archivo automáticamente. Pero si vos lo creaste antes como directorio, Traefik intenta escribir adentro y rompe. Y aunque borres el directorio después, el container crowdsec ya tiene el bind-mount cacheado como directorio. Solo `--force-recreate` lo refresca.

### Error: contenedor crowdsec "unhealthy" con FailingStreak creciente

**Síntoma:**
```
docker inspect crowdsec --format='{{json .State.Health}}' | jq
# Output: "Status": "unhealthy", "FailingStreak": 157
# Log: "cscli capi status: failed to authenticate to Central API (CAPI): API error: Forbidden"
```

**Causa:** El healthcheck default usaba `cscli capi status`, que llama al Central API de CrowdSec cada 30 segundos. CrowdSec desplegó rate limiting en CAPI en diciembre 2025, y el polling constante del healthcheck banea la IP del server por 1h. Esto causa el 403 Forbidden.

**Solución:** Cambiar el healthcheck a algo local que no requiera red externa. La línea exacta en el `crowdsec/docker-compose.yml`:

```yaml
# Healthcheck valida el LAPI local (sin red externa).
# Usar `cscli capi status` triggerea rate limit en CAPI y 403 bans (ver netbirdio/netbird#5944).
healthcheck:
  test: ["CMD-SHELL", "cscli lapi status || exit 1"]
  interval: 30s
  timeout: 10s
  retries: 3
  start_period: 40s
```

Una vez aplicado el fix, esperar ~1 hora para que CAPI levante el ban actual de la IP.

**Refs:**
- [netbirdio/netbird#5944](https://github.com/netbirdio/netbird/issues/5944) — mismo error
- [CrowdSec blog: rate limiting en CAPI](https://www.crowdsec.net/blog/introducing-rate-limiting-crowdsec-central-api)

### Error: "plugin: unknown plugin type: bouncer" en logs de Traefik

**Causa:** El plugin de CrowdSec no se descargó/compiló al boot de Traefik. Traefik solo descarga plugins en el primer arranque con la config nueva.

**Solución:**
```bash
# 1. Full restart del container Traefik (no solo reload)
docker restart dokploy-traefik
# (o el nombre que tenga tu container de traefik)

# 2. Esperar 60-90s (descarga + compilación del plugin desde GitHub)

# 3. Verificar que cargó
docker logs dokploy-traefik 2>&1 | grep -iE "bouncer|plugin" | tail -10
# Esperado: línea de "plugin loaded" o similar
# Si sigue "unknown plugin type" → el container no tiene salida a github.com

# 4. Verificar conectividad desde el container de Traefik
docker exec dokploy-traefik wget -qO- --timeout=5 https://github.com 2>&1 | head -3
# Si falla → firewall o proxy bloqueando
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
- [ ] Archivos de configuración creados en `files/` (acquis, prometheus, datasource)
- [ ] Variables de entorno configuradas (Bouncer key + Grafana)
- [ ] **accessLog habilitado en Traefik** (Paso 3.5) ← común olvidar
- [ ] Plugin bouncer habilitado en Traefik (Paso 4.1)
- [ ] Middleware crowdsec.yml creado en Traefik File System
- [ ] Traefik reiniciado
- [ ] Primer deploy exitoso (3 contenedores Up, crowdsec healthy)
- [ ] Bouncer key generada
- [ ] Key actualizada en env vars + middleware
- [ ] App + Traefik reiniciados
- [ ] `cscli metrics show acquisition parsers` muestra Lines read > 0
- [ ] `cscli bouncers list` muestra traefik-bouncer
- [ ] `curl -I https://<app>/.env` → 403 ✓
- [ ] Middleware crowdsec@file aplicado a los servicios a proteger
- [ ] Grafana accesible via NetBird

---

**Nota:** Esta instalación es independiente por servidor. Cada servidor tiene su propia instancia de CrowdSec con sus propias métricas y configuraciones.
