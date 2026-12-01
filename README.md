# Sistema de Seguimiento de Correos mediante QR

Sistema web desarrollado con Python y Django para gestionar y realizar el seguimiento de envíos mediante códigos QR, incorporando funcionalidades para clientes y administradores.

## Tecnologías utilizadas

- **Backend:** Python, Django
- **Frontend:** HTML5, CSS3
- **Base de datos:** MySQL
- **Identificación y seguimiento:** Códigos QR

## Módulos del sistema

### Módulo de clientes
Interfaz destinada a los clientes para acceder a las funcionalidades de consulta y seguimiento de sus envíos mediante códigos QR.

### Módulo de administración
Interfaz destinada a los administradores para gestionar la información relacionada con los envíos y sus procesos de seguimiento.

## Características principales

- Sistema de seguimiento de envíos mediante códigos QR.
- Interfaz web para clientes.
- Panel de administración.
- Gestión de información mediante Django.
- Persistencia de datos con MySQL.

## Instalación y ejecución

1. Clonar el repositorio:

   ```bash
   git clone https://github.com/AndyWeed2025/sistema-seguimiento-correos-qr.git
   ```

2. Ingresar al directorio:

   ```bash
   cd sistema-seguimiento-correos-qr
   ```

3. Crear y activar un entorno virtual:

   ```bash
   python -m venv venv
   ```

   En Windows:

   ```bash
   venv\Scripts\activate
   ```

4. Instalar las dependencias:

   ```bash
   pip install -r requirements.txt
   ```

5. Configurar la conexión a MySQL según los parámetros del proyecto.

6. Ejecutar las migraciones:

   ```bash
   python manage.py migrate
   ```

7. Iniciar el servidor:

   ```bash
   python manage.py runserver
   ```

## Base de datos

El sistema utiliza MySQL para almacenar y gestionar la información necesaria para el seguimiento de los envíos.

---

**Proyecto de desarrollo web realizado con Python y Django.**
