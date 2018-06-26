**`# apt-get install libpam-google-authenticator`**

Editar el fichero /etc/pam.d/sshd e incluir el siguiente contenido al inicio del fichero<p>
**`# vi /etc/pam.d/sshd`**
```# google-authenticator
auth [success=1 default=ignore] pam_access.so accessfile=/etc/security/group-2fa.conf
auth required pam_google_authenticator.so```