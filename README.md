# Actividad 1.4: HTTPS. Configuración de un certificado SSL/TLS autofirmado en Apache
En esta práctica vamos a crear un certificado SSL/TLS autofirmado con la herramienta openssl. Una vez creado vamos a configurar el servidor web Apache para que utilice dicho certificado.

Para crear el certificado automático haremos uso de la utilidad openSSL.

Para la crear el certificado de forma automatizada haremos uso del siguiente script:

## *setup_selfsigned_certification.sh*
```
#!/bin/bash
set -ex

# Importamos el archivo .env
source .env

# Creamos el certificado autofirmado
openssl req \
  -x509 \
  -nodes \
  -days 365 \
  -newkey rsa:2048 \
  -keyout /etc/ssl/private/apache-selfsigned.key \
  -out /etc/ssl/certs/apache-selfsigned.crt \
  -subj "/C=$OPENSSL_COUNTRY/ST=$OPENSSL_PROVINCE/L=$OPENSSL_LOCALITY/O=$OPENSSL_ORGANIZATION/OU=$OPENSSL_ORGUNIT/CN=$OPENSSL_COMMON_NAME/emailAddress=$OPENSSL_EMAIL"

# Copiamos el archivo default-ssl.conf al servidor
cp ../conf/default-ssl.conf /etc/apache2/sites-available

# Habilitamos el sitio default-ssl.conf  
a2ensite default-ssl.conf  

# Habilitamos el módulo de SSL
a2enmod ssl

# Copiamos el archivo de configuración de Apache para reenviar de HTTP a HTTPS
cp ../conf/000-default.conf /etc/apache2/sites-available

# Habilitamos el módulo rewrite
a2enmod rewrite

# Reiniciamos Apache para aplicar los cambios
systemctl restart apache2

```

El script leerá las variables necesarias del archivo .env:
```
#!/bin/bash
set -x

OPENSSL_COUNTRY="ES"
OPENSSL_PROVINCE="Almeria"
OPENSSL_LOCALITY="Almeria"
OPENSSL_ORGANIZATION="IES Celia"
OPENSSL_ORGUNIT="Departamento de Informatica"
OPENSSL_COMMON_NAME="practica-https.local"
OPENSSL_EMAIL="admin@iescelia.org"
```

