# N8N Deployment

Un proyecto de despliegue de N8N usando Docker Compose con PostgreSQL como base de datos.

## 📋 Descripción

Este proyecto configura una instancia de N8N (herramienta de automatización de workflows) con:
- **N8N**: Plataforma de automatización de workflows
- **PostgreSQL 16**: Base de datos para persistencia
- **Docker Compose**: Orquestación de contenedores
- **Configuración para proxy reverso**: Listo para usar con Nginx

## 🚀 Características

- ✅ Base de datos PostgreSQL dedicada
- ✅ Volúmenes persistentes para datos
- ✅ Health checks configurados
- ✅ Configuración de timezone
- ✅ Soporte para webhooks
- ✅ Configuración de seguridad mejorada
- ✅ Listo para producción con proxy reverso

## 📦 Requisitos Previos

- Docker y Docker Compose instalados
- Puertos disponibles: 5678 (localhost)
- Variables de entorno configuradas

## ⚙️ Configuración

### Variables de Entorno

Crea un archivo `.env` en el directorio raíz con las siguientes variables:

```env
# Configuración de PostgreSQL
POSTGRES_USER=n8n_user
POSTGRES_PASSWORD=tu_password_seguro
POSTGRES_DB=n8n_db
POSTGRES_SCHEMA=public

# Configuración de N8N
N8N_IMAGE_TAG=latest
N8N_HOST=tu-dominio.com
N8N_PROTOCOL=https
WEBHOOK_URL=https://tu-dominio.com

# Zona horaria
TZ=America/Mexico_City
GENERIC_TIMEZONE=America/Mexico_City

# Opcional: Clave de cifrado (recomendado para producción)
# N8N_ENCRYPTION_KEY=tu_clave_de_cifrado_muy_larga_y_segura
```

### Ejemplo de archivo .env

```env
# PostgreSQL Configuration
POSTGRES_USER=n8n_admin
POSTGRES_PASSWORD=MySecurePassword123!
POSTGRES_DB=n8n_database
POSTGRES_SCHEMA=public

# N8N Configuration
N8N_IMAGE_TAG=latest
N8N_HOST=n8n.midominio.com
N8N_PROTOCOL=https
WEBHOOK_URL=https://n8n.midominio.com

# Timezone
TZ=America/Mexico_City
GENERIC_TIMEZONE=America/Mexico_City

# Security (Uncomment and set for production)
# N8N_ENCRYPTION_KEY=this-is-a-very-long-and-secure-encryption-key-for-production
```

## 🛠️ Instalación y Uso

### 1. Clonar o descargar el proyecto

```bash
git clone <tu-repositorio>
cd deploy
```

### 2. Configurar variables de entorno

```bash
cp .env.example .env
# Edita el archivo .env con tus valores
nano .env
```

### 3. Iniciar los servicios

```bash
# Iniciar en modo detached (segundo plano)
docker-compose up -d

# Ver logs en tiempo real
docker-compose logs -f

# Ver logs de un servicio específico
docker-compose logs -f n8n
```

### 4. Acceder a N8N

Una vez que los contenedores estén ejecutándose:

- **URL local**: http://localhost:5678
- **URL de producción**: Según tu configuración de `N8N_HOST`

## 📊 Comandos Útiles

### Gestión de servicios

```bash
# Iniciar servicios
docker-compose up -d

# Detener servicios
docker-compose down

# Reiniciar servicios
docker-compose restart

# Ver estado de los servicios
docker-compose ps

# Ver logs
docker-compose logs -f
```

### Gestión de datos

```bash
# Backup de la base de datos
docker-compose exec n8n-postgres pg_dump -U $POSTGRES_USER $POSTGRES_DB > backup.sql

# Restaurar backup
docker-compose exec -T n8n-postgres psql -U $POSTGRES_USER $POSTGRES_DB < backup.sql

# Ver volúmenes
docker volume ls | grep deploy
```

### Mantenimiento

```bash
# Actualizar imágenes
docker-compose pull
docker-compose up -d

# Limpiar recursos no utilizados
docker system prune -f

# Ver uso de recursos
docker stats
```

## 🔧 Configuración Avanzada

### Proxy Reverso con Nginx

Si usas Nginx como proxy reverso, aquí tienes una configuración de ejemplo:

```nginx
server {
    listen 80;
    server_name tu-dominio.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name tu-dominio.com;

    ssl_certificate /path/to/certificate.crt;
    ssl_certificate_key /path/to/private.key;

    location / {
        proxy_pass http://127.0.0.1:5678;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }
}
```

### Variables de Entorno Adicionales

Para configuraciones más avanzadas, puedes agregar estas variables a tu archivo `.env`:

```env
# Configuración de Workers
N8N_RUNNERS_ENABLED=true

# Configuración de archivos
N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=true

# Configuración de logs
N8N_LOG_LEVEL=info
N8N_LOG_OUTPUT=console

# Configuración de métricas
N8N_METRICS=true
N8N_METRICS_PREFIX=n8n_
```

## 🐛 Solución de Problemas

### Problemas Comunes

1. **Error de conexión a la base de datos**
   ```bash
   # Verificar que PostgreSQL esté ejecutándose
   docker-compose ps
   
   # Ver logs de PostgreSQL
   docker-compose logs n8n-postgres
   ```

2. **N8N no inicia correctamente**
   ```bash
   # Ver logs detallados
   docker-compose logs n8n
   
   # Reiniciar el servicio
   docker-compose restart n8n
   ```

3. **Problemas de permisos**
   ```bash
   # Verificar permisos de volúmenes
   docker-compose exec n8n ls -la /home/node/.n8n
   ```

### Health Checks

El proyecto incluye health checks para PostgreSQL:

```bash
# Verificar el estado de salud
docker-compose ps
```

## 📁 Estructura del Proyecto

```
deploy/
├── docker-compose.yml    # Configuración principal de Docker Compose
├── .env                 # Variables de entorno (crear desde .env.example)
├── .env.example         # Plantilla de variables de entorno
└── README.md           # Este archivo
```

## 🔒 Seguridad

### Recomendaciones de Seguridad

1. **Variables de entorno**: Nunca subas el archivo `.env` al repositorio
2. **Passwords**: Usa contraseñas seguras y únicas
3. **Encryption Key**: Configura `N8N_ENCRYPTION_KEY` en producción
4. **Proxy reverso**: Usa HTTPS en producción
5. **Firewall**: Configura reglas de firewall apropiadas

### Archivo .gitignore

Asegúrate de incluir en tu `.gitignore`:

```gitignore
.env
.env.local
*.log
```

## 🤝 Contribución

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/nueva-caracteristica`)
3. Commit tus cambios (`git commit -m 'Add: nueva característica'`)
4. Push a la rama (`git push origin feature/nueva-caracteristica`)
5. Abre un Pull Request

## 📝 Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo `LICENSE` para más detalles.

## 📞 Soporte

Si encuentras algún problema o tienes preguntas:

1. Revisa la sección de [Solución de Problemas](#-solución-de-problemas)
2. Consulta la [documentación oficial de N8N](https://docs.n8n.io/)
3. Abre un issue en el repositorio

---

**Nota**: Este es un proyecto de despliegue para N8N. Para más información sobre N8N, visita [n8n.io](https://n8n.io/).
