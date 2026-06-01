# Guía de Despliegue

## Requisitos previos

Antes de instalar el sistema asegúrate de tener:

- [Requisito 1, ej: Node.js 18 o superior]
- [Requisito 2, ej: PostgreSQL 14 o superior]
- [Requisito 3, ej: Git instalado]
- Acceso al repositorio de código
- Variables de entorno configuradas (ver sección de configuración)

## Instalación en entorno local

### Paso 1 — Clonar el repositorio

```bash
git clone [URL del repositorio]
cd [nombre-del-proyecto]
```

### Paso 2 — Instalar dependencias

```bash
[comando de instalación, ej: npm install]
```

### Paso 3 — Configurar variables de entorno

Crea un archivo `.env` en la raíz del proyecto con las siguientes variables:

```env
DB_HOST=localhost
DB_PORT=5432
DB_NAME=[nombre_base_de_datos]
DB_USER=[usuario]
DB_PASSWORD=[contraseña]
[otras variables necesarias]
```

### Paso 4 — Ejecutar migraciones de base de datos

```bash
[comando de migración, ej: npm run migrate]
```

### Paso 5 — Iniciar el servidor

```bash
[comando de inicio, ej: npm run dev]
```

El sistema estará disponible en `http://localhost:[puerto]`

## Despliegue en producción

### Paso 1 — Configurar el servidor

[Descripción de la configuración del servidor de producción]

### Paso 2 — Variables de entorno de producción

```env
NODE_ENV=production
DB_HOST=[host de producción]
[resto de variables de producción]
```

### Paso 3 — Construir la aplicación

```bash
[comando de build, ej: npm run build]
```

### Paso 4 — Iniciar en producción

```bash
[comando de inicio en producción, ej: pm2 start app.js]
```

## Verificación del despliegue

Una vez desplegado, verifica que el sistema funciona correctamente accediendo a:

- `[URL]/health` — Endpoint de salud del sistema
- `[URL]/api` — Documentación de la API

## Solución de problemas comunes

| Problema | Causa probable | Solución |
|---|---|---|
| Error de conexión a BD | Credenciales incorrectas | Verificar variables de entorno |
| Puerto en uso | Otro proceso usa el puerto | Cambiar el puerto en .env |
| Error de dependencias | Versión incompatible | Verificar versiones en package.json |