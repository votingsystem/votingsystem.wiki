Los **Tickets** consisten en un archivo en formato [S\MIME](http://en.wikipedia.org/wiki/S/MIME) firmado con un **certificado anónimo** que lleva incorporado un [sello de tiempo](http://es.wikipedia.org/wiki/Sellado_de_tiempo). Al ser el certificado de firma anónimo la **identidad del pagador es secreta**. 

El [sello de tiempo](http://es.wikipedia.org/wiki/Sellado_de_tiempo) sirve para que en caso de que aparezcan varios documentos firmados con el mismo certificado anónimo cuente sólo el que tiene el **sello de tiempo mas antiguo**. 

En el documento firmado que representa el **currency** figuran los siguientes datos:

          {
          "receptor":"Nombre del receptor del lote",
          "subject":"Asunto de la transacción",
          "IBAN":"Código IBAN asociado al receptor del lote",
          "currency":"Euro"
          "amount":"Valor del currency"
          }

## Recibo de Currency
EL **recibo de currency** consiste en un  archivo en formato [S\MIME](http://en.wikipedia.org/wiki/S/MIME) **multifirma** en el que figuran las firmas del **certificado anónimo** del currency y del **servidor emisor**.
El recibo sirve para que un usuario pueda comprobar que el destino de su dinero (currency) es el deseado y pueda rastrear donde acaba de verdad su dinero.