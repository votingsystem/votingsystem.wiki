# Sistema de Votación

El **Sistema de Votación** permite convocar elecciones y recoger votos garantizando el anonimato de los usuarios. Hace posible el recuento de los resultados por terceros al facilitar el acceso a copias de respaldo que contienen los documentos generados en la votación. 

El procedimiento queda legitimado al recibir confirmaciones firmadas con [firmas electrónicas reconocidas](https://github.com/votingsystem/votingsystem/wiki/Firma-electr%C3%B3nica-reconocida) creadas con el [DNI electrónico](http://www.dnielectronico.es/) del usuario. 

Diagrama del sistema:
![Diagrama del Sistema de Votación](https://lh5.googleusercontent.com/-BXr_vOpVMUA/Tp_RRkpDuHI/AAAAAAAAAF0/0qkLYJ1s5zc/s786/SistemaVotacion.png)

## Garantías del sistema
Mas seguro que el voto tradicional o por correo (es más fácil alterar una urna o una saca que los recibos firmados electrónicamente) y ofrece al votante la posibilidad de comprobar con todas las garantías que su voto figura en el resultado (con el voto tradicional nunca puedes tener la certeza total de que tu voto ha sido contabilizado).

* Solicitudes de voto firmadas con el DNI electrónico que imposibilitan el voto duplicado
* Recibos de los votos firmados por el **Control de Acceso** y el **Centro de Control** publicados en tiempo real que garantizan que el voto ha sido contabilizado
* Votos firmados con **certificados anónimos** solicitados por el usuario
* Comunicaciones cifradas y firmadas que hacen imposible alterar el valor de las mismas 
* Mecanismos de **hash** y **certificados anónimos** que garantizan el anonimato del voto y que el voto está firmado con el **certificado anónimo** que el usuario solicitó.
* Interfaces REST que facilita auditorías externas en tiempo real con herramientas propias para poder detener o invalidar una votación en caso de irregularidades. 
* Protocolos abiertos y públicos que facilitan que el usuario elija el cliente de voto que más garantías le ofrezca.
* Implantación justificada simplemente por los ahorros que produciría.
* Uso completamente voluntario, si quieres no lo usas, ¿pero qué razones puede haber para impedir que otros que quieran usarlo lo hagan siendo como es una mejora en seguridad y un ahorro de tiempo y dinero?

## Actores del sistema
[Control de Acceso](https://github.com/votingsystem/votingsystem/tree/master/ControlCenter)

[Centro de Control](https://github.com/votingsystem/votingsystem/wiki/Centro-de-Control)