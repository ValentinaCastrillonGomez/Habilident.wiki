# Manual de Despliegue de una Aplicación HabiliDent


## Requisitos Previos
Antes de comenzar, asegúrate de tener instalados los siguientes elementos en tu servidor de despliegue:

- **Node.js** y **npm** (versión recomendada 20.x o superior para NestJS y Angular).
- **MongoDB** para la base de datos ya que la aplicación lo requiere.

Clona el repositorio del proyecto:

git clone https://github.com/ValentinaCastrillonGomez/Habilident

## Configuración del Backend (NestJS)

Configuración del Entorno

Sobre la carpeta backend instala las dependencias necesarias:

**npm install**

Configura las variables de entorno en un archivo .env en la raíz del proyecto (estas variables deben incluir la configuración de la base de datos, el puerto de la aplicación y cualquier otro dato sensible):

MONGO_URI= #url de la base de datos
SECRET_KEY= #clave de encriptación de los token de acceso
ORIGIN_HOST= #dominio donde estará desplegado el frontend
EMAIL_HOST= #dominio del servidor de correos
EMAIL_USERNAME= #correo desde donde se envían las notificaciones
EMAIL_PASSWORD= #contraseña del correo

Construcción y Ejecución del Backend

Construye el proyecto de NestJS para producción:

**npm run build**

Inicia el servidor en modo producción:

**npm run start:prod**

Verifica que el backend está corriendo visitando **http://localhost:3000** o el puerto configurado.


## Configuración del Frontend (Angular)

Construcción de la Aplicación Angular

Instala las dependencias necesarias:

**npm install**

Configura las variables de entorno de producción en:

**src/environments/environment.ts**

export const environment = {
  BASE_URL: '', // Asegúrate de que esta URL coincida con la del backend.
  SOCKET_URL: '', // Asegúrate de que esta URL coincida con la del backend.
};

Construye la aplicación Angular para producción:

**npm run build**

Esto generará una carpeta dist con los archivos estáticos optimizados para producción.


Configuración del Servidor para el Frontend

Puedes utilizar Nginx para servir los archivos estáticos de Angular:

Instalar Nginx si no lo tienes:

**sudo apt update**
**sudo apt install nginx**

Configura un nuevo bloque de servidor en Nginx para tu aplicación:

**sudo nano /etc/nginx/sites-available/default**

Dentro del archivo de configuración, añade la siguiente configuración:


server {
    listen 80;
    server_name tu_dominio.com;

    root /ruta/a/tu/proyecto/dist/nombre-del-proyecto;  # Cambia esta ruta
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location /api/ {
        proxy_pass http://localhost:3000/;  # Asegúrate de que el puerto coincide con el del backend.
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}

Reinicia Nginx para aplicar los cambios:

**sudo systemctl restart nginx**


## Prueba y Verificación

Abre un navegador y visita **http://tu_dominio.com** para asegurarte de que la aplicación Angular está siendo servida correctamente.

Prueba también las rutas del backend mediante las APIs expuestas (por ejemplo, http://tu_dominio.com/api).

## Actualización y Despliegue de Nuevas Versiones

Para el backend y el frontend:
Navega al directorio del backend y frontend, actualiza el código desde el repositorio, instala las nuevas dependencias y reinicia el servicio.

**git pull origin main**
**npm install**
**npm run build**

Verifica nuevamente que tanto el frontend como el backend estén funcionando correctamente.


Este manual cubre los pasos básicos para desplegar y configurar una aplicación Angular y NestJS en un entorno de producción.

