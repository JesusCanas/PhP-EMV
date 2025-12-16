# 🚀 Entorno Mínimo Viable (EMV) PHP, Apache y MySQL con Docker Compose

Este proyecto configura un **entorno de desarrollo web rápido y reproducible** utilizando **Docker Compose**. Está basado en los siguientes componentes principales:

- **PHP 8.3** corriendo sobre **Apache**
- **MySQL 8.0** para la persistencia de datos

Ideal para desarrollo local, pruebas rápidas o como base para proyectos PHP tradicionales.

---

## 📋 Requisitos Previos

Asegúrate de tener instalado y configurado en tu sistema:

- **Docker Engine**
- **Docker Compose**

Puedes verificar la instalación con:

```bash
docker --version
docker compose version
```

---

## 📂 Estructura del Proyecto

La estructura de carpetas es **crucial** para el correcto funcionamiento del **Montaje de Código (Bind Mount)**.

Tu terminal debe estar ubicada en la carpeta raíz `php/` al ejecutar los comandos.

```text
php/
├── docker-compose.yml   # Archivo de configuración principal (la "receta" del entorno)
└── app/                 # Carpeta de código fuente (Montaje de Código)
    └── index.php        # Script PHP principal (punto de entrada)
```

---

## ⚙️ Configuración del Entorno (`docker-compose.yml`)

Este archivo define y orquesta los servicios necesarios, permitiendo la comunicación entre ellos a través de la **red interna de Docker**.

| Servicio | Imagen Base | Puerto Expuesto | Persistencia | Propósito |
|--------|-------------|----------------|-------------|-----------|
| **`app`** | `php:8.3-apache` | `8080:80` | Montaje de Código | Servidor web que ejecuta el código PHP desde `./app`. |
| **`database`** | `mysql:8.0` | — | Volumen persistente | Almacenamiento seguro de datos MySQL (`dbdata`). |

---

## 🗄️ Credenciales de la Base de Datos

El servicio `database` utiliza **variables de entorno** para la **inicialización automática** de la base de datos al arrancar el contenedor.

| Parámetro | Valor | Uso |
|---------|-------|-----|
| **Nombre de la DB** | `proyecto_emv` | Esquema principal de la aplicación |
| **Usuario de la App** | `user_emv` | Usuario utilizado por PHP para conectarse a MySQL |
| **Contraseña de la App** | `password_emv` | Contraseña del usuario de la aplicación |

> 🔐 **Nota:** Estas credenciales son solo para desarrollo local. No deben usarse en producción.

---

## 🚀 Inicio y Ejecución del Entorno

Sigue estos pasos para levantar el entorno:

1. Abre tu terminal.
2. Navega a la carpeta raíz del proyecto:

   ```bash
   cd php
   ```

3. Construye (si es necesario) e inicia los servicios en segundo plano:

   ```bash
   docker compose up -d
   ```

---

## ✅ Pruebas y Validación

### 1️⃣ Verificación de Arranque

Asegúrate de que los contenedores estén corriendo correctamente:

```bash
docker compose ps
```

**Resultado esperado:**
- La columna **State** debe mostrar `running` o `Up` para ambos contenedores (por ejemplo: `mi-app-web` y `mi-db-mysql`).

---

### 2️⃣ Validación Web

Confirma que el servidor web y el montaje de código funcionan correctamente:

1. Abre tu navegador web.
2. Accede a la siguiente URL:

```
http://localhost:8080
```

✅ **Validación correcta:**
- Ves el contenido de `app/index.php`.
- Cualquier cambio en `app/index.php` se refleja **instantáneamente** sin reiniciar contenedores.

---

### 3️⃣ Detención del Entorno

Cuando termines de trabajar, detén y elimina los contenedores con:

```bash
docker compose down
```

📦 Gracias al volumen persistente y a la configuración del contenedor, los **datos de MySQL no se perderán**.

---

## 📌 Notas Finales

- Este EMV es ideal como punto de partida para proyectos PHP clásicos.
- Puedes extenderlo fácilmente agregando:
  - phpMyAdmin
  - Composer
  - Extensiones PHP adicionales
  - Variables de entorno personalizadas

¡Listo! 🎉 Ya tienes un entorno PHP + Apache + MySQL funcional usando Docker Compose.

