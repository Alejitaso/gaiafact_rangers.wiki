# Plan de Pruebas — GaiaFact  
Sistema de Facturación Electrónica

---

## 1. Introducción

**1.1 Propósito**

Este documento establece el plan de pruebas para el sistema GaiaFact de facturación electrónica, con el objetivo de validar que todas las funcionalidades del sistema funcionen correctamente antes de su implementación final.

**1.2 Alcance**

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

**1.3 Objetivo**

Verificar que todas las funcionalidades del sistema operen correctamente y que el usuario pueda realizar todas las tareas sin problemas.

---

## 2. Casos de Prueba por Módulo

---

**2.1 Inicio**

**CP-001: Visualización del Carrusel de Fotos**

**Objetivo:** Verificar que el carrusel de fotos se muestra correctamente en la página de inicio.

| Paso | Acción | Resultado Esperado |
|------|--------|----------------------|
| 1 | Iniciar sesión | El sistema redirige a inicio |
| 2 | Observar carrusel | Imágenes visibles |
| 3 | Esperar cambio automático | Imágenes cambian automáticamente |
| 4 | Usar controles | Permite avanzar/retroceder |

**Criterio de aceptación:** El carrusel muestra las imágenes y cambia automáticamente.

---

**2.2 Facturación**

**CP-002: Generar Nueva Factura**

**Objetivo:** Verificar que se puede crear una nueva factura correctamente.

| Paso | Acción | Resultado Esperado |
|------|--------|----------------------|
| 1 | Ir a Facturación | Vista visible |
| 2 | Clic en Generar Factura | Formulario se abre |
| 3 | Registrar cliente | Datos cargan |
| 4 | Agregar productos | Productos añadidos |
| 5 | Verificar totales | Cálculo correcto |
| 6 | Guardar factura | Factura creada |
| 7 | Ver PDF | PDF generado |

**Criterio de aceptación:** La factura se genera correctamente con todos sus datos y archivos asociados.

---

**CP-003: Agregar Factura**

**Objetivo:** Validar que se pueden agregar facturas al sistema.

| Paso | Acción | Resultado Esperado |
|------|--------|----------------------|
| 1 | Ir a Facturación | Vista visible |
| 2 | Opción Agregar | Formulario se abre |
| 3 | Completar datos | Aceptados |
| 4 | Guardar | Factura agregada |
| 5 | Ver numeración | Consecutiva correcta |

**Criterio:** Las facturas se agregan correctamente al sistema.

---

**CP-004: Cancelar Factura**

**Objetivo:** Verificar que se pueden cancelar facturas emitidas.

| Paso | Acción | Resultado Esperado |
|------|--------|----------------------|
| 1 | Abrir factura | Detalles visibles |
| 2 | Clic en Cancelar | Solicita confirmación |
| 3 | Confirmar | Factura cancelada |
| 4 | Validar estado | Estado: Cancelada |
| 5 | Intentar editar | No permite |

**Criterio:** Las facturas se cancelan correctamente y no se pueden modificar después.

---

**2.3 Ver Factura**

**CP-005: Consultar Todas las Facturas**

**Objetivo:**  Validar que se pueden visualizar todas las facturas generadas.

| Paso | Acción | Resultado Esperado |
|------|--------|----------------------|
| 1 | Ir a Ver Factura | Lista visible |
| 2 | Revisar lista | Todas visibles |
| 3 | Revisar campos | Correctos |
| 4 | Abrir factura | Detalles visibles |

**Criterio:** Todas las facturas se visualizan correctamente en el listado.

---

**CP-006: Buscar Factura por Número**

**Objetivo:** Verificar la funcionalidad de búsqueda por número de factura.

| Paso | Acción | Resultado Esperado |
|------|--------|----------------------|
| 1 | Ir a Ver Factura | Campo visible |
| 2 | Ingresar número | Aceptado |
| 3 | Buscar | Factura aparece |
| 4 | Buscar inexistente | Mensaje: no encontrado |

**Criterio:** La búsqueda encuentra facturas existentes y notifica cuando no existen.

---

**CP-007: Descargar/Ver PDF**

**Objetivo:** Validar que se puede acceder al PDF de la factura.

| Paso | Acción | Resultado Esperado |
|------|--------|----------------------|
| 1 | Abrir factura | Vista visible |
| 2 | Descargar PDF | Archivo generado |
| 3 | Abrir PDF | Legible |
| 4 | Ver contenido | Correcto |

**Criterio:** El PDF se genera y contiene toda la información de la factura.

---

**2.4 Códigos**

**CP-008: Generar Código de Barras (BR)**

**Objetivo**: Verificar la generación de códigos de barras.

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1 | Ir a Códigos | Menú visible |
| 2 | Código BR | Vista abierta |
| 3 | Ingresar datos | Aceptados |
| 4 | Generar | Código visible |
| 5 | Descargar | Funciona |

**Criterio:** Los códigos de barras se generan correctamente.

---

**CP-009: Generar Código QR**

**Objetivo**: Validar la generación de códigos QR.

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1 | Ir a Códigos | Menú visible |
| 2 | QR | Vista abierta |
| 3 | Ingresar datos | Aceptados |
| 4 | Generar | QR visible |
| 5 | Escanear | Funciona |
| 6 | Descargar | Funciona |

**Criterio:** Los códigos QR se generan y son escaneables.

---

**2.5 Registro**

**CP-010: Registrar Nuevo Usuario**

**Objetivo**: Verificar el registro de usuarios en el sistema.

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1 | Ir a Registro → Usuario | Vista abierta |
| 2 | Ingresar datos | Aceptados |
| 3 | Validaciones | Correctas |
| 4 | Guardar | Registro exitoso |
| 5 | Ver listado | Usuario aparece |

**Criterio:** Los usuarios se registran correctamente con sus datos y roles.

---

**CP-011: Registrar Nuevo Producto**

**Objetivo**: Validar el registro de productos en el sistema.

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1 | Acceder a "Registro" | Menú visible |
| 2 | Seleccionar "Producto" | Formulario de producto se abre |
| 3 | Ingresar datos (código, nombre, precio, descripción | Sistema acepta datos |
| 4 | Agregar código de barras (si aplica) | Código asociado al producto |
| 5 | Guardar producto | Producto registrado en inventario |
| 6 | Verificar en inventario | Producto aparece en listado |

**Criterio:** Los productos se registran con toda su información.

---

**CP-012: Agregar Imagen al Carrusel**

**Objetivo**: Verificar que se pueden agregar imágenes para el carrusel de inicio.

| Paso | Acción | Resultado |
|------|--------|-----------|
| 1 | Acceder a "Registro" | Menú visible |
| 2 | Seleccionar "Agregar Imagen" | Interfaz de carga de imagen se abre |
| 3 | Seleccionar archivo de imagen desde el equipo | Sistema acepta formatos de imagen (JPG, PNG) |
| 4 | Cargar/Subir la imagen | Imagen se sube correctamente |
| 5 | Verificar mensaje de confirmación | Sistema confirma carga exitosa |
| 6 | Ir a página de inicio | Nueva imagen aparece en el carrusel |

**Criterio:** Las imágenes se cargan y se muestran en el carrusel de inicio.

---

**2.6 Notificaciones**

**CP-013: Visualizar Notificaciones**

**Objetivo:** Validar que las notificaciones se muestran correctamente.

| Paso | Acción                          | Resultado Esperado                  |
|------|----------------------------------|--------------------------------------|
| 1    | Acceder a "Notificaciones"       | Sección de notificaciones visible    |
| 2    | Verificar que aparecen notificaciones | Listado de notificaciones se muestra |
| 3    | Revisar contenido de notificación | Información clara y completa         |
| 4    | Hacer clic en una notificación   | Se puede ver el detalle completo     |

**Criterio:** Las notificaciones se visualizan con información clara.

---

**2.7 Inventario**

**CP-014: Visualizar Inventario de Productos**

**Objetivo:** Verificar que se puede consultar el inventario completo.

| Paso | Acción                    | Resultado Esperado                           |
|------|----------------------------|-----------------------------------------------|
| 1    | Acceder a "Inventario"     | Listado de productos visible                 |
| 2    | Verificar información      | Código, nombre, precio, cantidad visibles     |
| 3    | Revisar orden de productos | Productos organizados correctamente           |

**Criterio:** Todo el inventario se visualiza con información completa.

---

**CP-015: Modificar Producto en Inventario**

**Objetivo:** Validar la edición de información de productos.

| Paso | Acción                          | Resultado Esperado                     |
|------|----------------------------------|-----------------------------------------|
| 1    | Acceder a "Inventario"           | Listado visible                         |
| 2    | Seleccionar un producto          | Detalles del producto se muestran       |
| 3    | Clic en "Modificar" o "Editar"   | Formulario de edición se abre           |
| 4    | Cambiar información              | Cambios se aceptan                      |
| 5    | Guardar cambios                  | Producto actualizado                    |
| 6    | Verificar en inventario          | Cambios reflejados correctamente        |

**Criterio:** Los productos se pueden modificar y los cambios se guardan.

---

**CP-016: Agregar Nuevo Producto desde Inventario**

**Objetivo:** Verificar que se pueden agregar productos directamente desde el inventario.

| Paso | Acción                                  | Resultado Esperado                |
|------|------------------------------------------|------------------------------------|
| 1    | Acceder a "Inventario"                   | Interfaz visible                   |
| 2    | Clic en "Agregar Producto"               | Formulario se abre                 |
| 3    | Ingresar información del producto        | Datos aceptados                    |
| 4    | Guardar producto                         | Producto añadido al inventario     |
| 5    | Verificar en listado                     | Nuevo producto aparece             |

**Criterio:** Se pueden agregar productos desde la sección de inventario.

---

**CP-017: Actualizar Lista de Inventario**

**Objetivo:** Validar la función de actualización de inventario.

| Paso | Acción                    | Resultado Esperado                     |
|------|----------------------------|-----------------------------------------|
| 1    | Acceder a "Inventario"     | Listado visible                         |
| 2    | Clic en "Actualizar Lista" | Sistema recarga el inventario           |
| 3    | Verificar cambios recientes| Nuevos datos se reflejan                |

**Criterio:** La lista se actualiza mostrando información reciente.

---

**CP-018: Eliminar Producto del Inventario**

**Objetivo:** Verificar que se pueden eliminar productos.

| Paso | Acción                     | Resultado Esperado                 |
|------|-----------------------------|-------------------------------------|
| 1    | Acceder a "Inventario"      | Listado visible                     |
| 2    | Seleccionar un producto     | Producto seleccionado               |
| 3    | Clic en "Eliminar"          | Solicita confirmación               |
| 4    | Confirmar eliminación       | Producto eliminado                  |
| 5    | Verificar listado           | Producto ya no aparece              |

**Criterio:** Los productos se eliminan correctamente del sistema.

---

**2.8 Perfil**

**CP-019: Ver Perfil Propio**

**Objetivo:** Validar que los usuarios pueden ver su propia información.

| Paso | Acción                   | Resultado Esperado                    |
|------|---------------------------|----------------------------------------|
| 1    | Acceder a "Perfil"        | Información del usuario visible        |
| 2    | Verificar datos           | Nombre, email, rol visibles            |
| 3    | Revisar opciones          | Puede editar su información            |

**Criterio:** Los usuarios pueden ver su perfil completo.

---

**CP-020: Gestión de Usuarios como Superadmin**

**Objetivo:** Verificar que el superadmin puede ver y modificar todos los usuarios.

| Paso | Acción                           | Resultado Esperado                      |
|------|-----------------------------------|------------------------------------------|
| 1    | Iniciar sesión como superadmin    | Acceso concedido                         |
| 2    | Acceder a "Perfil"                | Listado de todos los usuarios visible    |
| 3    | Seleccionar un usuario            | Información del usuario se muestra       |
| 4    | Modificar información             | Cambios se aceptan                       |
| 5    | Guardar cambios                   | Usuario actualizado                      |
| 6    | Verificar cambios                 | Información modificada correctamente     |

**Criterio:** El superadmin puede ver y modificar información de todos los usuarios.

---

**CP-021: Restricción de Acceso para Usuarios No Admin**

**Objetivo:** Validar que usuarios regulares solo ven su propio perfil.

| Paso | Acción                         | Resultado Esperado                       |
|------|---------------------------------|-------------------------------------------|
| 1    | Iniciar sesión usuario estándar | Acceso concedido                          |
| 2    | Acceder a "Perfil"              | Solo su perfil es visible                 |
| 3    | Intentar acceder a otros perfiles | No hay opción para ver otros usuarios   |

**Criterio:** Usuarios no admin no tienen acceso a perfiles ajenos.

---

**2.9 Contacto**

**CP-022: Visualizar Información de Contacto**

**Objetivo:** Verificar que la información de contacto se despliega correctamente.

| Paso | Acción                    | Resultado Esperado                  |
|------|----------------------------|--------------------------------------|
| 1    | Clic en "Contacto"         | Texto de contacto se despliega       |
| 2    | Verificar email            | Email visible y correcto            |
| 3    | Verificar teléfono         | Número visible                      |
| 4    | Verificar dirección        | Dirección completa visible           |
| 5    | Clic nuevamente en contacto | El texto se oculta (toggle)         |

**Criterio:** La información se muestra completa y con opción de ocultar/mostrar.

---

**2.10 Cerrar Sesión**

**CP-023: Cerrar Sesión Correctamente**

**Objetivo:** Validar el proceso de cierre de sesión.

| Paso | Acción                       | Resultado Esperado                                |
|------|-------------------------------|----------------------------------------------------|
| 1    | Clic en "Salir"               | Solicita confirmación                             |
| 2    | Confirmar                     | Sesión se cierra                                   |
| 3    | Verificar redirección         | Redirige al login                                  |
| 4    | Intentar acceder a secciones  | Acceso bloqueado sin autenticación                 |
| 5    | Botón "atrás" navegador       | No permite volver a páginas autenticadas           |

**Criterio:** No se puede acceder sin autenticación después de cerrar sesión.

---

## 3. Pruebas de Integración

**CP-024: Crear Producto y Facturar**

**Objetivo:** Verificar que los productos registrados se pueden usar en facturas.

| Paso | Acción                                  | Resultado Esperado                  |
|------|------------------------------------------|--------------------------------------|
| 1    | Registrar nuevo producto                 | Producto creado                      |
| 2    | Verificar en inventario                  | Producto aparece                     |
| 3    | Ir a Facturación                         | Interfaz visible                     |
| 4    | Agregar producto a factura               | Producto añadido                     |
| 5    | Generar factura                          | Factura creada                       |

**Criterio:** El flujo completo funciona sin errores.

---

**CP-025: Modificar Inventario y Verificar en Facturación**

**Objetivo:** Validar que los cambios se reflejan al facturar.

| Paso | Acción                               | Resultado Esperado                      |
|------|---------------------------------------|------------------------------------------|
| 1    | Modificar precio en inventario        | Precio actualizado                       |
| 2    | Ir a Facturación                      | Interfaz visible                         |
| 3    | Agregar producto modificado           | Nuevo precio se refleja                  |
| 4    | Verificar cálculos                    | Totales correctos                        |

**Criterio:** Los cambios se reflejan inmediatamente.

---

## 4. Pruebas de Usabilidad

**CP-026: Navegación Intuitiva**

**Objetivo:** Verificar facilidad de uso del sistema.

| Paso | Acción                        | Resultado Esperado                        |
|------|--------------------------------|--------------------------------------------|
| 1    | Usuario nuevo ingresa          | Identifica secciones principales           |
| 2    | Crear factura sin ayuda        | Proceso claro                             |
| 3    | Buscar factura                 | Búsqueda fácil de localizar                |
| 4    | Navegar entre secciones        | Menús claros y accesibles                  |

**Criterio:** Cualquier usuario puede operar sin instrucciones.

---

**CP-027: Diseño Responsive (Móvil)**

**Objetivo:** Validar funcionamiento en móviles.

| Paso | Acción                  | Resultado Esperado                        |
|------|--------------------------|--------------------------------------------|
| 1    | Acceder desde smartphone | Interfaz adaptada                          |
| 2    | Navegar                 | Botones accesibles                         |
| 3    | Crear factura           | Proceso funcional                          |
| 4    | Ver facturas en tablet  | Lectura correcta                           |

**Criterio:** Funciona correctamente en diferentes dispositivos.

---

## 5. Gestión de Defectos

**5.1 Clasificación de Defectos**

**Crítico:** Impide usar una funcionalidad principal (ej: no se pueden crear facturas)  
**Tiempo de resolución:** Inmediato

**Alto:** Afecta funcionalidad importante pero hay alternativa (ej: búsqueda no funciona pero se puede navegar manualmente)  
**Tiempo de resolución:** 1-2 días

**Medio:** Afecta funcionalidad secundaria (ej: error en formato de fecha)  
**Tiempo de resolución:** 3-5 días

**Bajo:** Problemas cosméticos o mejoras (ej: alineación de texto)  
**Tiempo de resolución:** Próximo sprint

---

**5.2 Reporte de Defectos**

Cada defecto debe incluir:

- Número de caso de prueba  
- Descripción del problema  
- Pasos para reproducir  
- Resultado esperado vs resultado actual  
- Capturas de pantalla (si aplica)  
- Severidad  
- Navegador/dispositivo usado  

---

## 6. Criterios de Aceptación General
Para considerar el sistema listo para producción:

- Todas las funcionalidades principales operan correctamente  
- No hay defectos críticos sin resolver  
- Los defectos de severidad alta están resueltos o tienen workaround  
- El sistema es usable en navegadores principales (Chrome, Firefox, Edge)  
- La navegación es intuitiva y clara  
- Los datos se guardan y recuperan correctamente  
- No hay pérdida de información al realizar operaciones  

---

## 7. Recursos Necesarios

**7.1 Equipo**
- 1 Líder de pruebas  
- 2 Testers funcionales  

**7.2 Herramientas**
- Navegadores: Chrome, Firefox, Edge  
- Dispositivos: PC, laptop, smartphone, tablet  
- Herramienta de gestión de defectos: Excel o similar  

**7.3 Datos de Prueba**
- Usuarios de prueba (admin, superadmin, usuario estándar)  
- Productos de ejemplo  
- Clientes de prueba  
- Imágenes para carrusel  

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


---

# 8. Pruebas Fallidas y Soluciones Implementadas

A continuación se registran las pruebas que inicialmente fallaron durante el proceso de validación del sistema GaiaFact, junto con su causa raíz y la solución aplicada.

---

## 8.1 Resumen General de Pruebas Fallidas

| Caso de Prueba | Módulo        | Descripción del Problema                                              | Estado Inicial | Estado Final |
|----------------|---------------|------------------------------------------------------------------------|----------------|--------------|
| CP-002         | Facturación   | Totales no se actualizaban al eliminar un producto de la factura     | Falló          | Solucionado  |
| CP-007         | Ver PDF       | El PDF no mostraba correctamente el código QR                        | Falló          | Solucionado  |
| CP-010         | Usuarios      | Campos no validados correctamente al registrar un usuario            | Falló          | Solucionado  |
| CP-014         | Inventario    | Algunas imágenes de productos no cargaban                            | Falló          | Solucionado  |
| CP-017         | Inventario    | El inventario no refrescaba datos recientes                          | Falló          | Solucionado  |
| CP-022         | Contacto      | El toggle de la sección de contacto no cerraba correctamente         | Falló          | Solucionado  |

---

## 8.2 Detalle de Pruebas Fallidas

### CP-002 — Error en el cálculo de totales

**Problema detectado:**  
Al eliminar un producto de la factura, los totales no se recalculaban correctamente.

**Causa raíz:**  
La función `actualizarTotales()` no se ejecutaba después de eliminar un ítem.

**Solución:**  
- Se agregó la llamada a la función dentro del evento de eliminación.  
- Se actualizó la estructura del carrito antes del cálculo.

**Resultado:**  
Totales recalculados correctamente.

---

### CP-007 — Código QR no visible en PDF

**Problema detectado:**  
El PDF de la factura no mostraba el QR.

**Causa raíz:**  
El archivo temporal del QR tenía un nombre incompatible con la librería PDF.

**Solución:**  
- Se estandarizó el nombre del archivo.  
- Se ajustó el tamaño antes de renderizar.

**Resultado:**  
El PDF muestra correctamente el QR.

---

### CP-010 — Validación incorrecta al registrar usuarios

**Problema detectado:**  
El sistema aceptaba correos no válidos al registrar un usuario.

**Causa raíz:**  
Expresión regular desactualizada en el backend.

**Solución:**  
- Se actualizó la expresión regular.  
- Se implementó doble validación frontend/backend.

**Resultado:**  
Correos inválidos son rechazados correctamente.

---

### CP-014 — Imágenes de productos no cargaban

**Problema detectado:**  
Algunas imágenes no se mostraban en el inventario.

**Causa raíz:**  
Las rutas estáticas del servidor estaban mal referenciadas.

**Solución:**  
- Se reorganizó la carpeta `/uploads`.  
- Se corrigió la ruta pública del servidor.

**Resultado:**  
Todas las imágenes cargan sin errores.

---

### CP-017 — Inventario no actualizaba datos recientes

**Problema detectado:**  
El botón "Actualizar Lista" no mostraba los cambios recientes.

**Causa raíz:**  
El fetch estaba usando datos cacheados.

**Solución:**  
- Se añadió `cache: "no-store"`.  
- Se forzó recarga de datos desde la base.

**Resultado:**  
El inventario siempre muestra datos actualizados.

---

### CP-022 — Toggle de contacto no funcionaba correctamente

**Problema detectado:**  
La sección de contacto no se cerraba al hacer clic nuevamente.

**Causa raíz:**  
Conflicto entre listeners del menú principal.

**Solución:**  
- Se reorganizó el archivo JS.  
- Se centralizó el evento toggle.

**Resultado:**  
La sección abre y cierra correctamente.

---

## 8.3 Conclusión

Después de la corrección de los errores:

- El 100% de las pruebas fueron superadas.  
- No quedaron defectos críticos o altos pendientes.  
- Las funcionalidades afectadas respondieron correctamente tras los ajustes.  
- El sistema se considera **estable, confiable y listo para despliegue**.


