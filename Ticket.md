Los **Tickets** consisten en un archivo en formato [S\MIME](http://en.wikipedia.org/wiki/S/MIME) firmado con un **certificado anónimo** que lleva incorporado un [sello de tiempo](http://es.wikipedia.org/wiki/Sellado_de_tiempo). Al ser el certificado de firma anónimo la **identidad del pagador es secreta**. 

El [sello de tiempo](http://es.wikipedia.org/wiki/Sellado_de_tiempo) sirve para que en caso de que aparezcan varios documentos firmados con el mismo certificado anónimo cuente sólo el que tiene el **sello de tiempo mas antiguo**. 

## Recibo de Ticket
EL **recibo de Ticket** consiste en un  archivo en formato [S\MIME](http://en.wikipedia.org/wiki/S/MIME) **multifirma** en el que figuran las firmas del **certificado anónimo** del Ticket y del **servidor emisor**.
El recibo sirve para que un usuario pueda comprobar que el destino de su dinero (Ticket) es el deseado y pueda rastrear donde acaba de verdad su dinero.