# Seguridad del Sistema — GaiaFact

Esta sección documenta las prácticas, modelos y mecanismos de seguridad implementados en GaiaFact para garantizar la protección de la información, la integridad de los datos y la operación segura del sistema.

---

## 1. Modelo de Amenazas

El modelo de amenazas identifica los posibles riesgos y escenarios que pueden comprometer la seguridad del sistema GaiaFact.

### **1.1 Principales amenazas detectadas**

#### **Amenaza 1: Acceso No Autorizado**
- **Descripción:** Un usuario no autorizado intenta acceder al sistema o a información restringida.  
- **Impacto:** Alto  
- **Vectores:** Contraseñas débiles, robo de credenciales, sesiones sin expirar.

#### **Amenaza 2: Manipulación de Datos**
- **Descripción:** Alteración de facturas, productos o usuarios sin permisos.  
- **Impacto:** Crítico  
- **Vectores:** Usuarios internos maliciosos, fallos de validación, brechas de permisos.

#### **Amenaza 3: Inyección o Manipulación de Peticiones**
- **Descripción:** Intento de enviar datos maliciosos a través de formularios o de la API.  
- **Impacto:** Alto  
- **Vectores:** Inputs sin sanitizar, endpoints no protegidos.

#### **Amenaza 4: Robo de Información**
- **Descripción:** Acceso a información sensible como facturas, datos personales o registros.  
- **Impacto:** Alto  
- **Vectores:** Canales sin cifrado, tokens expuestos, mala práctica en manejo de datos.

#### **Amenaza 5: Denegación de Servicio (DoS)**
- **Descripción:** Sobrecarga del sistema para impedir su funcionamiento.  
- **Impacto:** Medio  
- **Vectores:** Peticiones repetidas o automatizadas, endpoints sin límites.

---

## 2. Modelos de Seguridad Implementados

En GaiaFact se integraron diferentes mecanismos y medidas de seguridad para mitigar las amenazas detectadas.

### **2.1 Autenticación y Autorización**
- Inicio de sesión mediante credenciales únicas por usuario.  
- Asignación de **roles**: Usuario, Administrador y Superadmin.  
- Acceso restringido según el rol.  
- Token JWT para validar la sesión del usuario.  

### **2.2 Validación y Sanitización**
- Validación de inputs en formularios y endpoints.  
- Sanitización de campos sensibles (nombres, correos, descripciones).  
- Prevención de inyección maliciosa en solicitudes.

### **2.3 Protección de la API**
- Tokens JWT firmados con clave privada.  
- Expiración automática de sesiones.  
- Middleware de validación en cada ruta.  
- Restricción de acceso a endpoints según el rol.

### **2.4 Seguridad de Datos**
- Cifrado de contraseñas con bcrypt.  
- No se almacenan contraseñas en texto plano.  
- Manejo seguro de información de facturas y usuarios.  
- Separación entre frontend y backend.

### **2.5 Seguridad de Sesiones**
- Expiración automática del token.  
- Logout seguro (invalidación local del token).  
- Prevención contra ataques de reuso de token.

### **2.6 Seguridad en Comunicaciones**
- Peticiones manejadas mediante HTTPS (en despliegue real).  
- Separación de claves y variables mediante archivos `.env`.

---

## 3. Historias de Arquitectura de Seguridad

A continuación se presentan las historias que describen cómo la seguridad se integra en la arquitectura del software.

### **3.1 Historia 1 — Protección de Accesos**
**Como** superadmin,  
**quiero** que el sistema valide los roles de usuario,  
**para** asegurar que solo los usuarios autorizados puedan acceder a información sensible.

**Criterios:**
- El sistema valida el token JWT.  
- El rol determina el acceso a módulos.  
- Se deniega el acceso cuando el rol no cumple los permisos.

---

### **3.2 Historia 2 — Manejo Seguro de Credenciales**
**Como** usuario,  
**quiero** que mis contraseñas estén protegidas,  
**para** evitar accesos no autorizados aunque la base de datos sea comprometida.

**Criterios:**
- Contraseñas cifradas con bcrypt.  
- Nunca se almacenan claves en texto plano.  
- Claves no se revelan en respuestas de la API.

---

### **3.3 Historia 3 — Verificación de Datos**
**Como** administrador,  
**quiero** que los formularios y APIs validen los datos,  
**para** evitar información maliciosa o manipulada.

**Criterios:**
- Validación de campos requeridos.  
- Sanitización de texto y números.  
- Errores controlados con mensajes claros.

---

### **3.4 Historia 4 — Sesiones Seguras**
**Como** usuario,  
**quiero** que mi sesión caduque automáticamente después de un tiempo,  
**para** evitar que alguien use mi cuenta sin permiso.

**Criterios:**
- Token JWT con tiempo de expiración.  
- Expiración hace que las rutas protegidas devuelvan error 401.  

---

### **3.5 Historia 5 — Seguridad de la Información**
**Como** empresa,  
**quiero** que los datos de facturación estén protegidos,  
**para** cumplir estándares de seguridad y evitar manipulación.

**Criterios:**
- Envío y recepción a través de HTTPS (en producción).  
- Acceso a facturas solo por usuarios autorizados.  
- Información protegida en la API.

---
