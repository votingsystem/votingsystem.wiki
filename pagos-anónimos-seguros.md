Este documento explica como realizar intercambios de **moneda electrónica** 
de forma **segura** y **anónima**.

Con la **moneda electrónica (certificados-moneda)** es posible añadir a la moneda tradicional 
nuevas funcionalidades. Se pueden añadir **etiquetas** para que sólo puedan
 emplearse en servicios asociados a esas etiquetas y **fechas de caducidad** 
 para que se consuman en plazos controlados. Eso puede 
 ayudar a convertir la economía en una ciencia de precisión milimétrica.

***

El principal problema del intercambio anónimo usando moneda serializada 
es que al final tienes dos personas con la misma moneda y el **cobrador** 
nunca puede estar seguro de que el **pagador** no consume antes esa moneda
(el manejo de moneda serializada sólo puede ser útil en escenarios **complétamente controlados**).

### caso: sitio-web/comercio/máquina-expendedora que solicita pago por producto 

**Secuencia de operaciones:**
- Una vez acordado el precio, el **cobrador** muestra en una pantalla con un código QR.
- El **pagador** lee el código QR con su dispositivo móvil, la aplicación extrae 
del código QR los datos de conexión con el pagador y le envía un hash (
en caso de conflicto este hash permitirá al **pagador** demostrar que ha hecho el pago) 
- [secuencia de operaciones una vez que el cobrador recibe el hash del pagador](#secuencia-de-operaciones-una-vez-que-el-cobrador-recibe-el-hash-del-pagador)
   
### caso: usuario que solicita pago a otro usuario

#### El pagador tiene acceso visual la pantalla del cobrador
**Secuencia de operaciones:**
- El **cobrador** rellena el formulario que genera un código QR en la 
pantalla de su móvil
- Si **pagador** está conforme lee con su móvil el código QR y su aplicación 
envía un mensaje al **cobrador** con un hash (en caso de conflicto este 
hash permitirá al **pagador** demostrar que ha hecho el pago)
- [secuencia de operaciones una vez que el cobrador recibe el hash del pagador](#secuencia-de-operaciones-una-vez-que-el-cobrador-recibe-el-hash-del-pagador)

#### El pagador NO tiene acceso visual la pantalla del cobrador
**Secuencia de operaciones:**
- El **cobrador** envía un mensaje al **pagador**.
- Si **pagador** está conforme la aplicación manda un mensaje al **cobrador** 
con un hash (en caso de conflicto este hash permitirá al **pagador** 
demostrar que ha hecho el pago
- [secuencia de operaciones una vez que el cobrador recibe el hash del pagador](#secuencia-de-operaciones-una-vez-que-el-cobrador-recibe-el-hash-del-pagador)

### Secuencia de operaciones una vez que el cobrador recibe el hash del pagador
- El **cobrador** recibe el hash y lo emplea en la creación de una **solicitud de certificado-moneda** 
que envía firmada al **pagador**.
- El **pagador** recibe con los datos del pago la **solicitud de certificado-moneda firmada por el cobrador**, 
si decide pagar utilizando el mecanismo complétamente anónimo, enviará esa 
solicitud (sin la firma del cobrador) al **servidor de certificados-moneda**.
- El **servidor de certificados-moneda** recibe la **solicitud de certificado-moneda** 
acompañada de los recibos firmados con los **certificados-moneda del pagador**, 
si todo es correcto firmará la solicitud y la enviará al **pagador**
- El **pagador** envía el **certificado-moneda firmado** al **cobrador**.

**Notas**
- Una vez hecho el pago tanto la identidad del **cobrador** como como la 
del **pagador** permanecen anónimas.
- Al estar la **clave privada del certificado-moneda** sólo en manos del **cobrador** 
el pagador no puede consumir esa moneda, se evita el riesgo que se presenta 
en los intercambios de moneda serializada.
- En caso de conflicto el **pagador** podrá demostrar que realizó el pago 
al disponer de la **solicitud de certificado-moneda** firmada por el 
**cobrador** (y que nunca envía al servidor) junto al par hash/origen-hash 
con el que se generó la solicitud. 
- Una vez se haya realizado el pago, aunque el **pagador** no envíe el 
certificado-moneda al **cobrador**, el certificado-moneda siempre estará 
públicamente accesible en el **servidor de certificados-moneda**, el cobrador 
nunca podrá alegar que no recibió el pago (la aplicación de pago incorpora 
mecanismos que harán las comprobaciones de forma transparente al usuario).