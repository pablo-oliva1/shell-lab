# Bastionado de acceso SSH en Linux

## Objetivo

Bastionar el acceso SSH de un servidor Debian que se administraba con root y contraseña:
deshabilitar root, restringir el acceso a un grupo, exigir clave pública, cambiar el puerto
y limitar los intentos de autenticación. Verificar cada medida y localizar los rechazos en los logs.

## Resumen

| Medida | Configuración | Verificación |
|---|---|---|
| Root bloqueado | `PermitRootLogin no` | `Permission denied` + log |
| Solo grupo `remoto` | `AllowGroups remoto` | `invitado` rechazado con clave válida |
| Solo clave pública | `PasswordAuthentication no` | Sin clave → `Permission denied (publickey)` |
| Puerto no estándar | `Port 2222` | Puerto 22 → `Connection refused` |
| Límite de intentos | `MaxAuthTries 3` | `sshd -T` → `maxauthtries 3` |

## Entorno

Dos máquinas virtuales: un servidor y un cliente, ambos con SSH.

## Desarrollo

Se va a utilizar dos máquinas virtuales para asignándoles dos roles a cada una:
- **Cliente**: (*sad01@sad01*), 6.12.115+deb13.1-amd64.
- **Servidor**: (*sad02@sad02*), 6.12.115+deb13.1-amd64.

### Grupos y usuarios

En sad02 se va a crear el grupo "remoto", el usuario "admin" y el usuario "invitado":

```bash
sad02@sad02:/$ sudo groupadd remoto

sad02@sad02:/$ sudo adduser admin
Nueva contraseña: 
Vuelva a escribir la nueva contraseña: 
passwd: contraseña actualizada correctamente
Cambiando la información de usuario para admin
Introduzca el nuevo valor, o pulse INTRO para usar el valor predeterminado
	Nombre completo []: administrador
	Número de habitación []: 
	Teléfono del trabajo []: 
	Teléfono de casa []: 
	Otro []: 
Is the information correct? [Y/n] Y

sad02@sad02:/$ sudo usermod -aG sudo,remoto admin

sad02@sad02:/$ sudo adduser invitado
Nueva contraseña: 
Vuelva a escribir la nueva contraseña: 
passwd: contraseña actualizada correctamente
Cambiando la información de usuario para invitado
Introduzca el nuevo valor, o pulse INTRO para usar el valor predeterminado
	Nombre completo []: invitado
	Número de habitación []: 
	Teléfono del trabajo []: 
	Teléfono de casa []: 
	Otro []: 
Is the information correct? [Y/n] Y
```

Se comprueba:

```bash
sad02@sad02:/$ groups admin
admin : admin sudo users remoto

sad02@sad02:/$ groups invitado
invitado : invitado users
```

### Generar claves

Como usuario en sad01:

```bash
sad01@sad01:/$ ssh-keygen -t ed25519
Generating public/private ed25519 key pair.
Enter file in which to save the key (/home/sad01/.ssh/id_ed25519): 
Enter passphrase for "/home/sad01/.ssh/id_ed25519" (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in /home/sad01/.ssh/id_ed25519
Your public key has been saved in /home/sad01/.ssh/id_ed25519.pub
The key fingerprint is:
SHA256:fETkw5uWQyDoyEFICvstRkyYqySdwspOXsE1De98dOM sad01@sad01
The key's randomart image is:
+--[ED25519 256]--+
|o*o  o+ ..o      |
|*+. .o.o =       |
|+++=. .. .*o     |
|+==+. o..oo=.    |
|*.+ o  oS.BE     |
|o+ o    .o .     |
|+ .              |
| o               |
|                 |
+----[SHA256]-----+
```

Se comprueba:

```bash
sad01@sad01:/$ ls ~/.ssh
id_ed25519  id_ed25519.pub  known_hosts  known_hosts.old
```

### Copiar clave pública al servidor

```bash
sad01@sad01:/$ ssh-copy-id admin@10.0.2.12
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/home/sad01/.ssh/id_ed25519.pub"
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
admin@10.0.2.12's password: 

Number of key(s) added: 1

Now try logging into the machine, with: "ssh 'admin@10.0.2.12'"
and check to make sure that only the key(s) you wanted were added.
```
- Se copia id_ed25519 al fichero /home/admin/.ssh/authorized_keys del servidor.

Se copia también en invitado:

```bash
sad01@sad01:/$ ssh-copy-id invitado@10.0.2.12
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/home/sad01/.ssh/id_ed25519.pub"
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
invitado@10.0.2.12's password: 

Number of key(s) added: 1

Now try logging into the machine, with: "ssh 'invitado@10.0.2.12'"
and check to make sure that only the key(s) you wanted were added.
```

### Comprobar que admin entra con clave desde sad01

Se comprueba que funciona:

```bash
sad01@sad01:/$ ssh admin@10.0.2.12
Linux sad02 6.12.115+deb13.1-amd64 #1 SMP PREEMPT_DYNAMIC Debian 6.12.115-2 (2026-11-01) x86_64

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.

admin@sad02:~$ whoami
admin

admin@sad02:~$ exit
cerrar sesión
Connection to 10.0.2.12 closed.
sad01@sad01:/$ 
```
- Entra sin pedir ninguna contraseña, de forma que la autenticación por clave pública funciona.

### Ver la configuración actual en sad02

Se comprueba el acceso de root:

```bash
sad02@sad02:/$ sudo sshd -T | grep -i port
port 22
gatewayports no

sad02@sad02:/$ sudo sshd -T | grep -i rootlogin
permitrootlogin without-password
```
- Puerto 22 

### Modificar la configuración en sad02

Se edita el archivo de configuración:

```bash
sad02@sad02:/$ sudo nano /etc/ssh/sshd_config
```
- Activa el puerto 22 y se modifica por el 2222.
- Se activa #PermitRootLOgint y se deja en "no"
- Se activa MaxAuthTries y se deja en 3.
- Se activa PasswordAuthentication y se deja en "no".
- Se agrega "AllowGroups remoto".


Luego se reinicia el servicio:

```bash
sad02@sad02:/$ sudo systemctl restart ssh

sad02@sad02:/$ sudo systemctl status ssh
● ssh.service - OpenBSD Secure Shell server
     Loaded: loaded (/usr/lib/systemd/system/ssh.service; enabled; preset: enabled)
     Active: active (running) since Fri 2026-12-04 22:56:50 CET; 7s ago
 Invocation: 2a6a6b7dd1c1457484a208fe5d50a11f
       Docs: man:sshd(8)
             man:sshd_config(5)
    Process: 2757 ExecStartPre=/usr/sbin/sshd -t (code=exited, status=0/SUCCESS)
   Main PID: 2760 (sshd)
      Tasks: 1 (limit: 2278)
     Memory: 1.3M (peak: 1.9M)
        CPU: 13ms
     CGroup: /system.slice/ssh.service
             └─2760 "sshd: /usr/sbin/sshd -D [listener] 0 of 10-100 startups"

dic 04 22:56:49 sad02 systemd[1]: ssh.service: Deactivated successfully.
dic 04 22:56:49 sad02 systemd[1]: Stopped ssh.service - OpenBSD Secure Shell server.
dic 04 22:56:49 sad02 systemd[1]: Starting ssh.service - OpenBSD Secure Shell serve>
dic 04 22:56:50 sad02 sshd[2760]: Server listening on 0.0.0.0 port 2222.
dic 04 22:56:50 sad02 sshd[2760]: Server listening on :: port 2222.
dic 04 22:56:50 sad02 systemd[1]: Started ssh.service - OpenBSD Secure Shell server.
lines 1-20/20 (END)
```

### Comprobaciones

Comprobar que admin entra por el puerto 2222 y tiene permisos de administración:

```bash
sad01@sad01:/$ ssh -p 2222 admin@10.0.2.12
Linux sad02 6.12.115+deb13.1-amd64 #1 SMP PREEMPT_DYNAMIC Debian 6.12.115-2 (2026-11-01) x86_64

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Fri Dec  4 22:20:22 2026 from 10.0.2.11

admin@sad02:~$ sudo whoami
[sudo] contraseña para admin: 
root

admin@sad02:~$ exit
cerrar sesión
Connection to 10.0.2.12 closed. 
```
- `-p 2222` indica el puerto 2222.

Comprobar que el puerto 22 ya no responde:

```bash
sad01@sad01:/$ ssh -p 22 admin@10.0.2.12
ssh: connect to host 10.0.2.12 port 22: Connection refused

sad01@sad01:/$ ssh admin@10.0.2.12
ssh: connect to host 10.0.2.12 port 22: Connection refused
```

Comprobar que root no puede entrar (desde sad01):

```bash
sad01@sad01:/$ ssh -p 2222 root@10.0.2.12
root@10.0.2.12: Permission denied (publickey).
```

Comprobar que invitado no puede entrar porque no está en el grupo remoto (desde sad01):

```bash
sad01@sad01:/$ ssh -p 2222 invitado@10.0.2.12
invitado@10.0.2.12: Permission denied (publickey).
```

Comprobar que no se puede entrar con contraeña desde sad01:

```bash
sad01@sad01:/$ ssh -p 2222 -o PubkeyAuthentication=no admin@10.0.2.12
admin@10.0.2.12: Permission denied (publickey).
```

Comprobar límite de 3 intentos (en sad02):

```bash
sad02@sad02:/$ sudo sshd -T | grep -i maxauthtries
maxauthtries 3
```

### Ver log

```bash
sad02@sad02:/$ sudo journalctl -u ssh | tail -n 20
dic 04 22:17:42 sad02 sshd-session[2495]: pam_unix(sshd:session): session closed for user invitado
dic 04 22:20:22 sad02 sshd-session[2586]: Accepted publickey for admin from 10.0.2.11 port 46858 ssh2: ED25519 SHA256:fETkw5uWQyDoyEFICvstRkyYqySdwspOXsE1De98dOM
dic 04 22:20:22 sad02 sshd-session[2586]: pam_unix(sshd:session): session opened for user admin(uid=1002) by admin(uid=0)
dic 04 22:56:49 sad02 systemd[1]: Stopping ssh.service - OpenBSD Secure Shell server...
dic 04 22:56:49 sad02 systemd[1]: ssh.service: Deactivated successfully.
dic 04 22:56:49 sad02 systemd[1]: Stopped ssh.service - OpenBSD Secure Shell server.
dic 04 22:56:49 sad02 systemd[1]: Starting ssh.service - OpenBSD Secure Shell server...
dic 04 22:56:50 sad02 sshd[2760]: Server listening on 0.0.0.0 port 2222.
dic 04 22:56:50 sad02 sshd[2760]: Server listening on :: port 2222.
dic 04 22:56:50 sad02 systemd[1]: Started ssh.service - OpenBSD Secure Shell server.
dic 04 23:00:16 sad02 sshd-session[2770]: Accepted publickey for admin from 10.0.2.11 port 40782 ssh2: ED25519 SHA256:fETkw5uWQyDoyEFICvstRkyYqySdwspOXsE1De98dOM
dic 04 23:00:16 sad02 sshd-session[2770]: pam_unix(sshd:session): session opened for user admin(uid=1002) by admin(uid=0)
dic 04 23:04:14 sad02 sshd-session[2870]: User root from 10.0.2.11 not allowed because none of user's groups are listed in AllowGroups
dic 04 23:04:14 sad02 sshd-session[2870]: Connection closed by invalid user root 10.0.2.11 port 45408 [preauth]
dic 04 23:06:10 sad02 sshd-session[2872]: User invitado from 10.0.2.11 not allowed because none of user's groups are listed in AllowGroups
dic 04 23:06:10 sad02 sshd-session[2872]: Connection closed by invalid user invitado 10.0.2.11 port 54268 [preauth]
dic 04 23:08:14 sad02 sshd-session[2874]: Accepted publickey for admin from 10.0.2.11 port 43906 ssh2: ED25519 SHA256:fETkw5uWQyDoyEFICvstRkyYqySdwspOXsE1De98dOM
dic 04 23:08:14 sad02 sshd-session[2874]: pam_unix(sshd:session): session opened for user admin(uid=1002) by admin(uid=0)
dic 04 23:08:31 sad02 sshd-session[2964]: Connection closed by authenticating user admin 10.0.2.11 port 34056 [preauth]
dic 04 23:09:03 sad02 sshd-session[2966]: Connection closed by authenticating user admin 10.0.2.11 port 56378 [preauth]
```
- El servicio escucha el puerto 2222 ("Server listening on 0.0.0.0 port 2222").
- Admin entra con clave pública ("Accepted publickey for admin from 10.0.2.11").
- Root se rechaza ("User root from 10.0.2.11 not allowed because none of user's groups are listed in AllowGroups").
- Invitado se rechaza ("User invitado from 10.0.2.11 not allowed because none of user's groups are listed in AllowGroups").

## Conclusión

Se ha bastionado el acceso SSH del servidor (sad02) aplicando configuraciones en sshd_config:
- <u>Bloqueo de root:</u> por defecto Debian permite a root entrar con clave, asi que el acceso no está cerrado del todo. Se ha desactivado por completo. Esto evita los ataques por fuerza bruta contra root, la cuenta conocida con más privilegios.
- <u>Acceso solo para el grupo “remoto”:</u> se ha creado el grupo “remoto” y solo pertenece a él el “admin”. Así se reduce la superficie de ataque. Aunque existan otras cuentas en el servidor como “invitado”, no pueden usarse para entrar por SSH.
- <u>Usuario administrador “admin”:</u> se ha creado un usuario en los grupos “remoto” y “sudo”. El administrador entra con una cuenta personal y solo usa los privilegios de root cuando los necesita.
- <u>Autenticación solo por clave pública:</u> se ha generado un par de claves en el cliente (sad01) y se ha copiado la pública en el servidor. Después se han desactivado las contraseñas. Esto evita que los ataques de diccionario y fuerza bruta o el robo de contraseñas.
- <u>Cambio de puerto:</u> el servicio ya no escucha el 22 y evita la mayoría de escaneos y ataques automáticos que se dirigen al puerto por defecto, y reduce el ruido en los registros.
- <u>Límite de intentos:</u> antes se permitían 6 intentos por conexión, ahora se corta la conexión tras 3 fallos relantizando los ataques de fuerza bruta.

Riesgos:
- Robo de clave privada si alguien obtiene la clave de sad01 (podría entrar como `admin`).
- Ataques con muchas conexiones nuevas, aunque `MaxAuthTries` limita los intentos por conexión.
- El puerto 2222 puede descubrirse con escaneo de puertos.
- No hay cortafuegos que limite qué direcciones IP se puede conectar al servidor.