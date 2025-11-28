# Configuración del Proyecto

En esta sección se encuentra todo lo necesario para preparar tu entorno de trabajo y ejecutar GaiaFact correctamente.

---

## 1. Requisitos Previos del Sistema

Estos son los requisitos mínimos recomendados para que GaiaFact funcione sin problemas durante el desarrollo.

### **Hardware**
| Componente | Requisito |
|-----------|-----------|
| **CPU** | Procesador Dual-Core 2.0 GHz o superior |
| **RAM** | 4 GB (mínimo) — 8 GB recomendado |
| **Almacenamiento** | 2 GB libres para proyecto + dependencias |
| **Sistema Operativo** | Windows 10/11, Linux o macOS |

### **Software Necesario**
| Herramienta | Versión Recomendada |
|-------------|---------------------|
| **Node.js** | v18.x o superior |
| **NPM** | v9.x o superior |
| **Git** | Última versión estable |
| **PostgreSQL** | v14+ |
| **MongoDB Community Edition** | v5+ |
| **Postman** | Última versión |

> **Nota:** Para computadores de bajos recursos, se recomienda instalar MongoDB en modo servicio o usar versiones portátiles.

---

## 2. Requisitos Previos del Proyecto

Antes de clonar y ejecutar GaiaFact, asegúrate de contar con:

- Git configurado con tu usuario.
- Acceso al repositorio en GitHub.
- Permisos de ejecución para scripts según tu sistema operativo.

---

## 3. Clonar el Repositorio

Clonar GaiaFact desde GitHub:

```bash
git clone https://github.com/Alejitaso/gaiafact.git


### Para entrar al proyecto:

cd gaiafact_rangers

---

<br>

```bash

### Instalación y Dependencias

### Backend:

cd backend
npm install


### Frontend:

cd frontend
npm install


---

<br>

## 8. Configuracion de Varibales de Entorno

```bash

PORT=4000 Frontend
PORT=3000 Backend
MONGO_URI=mongodb://localhost:27017/facturacion

---

## 9. Base de datos MongoDB

El proyecto utiliza MongoDB como base de datos principal.

Puedes usar:

MongoDB local instalado en tu PC

Para iniciar MongoDB local:

```bash
mongod


La base de datos se creará automáticamente cuando el backend empiece a recibir datos.

---


## 10. Pruebas de API con Postman

Utilizamos Postman para probar todos los endpoints del backend.

Si tu repositorio tiene una colección, puedes importarla desde la carpeta postman/.
Si no, puedes crear tus propias pruebas:

- Registro de usuario

- Login

- CRUD de productos

- CRUD de facturación

- Roles y permisos

- Generación y consulta de facturas

---

## 11. Verificación final del entorno

Antes de empezar a trabajar, asegúrate de que:

- El backend esté ejecutándose sin errores.

- El frontend cargue correctamente.

- MongoDB esté activo y accesible.

- Las rutas del backend respondan correctamente (probadas con Postman).

- La comunicación frontend → backend → base de datos funcione.

Con esto ya esta el entorno de desarrollo del proyecto listo y funcionando al 100%.

