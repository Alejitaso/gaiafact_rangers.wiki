# HU001 Recuperación de contraseña
|| | |
|--------|------|---------|
|**Número: 1**| **Usuario:** |Todos los usuarios |
| **Nombre de historia:** | Recuperar contraseña |
| **Prioridad en negocio:** | alta | **Riesgo en desarrollo:**  Baja|
| **Puntos estimados:** | 3| **Iteración asignada:** Fase 2| 
| **Programador responsable:** | Lisseth Soto |
| **Descripción:** | Los usuarios podrán restablecer su contraseña <br> mediante un enlace enviado a su correo electrónico <br> registrado, para asegurar su acceso seguro al sistema|
| **Validación:** | Al solicitar la recuperación,  el sistema envía un correo<br> con un enlace válido para que el usuario pueda restablecer <br>su contraseña exitosamente |



# HU002 Iniciar sesión
|| | |
|--------|------|---------|
|**Número: 2**| **Usuario:** |Todos los usuarios |
| **Nombre de historia:** | Iniciar sesión|
| **Prioridad en negocio:** | alta | **Riesgo en desarrollo:**  Media|
| **Puntos estimados:** | 5 | **Iteración asignada:** Fase 2| 
| **Programador responsable:** | Lisseth Soto |
| **Descripción:** | Los usuarios podrán iniciar sesión  proporcionando <br>  su correo electrónico y su contraseña vigente <br> (temporal o restablecida), con el fin de acceder a las <br>  funcionalidades del sistema de manera segura.|
| **Validación:** |todos los usuarios registrados pueden ingresar con <br> su correo electrónico y contraseña|

# HU003 Crear factura
|| | |
|--------|------|---------|
|**Número: 3**| **Usuario:** |Super administradores <br> administradores , Usuario |
| **Nombre de historia:** |Crear o generar factura |
| **Prioridad en negocio:** | Alta| **Riesgo en desarrollo:** Alta  |
| **Puntos estimados:** | 8 | **Iteración asignada:** Fase 2| 
| **Programador responsable:** | Alejandro Alzate  |
| **Descripción:** | El usuario autorizado podrá crear una nueva factura  seleccionando <br> el cliente, agregando los productos y generando el  documento<br> de facturación electrónica en el sistema. |
| **Validación:** |El sistema permite crear la factura con cliente y productos  |



# HU004 Ver lista de facturas
|| | |
|--------|------|---------|
|**Número:**| **Usuario:** |Todos los usuarios|
| **Nombre de historia:** |visualiza facturas|
| **Prioridad en negocio:** | alta| **Riesgo en desarrollo:** Baja  |
| **Puntos estimados:** | 3 | **Iteración asignada:** Fase 2| 
| **Programador responsable:** | Yeraldine Monroy  |
| **Descripción:** |El cliente podrá visualizar en el sistema la lista de <br> todas sus facturas generadas, con el <br>fin de revisar su historial de compras. |
| **Validación:** |- El sistema muestra únicamente las facturas asociadas al cliente que inició sesión.<br>- Los Administradores, Super Administradores y Usuario pueden visualizar todas <br> las facturas registradas en el sistema.|



# HU005 Registro de usuarios 
|| | |
|--------|------|---------|
|**Número:**| **Usuario:** |Super Administrador ,Administrador , Usuario|
| **Nombre de historia:** | Administrador registrando usuarios|
| **Prioridad en negocio:** | Alta | **Riesgo en desarrollo:** Media |
| **Puntos estimados:** | 5 | **Iteración asignada:** Fase 2| 
| **Programador responsable:** | Yeraldine Monroy |
| **Descripción:** | El sistema debe permitir que los diferentes tipos de usuario <br> registren nuevos usuarios según los permisos asignados. |
| **Validación:** |El Super Administrador puede registrar cualquier tipo  de usuario. El Administrador <br> puede registrar solo usuarios tipo Cliente y Usuario. Él Usuario únicamente <br> puede registrar usuarios tipo Cliente|


# HU006 Registro de producto
|| | |
|--------|------|---------|
|**Número:**| **Usuario:** |Super administrador , Administrador , Usuario |
| **Nombre de historia:** |Registrar nuevo producto |
| **Prioridad en negocio:** |Alta | **Riesgo en desarrollo:** Medio |
| **Puntos estimados:** | 5 | **Iteración asignada:** Fase 2| 
| **Programador responsable:** |Miguel Ángel Cardona  |
| **Descripción:** | El sistema debe permitir registrar nuevos productos en el inventario. Los usuarios autorizados <br> podrán ingresar datos como nombre del  producto, categoría, cantidad, precio y descripción  para que el producto quede disponible en el sistema. |
| **Validación:** |- El Super Administrador, Administrador y Usuario pueden registrar nuevos productos.<br>- El sistema valida que todos los campos obligatorios estén completos antes de permitir el registro.<br>- El sistema confirma el registro exitoso mostrando el producto en la lista de inventario.|

# HU007 Enviar factura al correo
|| | |
|--------|------|---------|
|**Número:**| **Usuario:** | Todos los usuarios|
| **Nombre de historia:** | enviar factura al correo|
| **Prioridad en negocio:**| Alta| **Riesgo en desarrollo:** Alta|
| **Puntos estimados:** | 8 | **Iteración asignada:** Fase 2 | 
| **Programador responsable:** |Valentina Tapasco |
| **Descripción:** | El sistema permitirá a los usuarios enviar una copia de la factura  seleccionada directamente a su <br>correo electrónico registrado. La funcionalidad permitirá consultar el número de factura y reenviarla de forma rápida y segura.|
| **Validación:** |- Todos los usuarios pueden enviar facturas al correo, pero únicamente al correo con <br> el que fue registrada la factura.<br>- Los clientes solo pueden enviar sus propias facturas.<br>- Administradores, Super Administradores y Usuarios pueden enviar todas las facturas, <br>siempre al correo asociado a cada factura.<br>- El sistema confirma el envío exitoso de la factura.|

# HU008 generar códigos de barras
|| | |
|--------|------|---------|
|**Número:**| **Usuario:** |Super administrador , Administrador , Usuario |
| **Nombre de historia:** | generar códigos de barras|
| **Prioridad en negocio:**|alta| **Riesgo en desarrollo:** medio|
| **Puntos estimados:** | 5| **Iteración asignada:** Fase 2 | 
| **Programador responsable:** |Alejandro Alzate|
| **Descripción:** | El usuario autorizado podrá generar el código de barras de un producto o varios registrados <br>  en el sistema, con el fin de descargarlo o imprimirlo para su uso en la tienda. |
| **Validación:** |El sistema genera el código de barras correspondiente al producto <br>  seleccionado y permite descargarlo o imprimirlo correctamente. |