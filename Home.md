# Sistema de Votación

El **Sistema de Votación** permite convocar elecciones y recoger votos garantizando el anonimato de los usuarios. Hace posible el recuento de los resultados por terceros al facilitar el acceso a copias de respaldo que contienen los documentos generados en la votación. 

El procedimiento queda legitimado al recibir confirmaciones firmadas con [firmas electrónicas reconocidas](https://github.com/jgzornoza/SistemaVotacion/wiki/Firma-electr%C3%B3nica-reconocida) creadas con el [DNI electrónico](http://www.dnielectronico.es/) del usuario. 

Diagrama del sistema:
![Diagrama del Sistema de Votación](https://lh5.googleusercontent.com/-BXr_vOpVMUA/Tp_RRkpDuHI/AAAAAAAAAF0/0qkLYJ1s5zc/s786/SistemaVotacion.png)
	
[Aplicación prototipo](http://sistemavotacioncontrolacceso.cloudfoundry.com/)

## Garantías del sistema
Sistema mucho mas seguro que el voto por correo e incluso el voto tradicional (es más fácil cambiar una urna o una saca que los recibos firmados electrónicamente). 

* Al ir las solicitudesde voto  firmadas con el DNI electrónico, imposibilita el voto duplicado
* Al publicar en tiempo real recibos firmados del voto es posible garantizar que el voto ha sido contabilizado
* Al ir los votos firmados con **certificados anónimos** es imposible alterar el valor de los mismos
* Al ir las comunicaciones cifradas y firmadas es imposible alterar el valor de las mismas 
* Con los mecanismos de **hash** y **certificados anónimos** se garantiza el anonimato del voto y que el voto está firmado con el mismo **certificado anónimo** que el usuario solicitó.
* Facilita las auditorías externas en tiempo real con herramientas propias para detener o invalidar una votación en caso de irregularidades. 
* Protocolos abiertos y públicos que facilitan que el usuario elija el cliente de voto que más garantías le ofrezca.
* Implantación justificada simplemente por los ahorros que produciría.
* Uso completamente voluntario, si quieres no lo usas, ¿pero qué razones puede haber para impedir que otros que quieran usarlo lo hagan siendo como es un ahorro de tiempo y dinero?

## Actores del sistema
[Control de Acceso](https://github.com/jgzornoza/SistemaVotacion/wiki/Control-de-Acceso)

[Centro de Control](https://github.com/jgzornoza/SistemaVotacion/wiki/Centro-de-Control)