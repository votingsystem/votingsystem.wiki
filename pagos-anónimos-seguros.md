Este documento explica como realizar intercambios de moneda seguros mediante monedas electrónicas  garantizando el anonimato. Los protocolos de intercambio empleados están basados en estándares globálmente aceptados.

***

El principal problema del intercambio anónimo empleado simplemente la moneda serializada es que al terminar el intercambio tienes dos personas con la misma moneda y el receptor nunca puede tener la seguridad de que el pagador no consume el dinero antes que él. Este método de intercambio no debe usarse.

# caso: sitio-web/comercio/máquina-expendedora que solicita pago por producto 
_Condiciones previas:_ El usuario que desea comprar el producto debe estar autenticado en el sistema con su móvil.

**Secuencia de operaciones:**
- Una vez acordado el precio, el punto de venta muestra en una pantalla con un código QR.
- El usuario lee el código QR con su dispositivo móvil, la aplicación extrae del código QR una URL a la que accederá enviando un hash (este hash permitirá identificar al pagador en caso de conflicto) 

...

# caso: usuario que solicita pago a otro usuario
_Condiciones previas:_ Los dos usuarios tienen que estar autenticados en el sistema con su móvil (aunque los usuarios están autenticados el intercambio de datos entre ellos es absolutamente privado).

## El pagador tiene acceso visual la pantalla del receptor
**Secuencia de operaciones:**
- El usuario receptor rellena el formulario que genera un código QR en la pantalla de su móvil
- Si el usuario que debe realizar el pago está conforme lee con su móvil el código QR y su aplicación envía un mensaje al receptor con un hash (este hash permitirá identificar al pagador en caso de conflicto)

...

## El pagador NO tiene acceso visual la pantalla del receptor
**Secuencia de operaciones:**
- El usuario que quiere solicitar dinero envía un mensaje al usuario que debe realizar el pago.
- Si el usuario que debe realizar el pago está conforme la aplicación manda un mensaje al receptor con un hash (este hash permitirá identificar al pagador en caso de conflicto)