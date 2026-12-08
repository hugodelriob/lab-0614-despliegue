# Despliegue Seguro en Capas con Docker Compose, Proxy Inverso HTTPS y Servidor de Aplicaciones

## Diagrama del flujo de red
```
[ Cliente (Navegador / curl) ]
           │
           ├──► HTTP  (Puerto 80)  ──► [ Nginx Proxy ] ──► 301 Moved Permanently (a HTTPS)
           │
           └──► HTTPS (Puerto 443)
                   │
                   ▼
┌──────────────────────────────────────────────────────────────────────┐
│ HOST ANFITRIÓN (Únicos puertos publicados: 80 y 443)                 │
│                                                                      │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │ Red: frontend_net (driver: bridge)                             │  │
│  │                                                                │  │
│  │  ┌──────────────────────────────────────────────────────────┐  │  │
│  │  │ Contenedor: daw0614_proxy (nginx:1.27-alpine)            │  │  │
│  │  │  • Terminación TLSv1.2 / TLSv1.3 (Certificado X.509 SAN) │  │  │
│  │  │  • HTTP/2 + Cabeceras (HSTS, nosniff, X-Frame-Options)   │  │  │
│  │  │  • Logs JSON ─► Volumen ./logs/nginx/app_access.json.log │  │  │
│  │  └────────────────────────────┬─────────────────────────────┘  │  │
│  └───────────────────────────────┼────────────────────────────────┘  │
│                                  │                                   │
│                                  │ HTTP interno (http://app:3000)    │
│                                  │ + Cabeceras X-Forwarded-*         │
│                                  ▼                                   │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │ Red: backend_net (driver: bridge | internal: true)             │  │
│  │ [Totalmente aislada del exterior y sin puertos en el host]     │  │
│  │                                                                │  │
│  │  ┌──────────────────────────────────────────────────────────┐  │  │
│  │  │ Contenedor: daw0614_app (node:20-alpine / Express)       │  │  │
│  │  │  • Puerto interno: 3000 (Connection refused desde host)  │  │  │
│  │  │  • Ejecución segura con usuario: node (sin root)         │  │  │
│  │  │  • HEALTHCHECK activo (/api/health) + API (/api/info)    │  │  │
│  │  └──────────────────────────────────────────────────────────┘  │  │
│  └────────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────┘
```

## Despliegue del entorno
### Clonación del repositorio
```bash
git clone https://github.com/hugodelriob/lab-0614-despliegue.git
```

### Generación de certificados
```bash
MSYS_NO_PATHCONV=1 openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout nginx/certs/app.daw.local.key \
  -out nginx/certs/app.daw.local.crt \
  -subj "/CN=app.daw.local/O=DAW/OU=DAW0614" \
  -addext "subjectAltName=DNS:app.daw.local,DNS:localhost,IP:127.0.0.1"
```

### Construcción y puesta en marcha de contenedores
```bash
docker compose up -d --build
```
Para comprobar que ambos contenedores están activos y disponibles:
```bash
docker compose ps
```

## Pruebas de verificación
### 1. Estado y salud de contenedores

| Comando a ejecutar | Resultado esperado |
| :--- | :--- |
| `docker compose up -d --build`<br>`docker compose ps` | El contenedor `daw0614_app` muestra el estado `Up (healthy)` y `daw0614_proxy` aparece como `Up` mapeando únicamente los puertos `0.0.0.0:80` y `0.0.0.0:443`. |

**Resultado obtenido**

<img width="1146" height="356" alt="image" src="https://github.com/user-attachments/assets/df89cfe9-40fa-49e2-98d6-de9cdeac0098" />

### 2. Redirección forzada HTTP -> HTTPS

| Comando a ejecutar | Resultado esperado |
| :--- | :--- |
| `curl -I --resolve app.daw.local:80:127.0.0.1 http://app.daw.local/api/health` | Código de respuesta `HTTP/1.1 301 Moved Permanently` con la cabecera `Location: https://app.daw.local/api/health`. |

**Resultado obtenido**

<img width="663" height="173" alt="image" src="https://github.com/user-attachments/assets/74c593e8-2561-4e64-9c69-84d178fddc23" />

### 3. Handshake TLS, certificado y seguridad

| Comando a ejecutar | Resultado esperado |
| :--- | :--- |
| `curl -kIv --resolve app.daw.local:443:127.0.0.1 https://app.daw.local/api/health` | Negociación exitosa de `TLSv1.3` o `TLSv1.2`, sujeto `CN=app.daw.local`, respuesta `HTTP/2 200`, presencia de cabeceras `Strict-Transport-Security`, `X-Content-Type-Options: nosniff` y `X-Frame-Options: DENY`, y cabecera `server: nginx` sin versión. |

**Resultado obtenido**

Parte 1
<img width="972" height="565" alt="image" src="https://github.com/user-attachments/assets/5395b8d1-7e57-4db8-bd15-ac1d7fe61d14" />

Parte 2\
<img width="513" height="687" alt="image" src="https://github.com/user-attachments/assets/9e64ebef-dedf-414f-8afc-a401abd3cd76" />

### 4. Cooperación Proxy -> App

| Comando a ejecutar | Resultado esperado |
| :--- | :--- |
| `curl -ks --resolve app.daw.local:443:127.0.0.1 https://app.daw.local/api/info` | Objeto JSON con `"protocolo_recibido": "https"` y `"x-forwarded-proto": "https"`, confirmando la correcta interpretación del proxy. |

**Resultado obtenido**

<img width="1151" height="53" alt="image" src="https://github.com/user-attachments/assets/676a8650-5a23-48fb-948b-3d5fff791956" />

### 5. Aislamiento de red y usuario sin privilegios

| Comando a ejecutar | Resultado esperado |
| :--- | :--- |
| `curl -I http://127.0.0.1:3000/api/health`<br>`docker exec daw0614_app whoami` | La petición a la IP anfitriona devuelve `Connection refused` (puerto no publicado). El comando `whoami` dentro del contenedor responde `node`. |

**Resultado obtenido**

<img width="620" height="69" alt="image" src="https://github.com/user-attachments/assets/52d8f2eb-75de-454e-bd6e-0a28318bf8ee" />

### 6. Registros estructurados en JSON

| Comando a ejecutar | Resultado esperado |
| :--- | :--- |
| `tail -n 5 logs/nginx/app_access.json.log` | Líneas de log en formato JSON estricto con campos `request_time`, `upstream_addr`, `status`, etc., perfectamente parseables. |

**Resultado obtenido**

<img width="1150" height="93" alt="image" src="https://github.com/user-attachments/assets/3795b7e1-6287-4ceb-8b14-5b733c93c6a7" />
