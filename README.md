# SISTEMA LIBRERIA/PAPELERIA

TABLA: usuarios

Login del sistema.

usuarios
- id
- username
- password_hash
- nombre
- activo
- created_at


TABLA: productos

Aquí van lápices, cuadernos, copias, impresiones, etc.

productos
- id
- nombre
- categoria
- precio_venta
- stock
- ubicacion
- estado
- created_at


TABLA: ventas

Registro de ventas.

ventas
- id
- fecha
- total
- metodo_pago


TABLA: detalle_venta

Detalle por producto.

detalle_venta
- id
- venta_id
- producto_id
- cantidad
- precio_unitario
- subtotal


TABLA: proveedores
proveedores
- id
- nombre
- telefono
- tipo


FLUJO DEL SISTEMA (MENTALIDAD CLARA)

*Login* 
*Validar usuario* 
*Dashboard simple* 
*Gestión de productos* 
*Registrar venta* 
*Actualizar stock automáticamente* 

Todo parte del login.
