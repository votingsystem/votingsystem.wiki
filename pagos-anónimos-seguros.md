Este documento explica como realizar intercambios de **moneda electrónica (certificados-moneda)** de forma **segura** y **anónima**. Los protocolos de intercambio empleados están basados en estándares globálmente aceptados, lo que permite crear implementaciones capaces de entenderdese utilizando el framework más apropiado para cada situación

***

El principal problema del intercambio anónimo empleado simplemente la moneda serializada es que al terminar el intercambio tienes dos personas con la misma moneda y el **cobrador** nunca puede tener la seguridad de que el **pagador** no consume el dinero antes que él. Este método de intercambio sólo puede ser útil en escenarios **complétamente controlados**.

## caso: sitio-web/comercio/máquina-expendedora que solicita pago por producto 
_Condiciones previas:_ El usuario que desea comprar el producto debe estar autenticado en el sistema con su móvil.

**Secuencia de operaciones:**
- Una vez acordado el precio, el **cobrador** muestra en una pantalla con un código QR.
- El **pagador** lee el código QR con su dispositivo móvil, la aplicación extrae del código QR una URL a la que accederá enviando un hash (este hash permitirá identificar al **cobrador** en caso de conflicto) 
- [secuencia de operaciones una vez que el cobrador recibe el hash del pagador](#hashSended)
   
## caso: usuario que solicita pago a otro usuario
_Condiciones previas:_ Los dos usuarios tienen que estar autenticados en el sistema con su móvil (aunque los usuarios están autenticados el intercambio de datos entre ellos es absolutamente privado).

### El pagador tiene acceso visual la pantalla del cobrador
**Secuencia de operaciones:**
- El **cobrador** rellena el formulario que genera un código QR en la pantalla de su móvil
- Si **pagador** está conforme lee con su móvil el código QR y su aplicación envía un mensaje al **cobrador** con un hash (este hash permitirá identificar al **cobrador** en caso de conflicto)
- [secuencia de operaciones una vez que el cobrador recibe el hash del pagador](#hashSended)

### El pagador NO tiene acceso visual la pantalla del cobrador
**Secuencia de operaciones:**
- El **cobrador** envía un mensaje al **pagador**.
- Si **pagador** está conforme la aplicación manda un mensaje al **cobrador** con un hash (este hash permitirá identificar al **cobrador** en caso de conflicto)
- [secuencia de operaciones una vez que el cobrador recibe el hash del pagador](#hashSended)

## <a name="hashSended"></a> Secuencia de operaciones una vez que el cobrador recibe el hash del pagador
- El **cobrador** recibe el hash y lo emplea en la creación de una **solicitud de certificado-moneda** que envía firmada al **pagador**
- El **pagador** recibe con los datos del pago la **solicitud de certificado-moneda firmada por el cobrador**, si decide pagar utilizando el mecanismo complétamente anónimo, enviará esa solicitud (sin la firma del cobrador) al **servidor de certificados-moneda**.
- El **servidor de certificados-moneda** recibe la **solicitud de certificado-moneda** acompañada de los recibos firmados con los **certificados-moneda del pagador**, si todo es correcto firmará la solicitud y la enviará al **pagador**
- El **pagador** envía el **certificado-moneda firmado** por el **servidor de certificados-moneda** al **cobrador**.

**Notas**
- Una vez hecho el pago tanto la identidad del **cobrador** como como la del **pagador** permanecen anónimas.
- Al estar la **clave privada del certificado-moneda** sólo en manos del **cobrador** se evita el riesgo que se presenta en los intercambios de moneda serializada.
- En caso de conflicto el **pagador** podrá demostrar que realizó el pago al disponer de la **solicitud de certificado-moneda** firmada que identifica al **pagador** (y que nunca envía al servidor) junto al par hash/origen-hash con el que se generó la solicitud. 
- Una vez se haya realizado el pago, aunque el **pagador** no envíe el certificado-moneda al **cobrador**, el certificado-moneda siempre estará públicamente accesible en el **servidor de certificados-moneda** mediante el hash, con lo que  el cobrador nunca podrá alegar que no recibió el pago (la aplicación de pago incorporará mecanismos que harán las comprobaciones de forma transparente al usuario).
- El sistema es completamente auditable, con lo que queda demostrado que es **posible mover con todas las garantías dinero electrónico de forma anónima**. 

## Vota con tu monedero electrónico
Con los **certificados-moneda** es posible añadir a la moneda tradicional nuevas funcionalidades. Se pueden añadir **etiquetas** para que sólo puedan emplearse en servicios asociados a esas etiquetas y **fechas de caducidad** para que se consuman en los plazos que se estimen convenientes. Eso puede ayudar a convertir la economía en una ciencia de precisión milimétrica.
Ya sabes lo que tienes que pedir para que el dinero público se gaste en proyectos útiles.