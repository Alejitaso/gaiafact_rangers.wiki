# Diagramas Generales

Esta sección contiene todos los diagramas realizados para el proyecto, organizados por tipo.

---

## 1. Diagrama de Base de Datos <br>

**Descripción breve:** Este diagrama se realizó para representar la estructura completa de la base de datos y mostrar cómo se relacionan las tablas entre sí. Sirve como guía para entender cómo se almacena y organiza la información dentro del sistema.

Diagrama del modelo de datos utilizado en el proyecto, detallando las tablas principales y sus conexiones. <br>

![base de datos_actu_page-0001 (1)](https://github.com/user-attachments/assets/7a764d0b-6da9-43d5-869d-17c6a7d389cc)
![base de datos_actu_page-0001 (2)](https://github.com/user-attachments/assets/8eb75e2f-efe5-41ef-9096-99ce619adf4d)

---

## 2. Diagrama de Clases

**Descripción breve:** Este diagrama se realizó para representar las clases del sistema, sus atributos, métodos y relaciones. Ayuda a visualizar la estructura interna del código y la lógica orientada a objetos del proyecto.

Carpeta destinada exclusivamente para el diagrama de clases del proyecto.

- **diagrama de clases**

<br>

<img src="https://github.com/user-attachments/assets/a5ca5b23-e301-4f30-b5b2-3a06e776113d" width="900" alt="Diagrama de Clases 1">

- ### Ver diagrama de Clases en PDF
[Abrir carpeta en Drive](https://drive.google.com/drive/folders/1nGAtwpzlQKMyEcr2u97wfzAIJFy4xUEP)

---

## 3. Diagramas de Actividades

**Descripción breve:** Estos diagramas se realizaron para mostrar el flujo de actividades que ejecutan los diferentes tipos de usuarios. Sirven para entender paso a paso cómo se comporta el sistema en cada proceso.

Incluye todos los diagramas de actividades del sistema.

---

- **diagrama de actividad 1 Admin**

<br>

<img src="https://github.com/user-attachments/assets/c2d9d4ce-8d5f-40ac-93bc-4ea18c845e2a" width="900" alt="Diagrama de Actividades 1 (Admin)">

---

- **diagrama de actividad 2 Cliente**

<br>

<img src="https://github.com/user-attachments/assets/9ba4abbf-0316-4006-91fc-b495bbd39c17" width="900" alt="Diagrama de Actividades 2 (Cliente)">

---

- **diagrama de actividad 3 Usuario**

<br>

<img src="https://github.com/user-attachments/assets/9be7dc55-b2f5-49e4-b8c3-504ceb18b5da" width="900" alt="Diagrama de Actividades 3 (Usuario)">

---

## 4. Diagramas de Secuencia

**Descripción breve:** Estos diagramas se realizaron para mostrar cómo interactúan los objetos y componentes del sistema a lo largo del tiempo. Sirven para entender el orden exacto de las operaciones en cada flujo.

Contiene los diagramas de secuencia por cada flujo del sistema.

---

- **Diagrama de secuencia 1 SuperAdmin**

<br>

<img src="https://github.com/user-attachments/assets/78410e1f-8914-4606-a5ac-44719cbda5ad" width="900" height="800" alt="Diagrama de Secuencia 1 SuperAdmin">

---

- **Diagrama de secuencia 2 Administrador**

<br>

<img src="https://github.com/user-attachments/assets/8af5311d-f283-4093-8b9e-d36e684dc09b" width="900" height="800" alt="Diagrama de Secuencia 2 Administrador">

---

- **Diagrama de secuencia 3 Usuario**

<br>

<img src="https://github.com/user-attachments/assets/667f85fb-b538-4c13-95aa-a66fe4766ea8" width="900" alt="Diagrama de Secuencia 3 Usuario">

---

- **Diagrama de secuencia 4 Cliente**

<br>

<img src="https://github.com/user-attachments/assets/af5eac8b-c8e2-4cd5-824d-b4df38bce58f" width="900" alt="Diagrama de Secuencia 4 Cliente">

---

## 5. Diagrama de Componentes

**Descripción breve:** Este diagrama se realizó para mostrar cómo se organizan los módulos principales del sistema y cómo se comunican entre sí. Sirve como vista general de la arquitectura del software.

Incluye el diagrama general de componentes del sistema.

- **diagrama de componentes**

<br>

<img src="https://github.com/user-attachments/assets/f14929ce-24f7-46d7-8a1f-5a279ae5feb1" alt="Diagrama de Componentes">

<br>

- ### Ver diagrama de Componentes en PDF
[Abrir carpeta en Drive](https://drive.google.com/drive/folders/1gL8jKeFMus--IoRpi-YIvGaLA0p0ndnK)

---

## 6. Tecnologías Utilizadas

El desarrollo de GaiaFact se construyó usando una arquitectura moderna, modular y optimizada para manejar la facturación electrónica de forma ágil.

### Backend
- **Node.js** – Entorno principal del servidor.
- **Express.js** – Framework para creación de APIs REST.
- **MongoDB** – Base de datos NoSQL utilizada para almacenamiento complementario.
- **Mongoose** – ODM para bases de datos MongoDB.
- **JWT (JSON Web Tokens)** – Sistema de autenticación y manejo de sesiones por roles.

### Frontend
- **HTML, CSS y JavaScript** – Base de toda la interfaz.
- **SweetAlert2** – Alertas modernas dentro de la plataforma.
- **Fetch API** – Comunicación del frontend con los servicios backend.

### Integraciones y Servicios
- **Integración DIAN (Simulada)** – Flujo completo para validar facturación electrónica.
- **Nodemailer** – Envío automático de correos informativos a los clientes.
- **QR y Barras (BR Code)** – Generación y visualización dentro de la factura.

### Pruebas y Documentación
- **Postman** – Validación, documentación y pruebas de todos los endpoints del sistema.
- **Colecciones Postman** – Utilizadas para probar login, roles, CRUDs y simulación de envíos a la DIAN.

### DevOps / Entorno
- **GitHub** – Control de versiones, wiki y documentación del proyecto.
- **Railway** – Despliegue del backend en entornos online.
- **Sendgrid** - Para el envío de correos electrónicos

---
