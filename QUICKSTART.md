# CrowdSec Deploy — Quick Runbook

Runbook de una página para deployar CrowdSec en un nuevo servidor Dokploy. Para detalles completos ver [`INSTALL.md`](./INSTALL.md).

## ⚠️ Orden de ejecución (CRÍTICO)

```
Traefik (config completa) → Restart Traefik → Deploy CrowdSec → Bouncer key → Restart CrowdSec → Verificar → Middleware a apps
```

Si invertís este orden, los logs no fluyen y perdés horas debugueando.

---

## 1. Configurar Traefik (ANTES de CrowdSec)

**Dokploy → Traefik → traefik.yml**, agregar ANTES de `experimental:`:

```yaml
accessLog:
  filePath: /etc/dokploy/traefik/dynamic/access.log
  format: json
  bufferingSize: 100
  filters:
    retryAttempts: true
    minDuration: 10ms
experimental:
  plugins:
    bouncer:
      moduleName: github.com/maxlerebourg/crowdsec-bouncer-traefik-plugin
      version: v1.3.5
```

**Dokploy → Traefik → File System**, crear `crowdsec.yml`:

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
          crowdsecLapiKey: PLACEHOLDER   # actualizar después del paso 4
          crowdsecAppsecEnabled: true
          crowdsecAppsecHost: crowdsec:7422
          crowdsecAppsecFailureBlock: true
          crowdsecAppsecUnreachableBlock: true
          forwardedHeadersTrustedIPs:
            - 10.0.0.0/8
            - 172.16.0.0/12
            - 192.168.0.0/16
```

**Dokploy → Traefik → Restart** (no reload, restart completo para que cargue el plugin).

## 2. Crear app CrowdSec en Dokploy

- **Applications → Create Application → Docker Compose**
- **Repository:** `git@github.com:JoyanLabs/crowdsec-<cliente>.git`
- **Branch:** `main`
- **Docker Compose File:** `crowdsec/docker-compose.yml`

**Environment:**
```
CROWDSEC_BOUNCER_KEY=placeholder
GRAFANA_ADMIN_USER=admin
GRAFANA_ADMIN_PASSWORD=<segura>
```

## 3. Crear files en el servidor

```bash
APP="crowdsec-<cliente>"   # ajustá al nombre real
cd /var/lib/dokploy/compose/$APP/

mkdir -p files/crowdsec files/prometheus files/grafana/datasources
```

Copiar contenidos de `files-config/` del template a cada archivo:
- `acquis.yaml` → `files/crowdsec/`
- `prometheus.yml` → `files/prometheus/`
- `grafana-datasource.yml` → `files/grafana/datasources/datasource.yml`

**No crear** `/etc/dokploy/traefik/dynamic/access.log` a mano. Traefik lo crea solo.

## 4. Deploy + bouncer key

1. **Dokploy → App → Deploy**
2. Esperar 1-2 min, verificar:
   ```bash
   docker ps | grep -E 'crowdsec|prometheus|grafana'  # 3 contenedores Up
   docker exec crowdsec cscli lapi status              # Local API is up
   ```
3. Generar bouncer key:
   ```bash
   docker exec crowdsec cscli bouncers add traefik-bouncer
   ```
4. Copiar la key devuelta.

## 5. Actualizar key + restart

1. **Dokploy → App → Environment**: reemplazar `CROWDSEC_BOUNCER_KEY=placeholder` con la key real.
2. **Dokploy → Traefik → File System → crowdsec.yml**: reemplazar `PLACEHOLDER` con la key real.
3. **Dokploy → App → Restart** y **Dokploy → Traefik → Restart**.

## 6. Verificar

```bash
# ¿El container ve el access log como archivo (no directorio)?
docker exec crowdsec ls -la /var/log/traefik/access.log
# Esperado: -rw-r--r-- (archivo)

# ¿CrowdSec está leyendo?
docker exec crowdsec cscli metrics show acquisition parsers
# Esperado: Lines read > 0, Lines parsed > 0

# ¿Bouncer registrado?
docker exec crowdsec cscli bouncers list
# Esperado: traefik-bouncer con "Valid: ✔"

# ¿Bloquea?
curl -I https://<app-cliente>/.env
# Esperado: HTTP/2 403
```

Si `ls` muestra directorio, ver troubleshooting en INSTALL.md → "is a directory".

## 7. Aplicar middleware a las apps del cliente

En cada servicio de Conasin / Hogar / etc, agregar label:

```yaml
labels:
  - "traefik.http.routers.<nombre>.middlewares=crowdsec@file"
```

O desde **Dokploy UI → App → Advanced → Middlewares**, agregar `crowdsec@file`.

---

## Si algo falla

| Síntoma | Causa | Fix rápido |
|---|---|---|
| `Lines read = 0` | accessLog no configurado o path no matchea | Ver Paso 1, reiniciar Traefik, recrear crowdsec |
| `bouncers list` vacío | Key no aplicada en middleware | Actualizar crowdsec.yml en Traefik + restart Traefik |
| `is a directory` en bind-mount | Docker cacheó el path como dir | `docker compose up -d --force-recreate crowdsec` |
| Traefik log: `unknown plugin type: bouncer` | Plugin no se descargó | Full restart Traefik, esperar 60-90s |
| Container `unhealthy` con CAPI 403 | Rate limit en CAPI por healthcheck | Ver INSTALL.md → Troubleshooting (ya está fixeado en template) |

Para diagnóstico completo, ver [`INSTALL.md` → Paso 12](./INSTALL.md#paso-12-verificación-completa-con-cscli).
