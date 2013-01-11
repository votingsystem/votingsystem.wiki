## Obtener Almacén de Claves usando OpenSSL.
Para poder firmar [Recibos](https://github.com/jgzornoza/SistemaVotacionClientePublicacion/wiki/Recibo-de-Voto) la aplicación necesita un [Almacén de Claves JKS](http://en.wikipedia.org/wiki/Keystore) protegido con la misma contraseña utilizada en la generación de [CSR (Certificate Signing Request)](http://en.wikipedia.org/wiki/Certificate_signing_request) del certificado empleado para la firma, está hecho así para no tener que jugar con dos contraseñas en los archivos de configuración.

El procedimiento necesario para obtener el **Almacén de Claves JKS** variará ligeramente en función de la **Autoridad Certificadora** elegida pero se diferenciará poco de la siguiente secuencia de pasos:

1. Generar [CSR (Certificate Signing Request)](http://en.wikipedia.org/wiki/Certificate_signing_request). Instalar [OpenSSL](http://www.openssl.org/) y ejecutar desde una consola:

           openssl req -out SistemaVotacion.csr -pubkey -new -keyout SistemaVotacion.key
Ese comando generará los archivos **SistemaVotacion.key** (clave privada) y **SistemaVotacion.csr** (clave pública y csr)
2. Rellenar los formularios solicitados en la página web de la [Autoridad de Certificadora](http://es.wikipedia.org/wiki/Autoridad_de_certificaci%C3%B3n). En algún punto del procedimiento solicitarán el **CSR** generado en el paso 1.
3. Una vez que la [Autoridad de Certificadora](http://es.wikipedia.org/wiki/Autoridad_de_certificaci%C3%B3n) haya hecho las comprobaciones pertinentes le proporcionará el **Certificado** , esto es, la clave pública firmada. Para seguir con el procedimiento:
	* En el mismo directorio en que se tenga **SistemaVotacion.key**, crear un archivo, **cadenaCertificacion.pem** y concatenar el certificado firmado por la **Autoridad Certificadora** junto al resto de los certificados que conformen la cadena de certificación. El orden de los certificados en **cadenaCertificacion.pem** es importante, en la parte superior debe figurar el certificado de usuario y en último lugar el certificado raíz de la **Autoridad Certificadora**.
4. Generar un almacén de claves PKCS#12 añadiendo la **Clave Privada** y el archivo **cadenaCertificacion.pem**:
 
        openssl pkcs12 -export -in cadenaCertificacion.pem -inkey SistemaVotacion.key -out KeyStore.p12 -name "ClavesSistemaVotacion"

5. Convertir el almacén de claves **PKCS#12** en almacén de claves **JKS**:

            keytool -importkeystore -srckeystore KeyStore.p12 -destkeystore KeyStore.jks -srcstoretype PKCS12 -deststoretype JKS -srcstorepass passwordKey -deststorepass passwordKey -srcalias ClavesSistemaVotacion -destalias ClavesSistemaVotacion -srckeypass passwordKey -destkeypass passwordKey -noprompt

6. Copiar en el directorio _WEB-INF\cms\_ los archivos **cadenaCertificacion.pem** y **KeyStore.jks**.

7. Modificar el archivo _WEB-INF\classes\app-config.properties_ los siguientes parámetros:

         SistemaVotacion.rutaAlmacenClaves=WEB-INF/cms/KeyStore.jks
         SistemaVotacion.aliasClavesFirma=ClavesSistemaVotacion
         SistemaVotacion.passwordClavesFirma=passwordKey
         SistemaVotacion.rutaCadenaCertificacion=WEB-INF/cms/cadenaCertificacion.pem

## Consejos varios

* Los formatos PEM son ASCII, eso facilita por ejemplo el intercambio por correo. 
* Para leer desde java formatos PEM se puede usar la clase [PEMReader](http://www.bouncycastle.org/docs/docs1.6/index.html), de la librería [Bouncycastle](http://www.bouncycastle.org)

### Conversión de depósitos JKS a depósitos P12
     keytool -importkeystore -srckeystore keystoreOrigen.jks -destkeystore keystoreDestino.p12 -srcstoretype JKS -deststoretype PKCS12 -srcstorepass passwordKeystoreOrigen -deststorepass passwordKeystoreDestino -srcalias aliasClaveOrigen -destalias aliasClaveDestino -srckeypass passwordAliasClaveOrigen -destkeypass passwordAliasClaveDestino -noprompt

### Añadir de forma estática proveedor criptográfico
Esto es algo que sólo puede interesar a alguien que quiera configurar un servidor para hacer comunicaciones seguras utilizando un dispositivo PKCS 11, o para alguien que quiera firmar aplicaciones con el DNI electrónico.

1.- Editar 
     jre/lib/security/java.security

Añadiendo en el lugar donde están los proveedores criptográficos una línea similar a 

     security.provider.9=sun.security.pkcs11.SunPKCS11 /home/jj/pkcs11.cfg.

2.- En pkcs11.cfg deberá haber algo similar a 

    name=USER-PKCS11
    library=/usr/lib/opensc-pkcs11.so


Comando para comprobar que está bien configurado el proveedor PKCS 11 

     keytool -keystore NONE -storetype PKCS11 -list

### Firma de aplicaciones con el dni electrónico
Una vez configurado el proveedor de forma estática se podría firmar una aplicación ejecutando el comando:

     jarsigner -keystore NONE -storetype PKCS11 -providerClass sun.security.pkcs11.SunPKCS11 -providerArg /home/jj/pkcs11.cfg AppletFirmaPdf.jar CertFirmaDigital

Los applets firmados con este método no funcionan en el navegador Internet Explorer.
### Enlaces de interés
[Comandos frecuentes OpenSSL](http://shib.kuleuven.be/docs/ssl_commands.shtml)

[KeyToolJarSigner KeyTool and JarSigner](http://java.sun.com/javase/6/docs/technotes/guides/security/p11guide.html)


[Qué es un certificado PEM y en qué se diferencia de otros formatos.](http://serverfault.com/questions/9708/what-is-a-pem-file-and-how-does-it-differ-from-other-openssl-generated-key-file-f)