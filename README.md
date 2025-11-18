# Sistema de Pedidos para Cafetería Universitaria

## Descripción
Aplicación que permite a estudiantes ordenar comida y bebida desde su dispositivo para recogerla en la cafetería de la universidad.

## Objetivos
- Facilitar y agilizar el proceso de compra en la cafetería.
- Reducir filas y tiempos de espera.
- Mantener un historial de pedidos por usuario.

## Requerimientos (resumen)
### Funcionales
- Registro e inicio de sesión con correo institucional.
- Visualización de menú con precios y fotos.
- Agregar/quitar productos en el carrito.
- Envío de pedido y actualización del estado (pendiente, en preparación, listo).
- Historial de pedidos por usuario.
### No funcionales
- Disponibilidad mínima 95%.
- Tiempo de respuesta < 3s.
- Cifrado de datos y HTTPS.
- Soporte en móviles y escritorio.

## Tabla de Pruebas (resumen)
| Caso | Entrada | Resultado esperado |
|------|---------|--------------------|
| Registro | Correo institucional + contraseña | Registro exitoso |
| Agregar producto | Selección de producto | Producto aparece en carrito |
| Enviar pedido | Carrito con productos | Pedido enviado y estado "pendiente" |

## Mantenimiento propuesto
**Tipo:** Perfectivo  
**Acciones:** optimizar carga del menú, agregar pagos en línea y filtros (veganos, combos), mejorar UI del historial.

## Estructura del repositorio
