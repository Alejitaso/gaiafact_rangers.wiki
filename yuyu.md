# 📚 Documentación Principal: Sistema de Gestión GaiaFact

¡Bienvenidos a la Wiki de GaiaFact! Aquí se encuentra la documentación técnica y funcional de la aplicación.

---

## 1. 📢 Estado Actual del Proyecto

| Versión | Última Modificación | Estado | Enlace al Historial |
| :--- | :--- | :--- | :--- |
| **V1.2.0** | 24 de Noviembre, 2025 | 🟢 Producción | [Ver 'Releases'](URL_A_TU_REPOSITORIO/releases) |
| **V1.3.0** | Próximamente | 🟡 Desarrollo | [Ver 'Branch Dev'](URL_A_TU_REPOSITORIO/tree/development) |

> 💡 **NOTA IMPORTANTE:** La documentación de la V1.2.0 es la estable. Si trabajas en nuevas funcionalidades, consulta la documentación en el branch `development`.

---

## 2. 🗺️ Diagrama de Arquitectura General

El sistema se basa en una arquitectura de microservicios con una puerta de enlace central (`API Gateway`).

### Diagrama de Componentes
A continuación, se muestra una vista de alto nivel de los principales componentes y sus interacciones.


![diagrama de componentes_page-0001](<img src="https://github.com/user-attachments/assets/74cb3f0f-f25d-470c-89ba-eb03a4a12abb" width="800" height="400" alt="Diagrama de Arquitectura">)

* **Servicio de Usuarios (MS-AUTH):** Maneja la autenticación y autorización.
* **Servicio de Facturación (MS-BILLING):** Procesa la creación de facturas.
* **Base de Datos (PostgreSQL):** Almacén principal de datos.

---

## 3. 📝 Historias de Usuario (Funcionalidad)

### Módulo: Facturación

Esta tabla detalla las historias de usuario implementadas en la versión actual.

| ID | Historia de Usuario | Módulo | Estado |
| :---: | :--- | :---: | :---: |
| HU-001 | **Como** Administrador, **quiero** poder crear una factura electrónica, **para** registrar una venta oficial. | Facturación | ✅ Implementado |
| HU-002 | **Como** Cliente, **quiero** recibir una notificación por correo, **para** confirmar que mi factura ha sido generada. | Notificaciones | ✅ Implementado |
| HU-003 | **Como** Administrador, **quiero** un filtro por fecha, **para** buscar facturas rápidamente. | Reportes | 🚧 En Desarrollo |

---

## 4. ⚙️ Guía de Despliegue (Para Desarrolladores)

### Requisitos del Sistema

| Requisito | Versión Mínima |
| :--- | :--- |
| Node.js | v18.x |
| Docker | v20.10.x |
| Base de Datos | PostgreSQL 14 |

### Comandos de Instalación
Para levantar el entorno localmente usando Docker Compose:

```bash
# 1. Clonar el repositorio
git clone [https://github.com/Alejitaso/gaiafact.git](https://github.com/Alejitaso/gaiafact.git)

# 2. Navegar al directorio del proyecto
cd gaiafact

# 3. Levantar los servicios y la base de datos
docker-compose up -d

# El servicio estará disponible en http://localhost:8080