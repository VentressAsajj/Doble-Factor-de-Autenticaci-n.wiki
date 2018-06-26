# Doble factor de autenticación
El sistema está basado en the HMAC-Based One-time Password (HOTP) algorithm specified in RFC 4226 and the Time-based One-time Password (TOTP) algorithm specified in RFC 6238.
Lo que principalmente quiere decir, que se basa en una semilla y en la fecha. Por lo que no es necesario el móvil, sino la semilla y un programa que implemente esa RFC.
Para instalarlo se han seguido las indicaciones disponibles en:<p>
[How to protect ssh with two factor authentication](https://www.digitalocean.com/community/tutorials/how-to-protect-ssh-with-two-factor-authentication)<p>
[CentOSRHEL 6u5 with Two Factor Authentication Google Authenticator and SELinux](http://blog.angits.net/serendipity/article/310/CentOSRHEL-6u5-with-Two-Factor-Authentication-Google-Authenticator-and-SELinux)
<p>
## Instalar los paquetes pertinentes<p>
**`$ sudo apt-get install libpam-google-authenticator`**

Editar el fichero /etc/pam.d/sshd e incluir el siguiente contenido al inicio del fichero
# google-authenticator
auth [success=1 default=ignore] pam_access.so accessfile=/etc/security/group-2fa.conf
auth required pam_google_authenticator.so

Editar el fichero /etc/security/group-2fa.conf con el siguiente contenido, que no obliga a utilizar el segundo factor de autenticación desde la red local.
`# This file controls which exemptions are made for`
`# disabling two factor authentication`
`# Users that are member of the usergroup no2fa are`
`# exempted of the requirement providing 2FA`
`+ : (no2fa) : ALL`
`# And we also trust the systems from the Subnet 163.117.0.0/16`
`# This subnet also contains hosts that are very secure`
`+ : ALL : 10.10.0.0/16`
`# Keep this line, to enforce non matching entries`
`# to enforce 2FA`
`- : ALL : ALL`



Editar el fichero /etc/ssh/sshd_config Cambiar la siguiente línea
ChallengeResponseAuthentication yes
Reiniciar el servidor SSH, aunque mejor reiniciar el propio servidor (para que coja bien la configuración de PAM).

# Activación de la autenticación con doble factor para un usuario
En este momento el acceso sólo puede realizarse desde dentro de la red UC3M, salvo que el usuario tenga configurado el segundo factor de autenticación.
Iniciar sesión mediante SSH
Ejecutar google-authenticator
Do you want authentication tokens to be time-based (y/n) y
Do you want me to update your "/home/USERNAME/.google_authenticator" file (y/n) y
Después de esto genera un código QR que contiene el nombre del servidor y la semilla.
Podemos escanear el código desde el móvil o coger el código para ponerlo manualmente en el programa que implemente el algoritmo.


