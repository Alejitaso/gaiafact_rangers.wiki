# Seguridad del Sistema — GaiaFact

Esta sección documenta las prácticas, modelos y mecanismos de seguridad implementados en GaiaFact para garantizar la protección de la información, la integridad de los datos y la operación segura del sistema.

---

# 1.  Modelo de Amenazas

El modelo de amenazas identifica los posibles riesgos y escenarios que pueden comprometer la seguridad del sistema GaiaFact.

---

## Principales amenazas detectadas

### **Amenaza 1: Acceso no autorizado**
| Elemento | Detalle |
|---------|---------|
| **Descripción** | Un usuario no autorizado intenta acceder al sistema o a información restringida. |
| **Impacto** | Alto |
| **Vectores** | Contraseñas débiles, robo de credenciales, sesiones sin expirar. |

---

### **Amenaza 2: Manipulación de Datos**
| Elemento | Detalle |
|---------|---------|
| **Descripción** | Alteración de facturas, productos o usuarios sin permisos. |
| **Impacto** | Crítico |
| **Vectores** | Usuarios internos maliciosos, fallos de validación, brechas de permisos. |

---

### **Amenaza 3: Inyección o manipulación de peticiones**
| Elemento | Detalle |
|---------|---------|
| **Descripción** | Intento de enviar datos maliciosos a través de formularios o de la API. |
| **Impacto** | Alto |
| **Vectores** | Inputs sin sanitizar, endpoints no protegidos. |

---

### **Amenaza 4: Robo de Información**
| Elemento | Detalle |
|---------|---------|
| **Descripción** | Acceso a información sensible como facturas, datos personales o registros. |
| **Impacto** | Alto |
| **Vectores** | Canales sin cifrado, tokens expuestos, mala práctica en manejo de datos. |

---

### **Amenaza 5: Denegación de Servicio (DoS)**
| Elemento | Detalle |
|---------|---------|
| **Descripción** | Sobrecarga del sistema para impedir su funcionamiento. |
| **Impacto** | Medio |
| **Vectores** | Peticiones repetidas o automatizadas, endpoints sin límites. |

---

# 2. Modelos de Seguridad Implementados

En GaiaFact se integraron diferentes mecanismos y medidas para mitigar las amenazas detectadas.

---

## **Autenticación y Autorización**
| Mecanismo | Descripción |
|-----------|-------------|
| Inicio de sesión | Credenciales únicas por usuario |
| Roles | Usuario, Administrador, Superadmin |
| Accesos | Restricciones según rol |
| Token JWT | Valida la sesión del usuario |

---

## **Validación y Sanitización**
| Mecanismo | Descripción |
|-----------|-------------|
| Validación | Inputs en formularios y endpoints |
| Sanitización | Nombres, correos, descripciones |
| Prevención | Evita inyección maliciosa |

---

## **Protección de la API**
| Mecanismo | Descripción |
|-----------|-------------|
| Tokens JWT | Firmados con clave privada |
| Sesiones | Expiran automáticamente |
| Middleware | Valida cada ruta |
| Acceso | Filtrado por rol |

---

## **Seguridad de Datos**
| Mecanismo | Descripción |
|-----------|-------------|
| Cifrado | Contraseñas con bcrypt |
| Sin texto plano | Nunca se guardan claves directamente |
| Datos sensibles | Manejo seguro de usuarios y facturas |
| Arquitectura | Separación frontend-backend |

---

## **Seguridad de Sesiones**
| Mecanismo | Descripción |
|-----------|-------------|
| Expiración del token | Sesiones seguras |
| Logout seguro | Invalidación local |
| Prevención | Evita reuso del token |

---

## **Seguridad en Comunicaciones**
| Mecanismo | Descripción |
|-----------|-------------|
| HTTPS | En despliegue real |
| Variables | Manejo seguro con `.env` |

---

# 3. Historias de Arquitectura de Seguridad

A continuación se presentan las historias que describen cómo la seguridad se integra en la arquitectura del software.

---

## **Historia 1 — Protección de Accesos**
| Campo | Contenido |
|-------|-----------|
| **Como** | Superadmin |
| **Quiero** | Que el sistema valide los roles |
| **Para** | Asegurar que solo usuarios autorizados accedan a información sensible |

**Criterios de aceptación**
- El sistema valida el token JWT  
- El rol determina el acceso  
- Se deniega el acceso si no cumple permisos

---

## **Historia 2 — Manejo Seguro de Credenciales**
| Campo | Contenido |
|-------|-----------|
| **Como** | Usuario |
| **Quiero** | Que mis contraseñas estén protegidas |
| **Para** | Evitar accesos no autorizados |

**Criterios**
- Contraseñas cifradas con bcrypt  
- No se almacenan en texto plano  
- No se revelan en respuestas de API  

---

## **Historia 3 — Verificación de Datos**
| Campo | Contenido |
|-------|-----------|
| **Como** | Administrador |
| **Quiero** | Validación de formularios y APIs |
| **Para** | Evitar datos maliciosos |

**Criterios**
- Validación de campos requeridos  
- Sanitización de entradas  
- Errores con mensajes claros  

---

## **Historia 4 — Sesiones Seguras**
| Campo | Contenido |
|-------|-----------|
| **Como** | Usuario |
| **Quiero** | Sesión con expiración automática |
| **Para** | Evitar uso sin permiso |

**Criterios**
- JWT con expiración  
- Acceso denegado (401) al expirar  

---

## **Historia 5 — Seguridad de la Información**
| Campo | Contenido |
|-------|-----------|
| **Como** | Empresa |
| **Quiero** | Datos de facturación protegidos |
| **Para** | Cumplir estándares y evitar manipulaciones |

**Criterios**
- HTTPS en producción  
- Acceso restringido a facturas  
- Protección de información en la API  

---

