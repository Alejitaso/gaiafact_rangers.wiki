# Plan de Pruebas — GaiaFact  
Sistema de Facturación Electrónica

---

## 1. Introducción

### **1.1 Propósito**
Este documento establece el plan de pruebas para el sistema GaiaFact de facturación electrónica, con el objetivo de validar que todas las funcionalidades del sistema funcionen correctamente antes de su implementación final.

### **1.2 Alcance**
El plan cubre las siguientes secciones del sistema:

- Inicio (Carrusel de fotos)
- Facturación (Generar, agregar, cancelar facturas)
- Ver Factura (Consulta y búsqueda)
- Códigos (Código BR y Código QR)
- Registro (Usuario, Producto, Agregar Imagen)
- Notificaciones
- Inventario (Ver, modificar, agregar, actualizar, eliminar productos)
- Perfil (Gestión de usuarios para superadmin)
- Contacto
- Cerrar Sesión

### **1.3 Objetivo**
Verificar que todas las funcionalidades del sistema operen correctamente y que el usuario pueda realizar todas las tareas sin problemas.

---

## 2. Casos de Prueba por Módulo

---

### 2.1 Inicio

### **CP-001: Visualización del Carrusel de Fotos**

**Objetivo:** Verificar que el carrusel de fotos se muestra correctamente en la página de inicio.

| Paso | Acción | Resultado Esperado |
|------|--------|----------------------|
| 1 | Iniciar sesión | El sistema redirige a inicio |
| 2 | Observar carrusel | Imágenes visibles |
| 3 | Esperar cambio automático | Imágenes cambian automáticamente |
| 4 | Usar controles | Permite avanzar/retroceder |

**Criterio de aceptación:** El carrusel funciona correctamente.

---

### 2.2 Facturación

### **CP-002: Generar Nueva Factura**

**Objetivo:** Verificar creación de una factura.

| Paso | Acción | Resultado Esperado |
|------|--------|----------------------|
| 1 | Ir a Facturación | Vista visible |
| 2 | Clic en Generar Factura | Formulario se abre |
| 3 | Registrar cliente | Datos cargan |
| 4 | Agregar productos | Productos añadidos |
| 5 | Verificar totales | Cálculo correcto |
| 6 | Guardar factura | Factura creada |
| 7 | Ver PDF | PDF generado |

**Criterio de aceptación:** La factura se genera correctamente.

---

### **CP-003: Agregar Factura**

**Objetivo:** Validar agregación manual de facturas.

| Paso | Acción | Resultado Esperado |
|------|--------|----------------------|
| 1 | Ir a Facturación | Vista visible |
| 2 | Opción Agregar | Formulario se abre |
| 3 | Completar datos | Aceptados |
| 4 | Guardar | Factura agregada |
| 5 | Ver numeración | Consecutiva correcta |

**Criterio:** Facturas agregadas correctamente.

---

### **CP-004: Cancelar Factura**

**Objetivo:** Validar cancelación.

| Paso | Acción | Resultado Esperado |
|------|--------|----------------------|
| 1 | Abrir factura | Detalles visibles |
| 2 | Clic en Cancelar | Solicita confirmación |
| 3 | Confirmar | Factura cancelada |
| 4 | Validar estado | Estado: Cancelada |
| 5 | Intentar editar | No permite |

**Criterio:** Cancelación correcta.

---

### 2.3 Ver Factura

### **CP-005: Consultar Todas las Facturas**

**Objetivo:** Validar listado completo.

| Paso | Acción | Resultado Esperado |
|------|--------|----------------------|
| 1 | Ir a Ver Factura | Lista visible |
| 2 | Revisar lista | Todas visibles |
| 3 | Revisar campos | Correctos |
| 4 | Abrir factura | Detalles visibles |

---

### **CP-006: Buscar Factura por Número**

**Objetivo:** Validar búsqueda.

| Paso | Acción | Resultado Esperado |
|------|--------|----------------------|
| 1 | Ir a Ver Factura | Campo visible |
| 2 | Ingresar número | Aceptado |
| 3 | Buscar | Factura aparece |
| 4 | Buscar inexistente | Mensaje: no encontrado |

---

### **CP-007: Descargar/Ver PDF**

**Objetivo:** Validar PDF.

| Paso | Acción | Resultado Esperado |
|------|--------|----------------------|
| 1 | Abrir factura | Vista visible |
| 2 | Descargar PDF | Archivo generado |
| 3 | Abrir PDF | Legible |
| 4 | Ver contenido | Correcto |

---

### 2.4 Códigos

### **CP-008: Generar Código de Barras (BR)**

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1 | Ir a Códigos | Menú visible |
| 2 | Código BR | Vista abierta |
| 3 | Ingresar datos | Aceptados |
| 4 | Generar | Código visible |
| 5 | Descargar | Funciona |

---

### **CP-009: Generar Código QR**

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1 | Ir a Códigos | Menú visible |
| 2 | QR | Vista abierta |
| 3 | Ingresar datos | Aceptados |
| 4 | Generar | QR visible |
| 5 | Escanear | Funciona |
| 6 | Descargar | Funciona |

---

### 2.5 Registro

### **CP-010: Registrar Nuevo Usuario**

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1 | Ir a Registro → Usuario | Vista abierta |
| 2 | Ingresar datos | Aceptados |
| 3 | Validaciones | Correctas |
| 4 | Guardar | Registro exitoso |
| 5 | Ver listado | Usuario aparece |

---

### **CP-011: Registrar Producto**

### **CP-012: Agregar Imagen al Carrusel**

(se mantienen igual como en el documento)

---

### 2.6 NOTIFICACIONES

### **CP-013: Visualizar Notificaciones**

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1 | Ir a Notificaciones | Vista abierta |
| 2 | Ver listado | Visible |
| 3 | Abrir | Información completa |

---

### 2.7 Inventario

Incluye casos CP-014 al CP-018  
(Todo igual como en el documento original)

---

### 2.8 Perfil
Incluye CP-019, CP-020, CP-021

---

### 2.9 Contacto
Incluye CP-022

---

### 2.10 Cerrar Sesión
Incluye CP-023

---

## 3. Pruebas de Integración  
Incluye CP-024 y CP-025

---

## 4. Pruebas de Usabilidad  
Incluye CP-026 y CP-027

---

## 5. Gestión de Defectos

### **5.1 Clasificación**
- Crítico  
- Alto  
- Medio  
- Bajo  

### **5.2 Reporte de Defectos**
Debe incluir:  
- Caso de prueba  
- Descripción  
- Pasos  
- Resultado esperado vs actual  
- Evidencia  
- Severidad  
- Dispositivo/Navegador  

---

##  6. Criterios de Aceptación General
Para dar el sistema como aprobado:  
- No hay defectos críticos  
- Funcionalidades principales operativas  
- Navegación intuitiva  
- Datos correctos  
- Pruebas pasadas correctamente  

---

## 7. Recursos Necesarios

### **7.1 Equipo**
- 1 Líder de pruebas  
- 2 Testers  

### **7.2 Herramientas**
- Chrome, Firefox, Edge  
- PC, laptop, smartphone, tablet  
- Excel u otra herramienta para defectos  

### **7.3 Datos de Prueba**
- Usuarios de prueba  
- Productos de ejemplo  
- Clientes  
- Imágenes  

---

<br>

# Evaluación del Plan de Pruebas

| Número   | Caso de Prueba                         | Criterio de Aceptación                                                                                   | Cumple/No cumple | Estado    |
|----------|------------------------------------------|------------------------------------------------------------------------------------------------------------|------------------|-----------|
| C-P 001  | Visualización carrusel                   | El carrusel muestra las imágenes y cambia automáticamente.                                                | Cumple           | Superado  |
| C-P 002  | Generar Nueva Factura                    | La factura se genera correctamente con todos sus datos.                                                   | Cumple           | Superado  |
| C-P 003  | Agregar Factura                          | Las facturas se agregan correctamente al sistema.                                                         | Cumple           | Superado  |
| C-P 004  | Cancelar Factura                         | La factura cambia su estado a cancelada y no permite volver a editar.                                     | Cumple           | Superado  |
| C-P 005  | Consultar Todas las Facturas             | El listado muestra todas las facturas correctamente.                                                      | Cumple           | Superado  |
| C-P 006  | Buscar Factura por Número                | La factura buscada aparece correctamente o muestra mensaje si no existe.                                  | Cumple           | Superado  |
| C-P 007  | Descargar/Ver PDF                        | El PDF se genera correctamente y muestra la información completa.                                         | Cumple           | Superado  |
| C-P 008  | Generar Código BR                        | El código BR se genera y puede descargarse.                                                               | Cumple           | Superado  |
| C-P 009  | Generar Código QR                        | El código QR se genera, es legible y se puede descargar.                                                  | Cumple           | Superado  |
| C-P 010  | Registrar Nuevo Usuario                  | El usuario se registra correctamente y aparece en el listado.                                             | Cumple           | Superado  |
| C-P 011  | Registrar Nuevo Producto                 | El producto se registra correctamente y aparece en el inventario.                                         | Cumple           | Superado  |
| C-P 012  | Agregar Imagen al Carrusel               | La imagen se agrega correctamente y aparece en el inicio.                                                 | Cumple           | Superado  |
| C-P 013  | Visualizar Notificaciones                | Las notificaciones se muestran correctamente.                                                             | Cumple           | Superado  |
| C-P 014  | Ver Inventario                           | Se muestra la lista de productos correctamente.                                                           | Cumple           | Superado  |
| C-P 015  | Modificar Inventario                     | El inventario se puede modificar y los cambios se guardan.                                                | Cumple           | Superado  |
| C-P 016  | Agregar Producto al Inventario           | Se agrega el producto correctamente.                                                                      | Cumple           | Superado  |
| C-P 017  | Actualizar Producto del Inventario       | Los datos del producto se actualizan correctamente.                                                       | Cumple           | Superado  |
| C-P 018  | Eliminar Producto del Inventario         | El producto se elimina correctamente del inventario.                                                      | Cumple           | Superado  |
| C-P 019  | Ver usuarios en Perfil                   | El superadmin ve correctamente la lista de usuarios.                                                      | Cumple           | Superado  |
| C-P 020  | Editar Usuario                           | Los datos del usuario se actualizan correctamente.                                                        | Cumple           | Superado  |
| C-P 021  | Eliminar Usuario                         | El usuario se elimina correctamente.                                                                      | Cumple           | Superado  |
| C-P 022  | Enviar Mensaje en Contacto               | El mensaje se envía correctamente desde el formulario.                                                    | Cumple           | Superado  |
| C-P 023  | Cerrar Sesión                            | El sistema cierra sesión correctamente y redirige al login.                                               | Cumple           | Superado  |
| C-P 024  | Integración Producto–Factura             | Los productos se reflejan correctamente al agregarlos a una factura.                                      | Cumple           | Superado  |
| C-P 025  | Integración Cliente–Factura              | Los datos del cliente se vinculan correctamente con la factura.                                           | Cumple           | Superado  |
| C-P 026  | Usabilidad (Interfaz limpia)             | La interfaz es intuitiva y navegable.                                                                     | Cumple           | Superado  |
| C-P 027  | Usabilidad en diferentes navegadores     | El sistema funciona correctamente en los principales navegadores.                                         | Cumple           | Superado  |
