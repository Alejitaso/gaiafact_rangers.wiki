# Documentación Principal: Sistema de Gestión GaiaFact
---
## 0.Que no hace el aplicativo 

1. Validación y Certificación Legal Real con la DIAN:
* Razón: El aplicativo simula el proceso de envío y recepción de la autoridad fiscal (DIAN) y genera un CUFE inventado.
* Lo que no hace: No se conecta a los entornos de pruebas o producción reales de la DIAN ni utiliza certificados digitales legales para obtener una validez fiscal auténtica de las facturas.

2. Procesamiento de Pagos y Conexión con Datáfonos (TPV):
* Razón: El proyecto se enfoca en la emisión del documento fiscal, no en la gestión del dinero.
* Lo que no hace: No tiene integración con terminales de punto de venta (datáfonos) o pasarelas de pago virtuales. Todos los pagos se registran como un registro manual en la factura, sin procesar la transacción financiera real de tarjetas de crédito/débito.

3. Gestión de Documentos Post-Venta Fiscalmente Válidos:
* Razón: Para simplificar el alcance, el proyecto se centra en la emisión inicial de la factura.
* Lo que no hace: No tiene la funcionalidad para generar Notas de Crédito (por devoluciones o anulaciones) o Notas de Débito que requieran una segunda validación por parte de la autoridad fiscal para su validez legal.

4. Generación de Reportes Contables y Fiscales Avanzados:
* Razón: El énfasis está en la funcionalidad transaccional (crear, ver, registrar) y la simulación técnica.
* Lo que no hace: No genera reportes periódicos y consolidados (ej. libros de IVA o informes de retenciones) que son necesarios para las declaraciones contables oficiales de una empresa.

5. Auditoría y Trazabilidad Avanzada (Anti-Fraude):
* Razón: El aplicativo implementa un registro de actividad básica mediante la ruta /logs, cumpliendo con el requisito fundamental de tener un seguimiento de las acciones de los usuarios.
* Lo que no hace: no evita que un un super administrador malintencionado ejecute una acción un ("robo directo"), pero garantiza la trazabilidad y la identificación forense de quién, cuándo y cómo se comprometió el sistema

## 1. Estado Actual del Proyecto

| Versión | Estado | Descripción |
| :--- | :--- | :--- |
| **V1.0** | 🟢 Finalizada | Primera versión beta presentada. |
| **V2.0** | 🟢 Finalizada | Versión presentada como proyecto final del SENA. |
| **V3.0** | 🟢 Finalizada | Implementación actual con mejoras y correcciones. |

> **NOTA:** La versión activa de desarrollo corresponde a la V3.0. Las versiones anteriores sirven como referencia histórica del avance del proyecto.

---

## 2. Descripción General del Sistema

**GaiaFact** es una plataforma moderna para la gestión completa de facturación electrónica.Incluye manejo de usuarios con roles, inventario, generación y visualización de facturas, notificaciones, códigos QR y BR, registro de productos, perfil de usuario, módulo de contacto y una interfaz de inicio limpia y organizada.

Su objetivo principal es ofrecer un entorno seguro, escalable y funcional para la administración de procesos de facturación.

---

## 3. Diagrama de Arquitectura General

El diagrama de arquitectura es esencial porque permite visualizar de manera clara cómo está organizado el sistema, mostrando sus componentes principales y la forma en que se comunican entre sí. Esto facilita la comprensión del funcionamiento del software tanto para desarrolladores como para otros miembros del equipo

<img width="1140" height="738" alt="Diagrama de Arquitectura (1)" src="https://github.com/user-attachments/assets/c65d7be1-6116-42f8-bab7-33684a2fb5c3" />

---


## 4. Módulos Principales del Sistema

Estos son los módulos principales que el usuario puede encontrar dentro de la plataforma:

- **Inicio**  
- **Facturación**  
- **Ver Factura**  
- **Códigos (QR / BR)**  
- **Registro de Usuarios y Productos**  
- **Notificaciones**  
- **Inventario**  
- **Perfil**  
- **Contacto**

---

---

## 5. Alcance del Proyecto

El sistema GaiaFact fue desarrollado como una solución completa para la gestión de facturación electrónica dentro del entorno académico del SENA. Aunque no se implementará en un entorno productivo real, el proyecto está construido siguiendo buenas prácticas y simulando procesos oficiales como la integración con la DIAN.

### Incluye

- **Gestión de usuarios y clientes**  
  Registro, edición y control de roles (Administrador, SuperAdmin, Usuario regular).  
  Incluye la administración de clientes con creación y edición de información.

- **Facturación electrónica**  
  Creación, edición, consulta y validación de facturas con cálculo automático de impuestos.

- **Integración en tiempo real con la DIAN (simulada)**  
  Flujo completo de validación simulada para replicar el proceso oficial de la DIAN y asegurar que la factura pueda ser enviada, validada y retornada en el menor tiempo posible.

- **Gestión de productos y servicios**  
  Registro, actualización y control básico del inventario.

- **Notificaciones por correo**  
  Envío automático al cliente cuando se genera una factura.

- **Panel de administración**  
  Visualización general del sistema y herramientas de control para administradores.

- **Control de accesos según rol**  
  Las vistas y acciones disponibles cambian dinámicamente dependiendo del rol asignado.

- **Subida de imágenes al carrusel del Inicio**  
  Gestión visual del contenido principal desde el módulo de administración.

- **Diseño responsive adaptado a dispositivos móviles**  
  La plataforma está optimizada para ajustarse correctamente a las pantallas de teléfonos y garantizar una experiencia fluida.

---

## Que no hace el aplicativo 

1. Validación y Certificación Legal Real con la DIAN:
* Razón: El aplicativo simula el proceso de envío y recepción de la autoridad fiscal (DIAN) y genera un CUFE inventado.
* Lo que no hace: No se conecta a los entornos de pruebas o producción reales de la DIAN ni utiliza certificados digitales legales para obtener una validez fiscal auténtica de las facturas.

2. Procesamiento de Pagos y Conexión con Datáfonos (TPV):
* Razón: El proyecto se enfoca en la emisión del documento fiscal, no en la gestión del dinero.
* Lo que no hace: No tiene integración con terminales de punto de venta (datáfonos) o pasarelas de pago virtuales. Todos los pagos se registran como un registro manual en la factura, sin procesar la transacción financiera real de tarjetas de crédito/débito.

3. Gestión de Documentos Post-Venta Fiscalmente Válidos:
* Razón: Para simplificar el alcance, el proyecto se centra en la emisión inicial de la factura.
* Lo que no hace: No tiene la funcionalidad para generar Notas de Crédito (por devoluciones o anulaciones) o Notas de Débito que requieran una segunda validación por parte de la autoridad fiscal para su validez legal.

4. Generación de Reportes Contables y Fiscales Avanzados:
* Razón: El énfasis está en la funcionalidad transaccional (crear, ver, registrar) y la simulación técnica.
* Lo que no hace: No genera reportes periódicos y consolidados (ej. libros de IVA o informes de retenciones) que son necesarios para las declaraciones contables oficiales de una empresa.

5. Auditoría y Trazabilidad Avanzada (Anti-Fraude):
* Razón: El aplicativo implementa un registro de actividad básica mediante la ruta /logs, cumpliendo con el requisito fundamental de tener un seguimiento de las acciones de los usuarios.
* Lo que no hace: no evita que un un super administrador malintencionado ejecute una acción un ("robo directo"), pero garantiza la trazabilidad y la identificación forense de quién, cuándo y cómo se comprometió el sistema

---

### Público Objetivo

El sistema GaiaFact está dirigido principalmente a:

- Personas interesadas en llevar un seguimiento organizado de sus facturas.  
- Adultos jóvenes.  
- Usuarios familiarizados con la tecnología y el uso de herramientas digitales.  

Este público objetivo garantiza que la interfaz, funcionalidades y experiencia de uso sean adecuadas para personas con conocimientos básicos o medios en herramientas tecnológicas.


---
## 6. Mockups 
---
En esta sección se presentan los mockups de la interfaz, utilizados como guía  visual para el diseño y<br>desarrollo del sistema.
<br>
[mockups .pdf](https://github.com/user-attachments/files/24045433/mockups.pdf)
<br>
[MOCKAPS DE GAIAFACT.pdf](https://github.com/user-attachments/files/24045435/MOCKAPS.DE.GAIAFACT.pdf)
<br>
[Mocakps.pdf](https://github.com/user-attachments/files/24045436/Mocakps.pdf)
<br>
[mockups_a.pdf](https://github.com/user-attachments/files/24045438/mockups_a.pdf)
<br>
[mockups.pdf](https://github.com/user-attachments/files/24045439/mockups.pdf)

