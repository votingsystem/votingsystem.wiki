## Verificación con OpenSSL
[Verificación de archivos S/MIME con OpenSSL](http://www.openssl.org/docs/apps/smime.html)

Para verificar un archivo S/MIME con un único firmante:

    openssl smime -verify -CAfile cadenaCert.pem -in archivoFirmado -signer certFirmante.pem -out textoFirmado.txt

Para verificar un archivo S/MIME firmado con el DNIe:

    openssl smime -verify -CAfile ac_raiz_dnie.pem -in archivoFirmado -signer certFirmante.pem -out textoFirmado.txt

Donde:

* **archivoFirmado** es el archivo firmado que se desea verificar.
* [ac_raiz_dnie.pem](https://github.com/downloads/jgzornoza/SistemaVotacionClientePublicacion/ac_raiz_dnie.pem) es el certificado raíz del DNI

## Verificación con Thunderbird
Una forma de verificar si la firma del mensaje es correcta consiste en abrir el archivo con el cliente de correo [Thunderbird](http://www.mozillamessaging.com/es-ES/thunderbird/ ). 

Para que [Thunderbird](http://www.mozillamessaging.com/es-ES/thunderbird/ ) pueda verificar la firma deberá tener en su lista de [Autoridades Certificadoras](http://es.wikipedia.org/wiki/Autoridad_de_certificaci%C3%B3n ) de confianza el [Certificado Raíz del DNIe](http://sistemavotacioncontrolacceso.cloudfoundry.com/certificado/raizDNIe)

Para importar el [Certificado Raíz del DNIe](http://sistemavotacioncontrolacceso.cloudfoundry.com/certificado/raizDNIe) en [Thunderbird](http://www.mozillamessaging.com/es-ES/thunderbird/ ) hay que acceder a:

 **Herramientas -> Opciones -> Avanzado -> Certificados -> Ver Certificados -> Importar**
