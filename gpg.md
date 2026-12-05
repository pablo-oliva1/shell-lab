# Cifrado híbrido y firma digital con GPG

## Objetivo

Enviar un documento confidencial entre dos usuarios por un canal inseguro, sin haber compartido
ningún secreto previo, de forma que solo el destinatario pueda leerlo y pueda verificar quién lo
envió y que no ha sido modificado. Demostrar que el cifrado es híbrido y que un tercero sin la
clave privada no puede leerlo ni alterarlo sin ser detectado.

## Resumen

| Prueba | Resultado |
|---|---|
| Intercambio de claves públicas y verificación de huellas | Huellas idénticas en ambos extremos |
| Luis descifra el mensaje | Texto recuperado |
| Luis verifica la firma de Juan | `Firma correcta de "Juan"` |
| El mensaje es híbrido (sin descifrarlo) | `--list-packets`: paquete asimétrico + paquete simétrico |
| El intruso intenta descifrar | `No tenemos la clave secreta` |
| El intruso modifica un mensaje firmado | `Firma INCORRECTA de "Juan"` |

## Cifrado híbrido en GPG

GPG no cifra el mensaje directamente con la clave pública del destinatario, porque la criptografía
asimétrica es lenta. En su lugar:

1. Genera una **clave de sesión** simétrica aleatoria, distinta para cada mensaje.
2. Cifra el mensaje con esa clave (rápido, cifrado simétrico).
3. Cifra la clave de sesión con la **clave pública del destinatario** (asimétrico).
4. Envía ambas partes juntas en un único fichero.

## Entorno

Tres máquinas virtuales Debian 13 en VirtualBox, en red NAT, con GnuPG:

| Máquina | Papel | IP |
|---|---|---|
| `sad01` | **Juan**: emisor | 10.0.2.11 |
| `sad02` | **Luis**: receptor | 10.0.2.12 |
| `sad03` | **Intruso**: intercepta el mensaje, sin claves | 10.0.2.13 |

Los ficheros se transfieren con `scp`, que hace de canal inseguro.

## Desarrollo

### Generación de claves

Se generan un par de claves pública y privada. GPG las guarda en el llavero del usuario (`~/.gnupg`). La pública se exportará de un usuario a otro.

En Usuario1:

```bash
sad01@sad01:/$ cd /ej

sad01@sad01:/ej$ gpg --quick-gen-key "Juan" default default never
Es necesario generar muchos bytes aleatorios. Es una buena idea realizar
alguna otra tarea (trabajar en otra ventana/consola, mover el ratón, usar
la red y los discos) durante la generación de números primos. Esto da al
generador de números aleatorios mayor oportunidad de recoger suficiente
entropía.
Es necesario generar muchos bytes aleatorios. Es una buena idea realizar
alguna otra tarea (trabajar en otra ventana/consola, mover el ratón, usar
la red y los discos) durante la generación de números primos. Esto da al
generador de números aleatorios mayor oportunidad de recoger suficiente
entropía.
gpg: /home/sad01/.gnupg/trustdb.gpg: se ha creado base de datos de confianza
gpg: creado el directorio '/home/sad01/.gnupg/openpgp-revocs.d'
gpg: certificado de revocación guardado como '/home/sad01/.gnupg/openpgp-revocs.d/66764260E6AF524152BEEB9514A32487F1E7A61A.rev'
claves pública y secreta creadas y firmadas.

pub   ed25519 2026-12-04 [SC]
      66764260E6AF524152BEEB9514A32487F1E7A61A
uid                      Juan
sub   cv25519 2026-12-04 [E]
```

- `pub ed25519` clave principal de Usuario 1, algoritmo Ed25519.
- `66764260E6AF...` huella de verificación.
- `sub cv25519 [E]` subclave de cifrado (E = encrypt).

En Usuario2:

```bash
sad02@sad02:/$ cd /ej

sad02@sad02:/ej$ gpg --quick-gen-key "Luis" default default never
gpg: caja de claves '/home/sad02/.gnupg/pubring.kbx' creada
Es necesario generar muchos bytes aleatorios. Es una buena idea realizar
alguna otra tarea (trabajar en otra ventana/consola, mover el ratón, usar
la red y los discos) durante la generación de números primos. Esto da al
generador de números aleatorios mayor oportunidad de recoger suficiente
entropía.
Es necesario generar muchos bytes aleatorios. Es una buena idea realizar
alguna otra tarea (trabajar en otra ventana/consola, mover el ratón, usar
la red y los discos) durante la generación de números primos. Esto da al
generador de números aleatorios mayor oportunidad de recoger suficiente
entropía.
gpg: /home/sad02/.gnupg/trustdb.gpg: se ha creado base de datos de confianza
gpg: creado el directorio '/home/sad02/.gnupg/openpgp-revocs.d'
gpg: certificado de revocación guardado como '/home/sad02/.gnupg/openpgp-revocs.d/A2607355ADCCC0A1518DF937D4EF7C4C3AAC32E2.rev'
claves pública y secreta creadas y firmadas.

pub   ed25519 2026-12-04 [SC]
      A2607355ADCCC0A1518DF937D4EF7C4C3AAC32E2
uid                      Luis
sub   cv25519 2026-12-04 [E]
```

### Envío de claves

De Usuario 1 a Usuario 2:

```bash
sad01@sad01:/ej$ gpg --armor --export Juan > juan.pub

sad01@sad01:/ej$ cat juan.pub
-----BEGIN PGP PUBLIC KEY BLOCK-----

mDMEaxMMQhYJKwYBBAHaRw8BAQdA5aDluo1FyYYpOgfGAKY2uJIUb+NDmXgym+qF
7nrOb3u0BEp1YW6IkAQTFgoAOBYhBGZ2QmDmr1JBUr7rlRSjJIfx56YaBQJrEwxC
AhsDBQsJCAcCBhUKCQgLAgQWAgMBAh4BAheAAAoJEBSjJIfx56YaIg4BAOpsPF0j
qDXydUJoH6EHe0+W7pxOzFuMdtQHpMqsJCROAP9x8230ujJq7+yG2qWeJqbmz5Hj
cx/OHBW8UxsEYlrmCLg4BGsTDEISCisGAQQBl1UBBQEBB0Cr75gKs0CvevTuH2VP
/1H5O2zG9CSBanJ19tgLmE+PCgMBCAeIeAQYFgoAIBYhBGZ2QmDmr1JBUr7rlRSj
JIfx56YaBQJrEwxCAhsMAAoJEBSjJIfx56Yakd4BALRBQZ5N5IOMDYl30p0ppjWM
WZ8ibAWXKmi7rrS5SvBFAP0SurkbFbLUVAzjf9VGbv8V+m6P97sCjtvNc4C30I1s
Cg==
=rLgv
-----END PGP PUBLIC KEY BLOCK-----

sad01@sad01:/ej$ scp juan.pub sad02@10.0.2.12:/ej

sad02@10.0.2.12's password: 
juan.pub                                           100%  604     1.5MB/s   00:00
```
- `--export Juan` saca solamente la clave pública de Usuario1 del llavero.
- `--armor` la guarda en texto legible.

Se comprueba en Usuario2:

```bash
sad02@sad02:/ej$ ls
juan.pub
```

Envío de Usuario2 a Usuario1:

```bash
sad02@sad02:/ej$ gpg --armor --export Luis > luis.pub

sad02@sad02:/ej$ cat luis.pub
-----BEGIN PGP PUBLIC KEY BLOCK-----

mDMEaxMNcRYJKwYBBAHaRw8BAQdA8DSXC9FTjK2zWiGkDFxeaCfHCz0QINy1tixo
N3u/Wxa0BEx1aXOIkAQTFgoAOBYhBKJgc1WtzMChUY35N9TvfEw6rDLiBQJrEw1x
AhsDBQsJCAcCBhUKCQgLAgQWAgMBAh4BAheAAAoJENTvfEw6rDLieDoA/i1JX6Z+
XT5I6VArFZdbq/COLHa/LtRvcDD+ZWA4PFJ+AQCJXw1cH993LrVGw7SXp3f1PNYf
vjC2jxq6HcV5SO/xBbg4BGsTDXESCisGAQQBl1UBBQEBB0Dorvi0To2oFq1tKIjG
ROou+l3d55cQh5jCogewc6J6AQMBCAeIeAQYFgoAIBYhBKJgc1WtzMChUY35N9Tv
fEw6rDLiBQJrEw1xAhsMAAoJENTvfEw6rDLiplgA/iDM0aacSHBdSWVe15PFdA1m
b745X4n+6JFK8cdxhv10AQCU5QdSmzbqfA3MOlD0tsyyDmHCyP7VIOll0VSSGiSL
Cg==
=t/A/
-----END PGP PUBLIC KEY BLOCK-----
sad02@sad02:/ej$ scp luis.pub sad01@10.0.2.11:/ej
sad01@10.0.2.11's password: 
luis.pub                                         100%  604     1.8MB/s   00:00 
```

Se comprueba en Usuario1:

```bash
sad01@sad01:/ej$ ls
juan.pub  luis.pub
```

### Importación de claves

Se importan las claves recibidas en el llavero de cada usuario. 

En Usuario1:

```bash
sad01@sad01:/ej$ gpg --import luis.pub
gpg: clave D4EF7C4C3AAC32E2: clave pública "Luis" importada
gpg: Cantidad total procesada: 1
gpg:               importadas: 1

sad01@sad01:/ej$ gpg --list-keys
gpg: comprobando base de datos de confianza
gpg: marginals needed: 3  completes needed: 1  trust model: pgp
gpg: nivel: 0  validez:   1  firmada:   0  confianza: 0-, 0q, 0n, 0m, 0f, 1u
/home/sad01/.gnupg/pubring.kbx
------------------------------
pub   ed25519 2026-12-04 [SC]
      66764260E6AF524152BEEB9514A32487F1E7A61A
uid        [  absoluta ] Juan
sub   cv25519 2026-12-04 [E]

pub   ed25519 2026-12-04 [SC]
      A2607355ADCCC0A1518DF937D4EF7C4C3AAC32E2
uid        [desconocida] Luis
sub   cv25519 2026-12-04 [E]
```

En Usuario2:

```bash
sad02@sad02:/ej$ gpg --import juan.pub
gpg: clave 14A32487F1E7A61A: clave pública "Juan" importada
gpg: Cantidad total procesada: 1
gpg:               importadas: 1

sad02@sad02:/ej$ gpg --list-keys
gpg: comprobando base de datos de confianza
gpg: marginals needed: 3  completes needed: 1  trust model: pgp
gpg: nivel: 0  validez:   1  firmada:   0  confianza: 0-, 0q, 0n, 0m, 0f, 1u
/home/sad02/.gnupg/pubring.kbx
------------------------------
pub   ed25519 2026-12-04 [SC]
      A2607355ADCCC0A1518DF937D4EF7C4C3AAC32E2
uid        [  absoluta ] Luis
sub   cv25519 2026-12-04 [E]

pub   ed25519 2026-12-04 [SC]
      66764260E6AF524152BEEB9514A32487F1E7A61A
uid        [desconocida] Juan
sub   cv25519 2026-12-04 [E]
```

### Verificación de huellas

Comparar la huella de la clave recibida con la que tiene el propietario real. P.e. en sad02 Luis muestra la huella de su clave y en sad01 Juan lee la huella de la clave importada:

```bash
sad02@sad02:/ej$ gpg --fingerprint Luis
pub   ed25519 2026-12-04 [SC]
      A260 7355 ADCC C0A1 518D  F937 D4EF 7C4C 3AAC 32E2
uid        [  absoluta ] Luis
sub   cv25519 2026-12-04 [E]


sad01@sad01:/ej$ gpg --fingerprint Luis
pub   ed25519 2026-12-04 [SC]
      A260 7355 ADCC C0A1 518D  F937 D4EF 7C4C 3AAC 32E2
uid        [desconocida] Luis
sub   cv25519 2026-12-04 [E]
```

Se obtiene en ambas A260 7355 ADCC C0A1 518D  F937 D4EF 7C4C 3AAC 32E2, por lo que las claves recibidas son auténticas.

Se hace lo mismo con la de Usuario1 (Juan):

```bash
sad01@sad01:/ej$ gpg --fingerprint Juan
pub   ed25519 2026-12-04 [SC]
      6676 4260 E6AF 5241 52BE  EB95 14A3 2487 F1E7 A61A
uid        [  absoluta ] Juan
sub   cv25519 2026-12-04 [E]


sad02@sad02:/ej$ gpg --fingerprint Juan
pub   ed25519 2026-12-04 [SC]
      6676 4260 E6AF 5241 52BE  EB95 14A3 2487 F1E7 A61A
uid        [desconocida] Juan
sub   cv25519 2026-12-04 [E]
```

6676 4260 E6AF 5241 52BE  EB95 14A3 2487 F1E7 A61A en las dos.

### Certificar la clave tras verificarla

Tras comprobar que las claves son auténticas se indica en GPG firmando la clave del otro usuario con la del propietario.

En sad01:

```bash
sad01@sad01:/ej$ gpg --sign-key Luis

pub  ed25519/D4EF7C4C3AAC32E2
     creado: 2026-12-04  caduca: nunca       uso: SC  
     confianza: desconocido   validez: desconocido
sub  cv25519/B7B84A2EF9A70E15
     creado: 2026-12-04  caduca: nunca       uso: E   
[desconocida] (1). Luis


pub  ed25519/D4EF7C4C3AAC32E2
     creado: 2026-12-04  caduca: nunca       uso: SC  
     confianza: desconocido   validez: desconocido
 Huella clave primaria: A260 7355 ADCC C0A1 518D  F937 D4EF 7C4C 3AAC 32E2

     Luis

¿Está realmente seguro de querer firmar esta clave
con su clave: "Juan" (14A32487F1E7A61A)?

¿Firmar de verdad? (s/N) s
```

Lo mismo en sad02.

### Usuario1 redacta un mensaje, lo cifra y lo firma

```bash
sad01@sad01:/ej$ echo "Nota confidencial, presupuesto 2027" > mensaje.txt

sad01@sad01:/ej$ cat mensaje.txt
Nota confidencial, presupuesto 2027

sad01@sad01:/ej$ gpg --encrypt --sign --armor -r Luis -o mensaje.enc mensaje.txt

sad01@sad01:/ej$ ls
juan.pub  luis.pub  mensaje.enc  mensaje.txt

sad01@sad01:/ej$ cat mensaje.enc
-----BEGIN PGP MESSAGE-----

hF4Dt7hKLvmnDhUSAQdAkVyZg1lfSUyBqi8DAEC7rF9hggmaFUf/zBp2yKHViB8w
IyDkww6rLpXsZRwEojEYagRHihZhXqyEbrVc0oTZ8IJCJDjdBXQdMmJEYgnT8IPC
0sAnAeE5+/5BFj/BJxLBSL0l5kR3xfjcNHEyB86idCnbGBpBTiEvX/+O6lb3pMay
P/GJ4VKL4WUc+qbxVSnBLFMtLsQQm3PBTknJkvw/vB/YpDUTIYVtyKlZI1vuISd4
oF6Pz7oUfe3x8J+Dwaefvnlblg26JN9LBGKtsESvv50/MzUZ1/XTcbM7SsJOUG9t
E8DuVsnshhafSQH5DtZkTSsh9STJS1axVRWAwsq733GG5og6WgqyTNRokLWXin6w
8+NHMfTaFJyCAk8lirgpSGay++rN6BUv936yjt0zLJd0+98IjPjaAW37
=hDxS
-----END PGP MESSAGE-----
```
- `--encrypt -r Luis` aplica cifrado híbrido, GPG genera la clave aleatoria y cifra el texto con ella, y luego cifra la clave simétrica con la pública de Luis.
- `--sign` firma con la privada de Usuario1.
- `--armor` aplica salida de texto legible.
- `-o mensaje.enc` nombre del fichero de salida.
- `cat mensaje.enc` para comprobar el mensaje de salida.

### Enviar mensaje cifrado desde Usuario1

Se va a enviar tanto Usuario2 como Usuario3 simulando interceptación del mensaje por un canal inseguro:

```bash
sad01@sad01:/ej$ scp mensaje.enc sad02@10.0.2.12:/ej
sad02@10.0.2.12's password: 
mensaje.enc                                        100%  508     1.7MB/s   00:00    

sad01@sad01:/ej$ scp mensaje.enc sad03@10.0.2.13:/ej
The authenticity of host '10.0.2.13 (10.0.2.13)' can't be established.
ED25519 key fingerprint is SHA256:gag4fkVgfgCAiXDJKeb0psyZfP+ry4hMwpM9j9adCB4.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '10.0.2.13' (ED25519) to the list of known hosts.
sad03@10.0.2.13's password: 
mensaje.enc                                        100%  508     1.3MB/s   00:00   
```

Se comprueba "captura" por parte de Usuario3:

```bash
sad03@sad03:/ej$ ls
mensaje.enc
```

### Usuario2 descifra y verifica

```bash
sad02@sad02:/ej$ gpg -d mensaje.enc
gpg: encrypted with cv25519 key, ID B7B84A2EF9A70E15, created 2026-12-04
      "Luis"
Nota confidencial, presupuesto 2027
gpg: Firmado el vie 04 dic 2026 20:23:57 CET
gpg:                usando EDDSA clave 66764260E6AF524152BEEB9514A32487F1E7A61A
gpg: Firma correcta de "Juan" [total]
```
Guarda el mensaje descifrado en un fichero:

```bash
sad02@sad02:/ej$ gpg -d -o mensaje.txt mensaje.enc
gpg: encrypted with cv25519 key, ID B7B84A2EF9A70E15, created 2026-12-04
      "Luis"
gpg: Firmado el vie 04 dic 2026 20:23:57 CET
gpg:                usando EDDSA clave 66764260E6AF524152BEEB9514A32487F1E7A61A
gpg: Firma correcta de "Juan" [total]
sad02@sad02:/ej$ cat mensaje.txt
Nota confidencial, presupuesto 2027
```

### Demostrar cifrado híbrido

```bash
sad03@sad03:/ej$ gpg --list-packets mensaje.enc
gpg: caja de claves '/home/sad03/.gnupg/pubring.kbx' creada
gpg: cifrado con clave ECDH, ID B7B84A2EF9A70E15
gpg: descifrado de la clave pública fallido: No tenemos la clave secreta
gpg: descifrado fallido: No tenemos la clave secreta
# off=0 ctb=84 tag=1 hlen=2 plen=94
:pubkey enc packet: version 3, algo 18, keyid B7B84A2EF9A70E15
	data: [263 bits]
	data: [392 bits]
# off=96 ctb=d2 tag=18 hlen=3 plen=231 new-ctb
:encrypted data packet:
	length: 231
	mdc_method: 2
```
- Se identifica un paquete encriptado con clave pública (*pubkey enc packet*), la parte asimétrica.
- Se identifica también una parte simétrica (*encrypted data packet*).

### Demostrar que el "intruso" no puede leer mensaje

```bash
sad03@sad03:/ej$ gpg -d mensaje.enc
gpg: cifrado con clave ECDH, ID B7B84A2EF9A70E15
gpg: descifrado de la clave pública fallido: No tenemos la clave secreta
gpg: descifrado fallido: No tenemos la clave secreta
```

### Usuario1 firma el mensaje en claro y se lo envía a Usuario2 (en sad01)

```bash
sad01@sad01:/ej$ gpg --clearsign -o firmado.asc mensaje.txt

sad01@sad01:/ej$ cat firmado.asc
-----BEGIN PGP SIGNED MESSAGE-----
Hash: SHA512

Nota confidencial, presupuesto 2027
-----BEGIN PGP SIGNATURE-----

iHUEARYKAB0WIQRmdkJg5q9SQVK+65UUoySH8eemGgUCaxMa6gAKCRAUoySH8eem
GtRIAPoCDoH4L9gzUauVgqc5TBJuieFEeYPIRwOTeN2i2S9GagEAjYI5Hl7hqJ4V
S4EutTRXwK+fiDNUHMPsNYkTEeBEKwk=
=JTjg
-----END PGP SIGNATURE-----

sad01@sad01:/ej$ scp firmado.asc sad02@10.0.2.12:/ej
sad02@10.0.2.12's password: 
firmado.asc                                        100%  313     1.4MB/s   00:00   
```
- GPG calcula hash SHA-512 del texto (lo que se firma con la privada de Usuario1 es ese hash).
- El texto sigue legible.

Usuario2 verifica la firma del mensaje original (sad02):

```bash
sad02@sad02:/ej$ gpg --verify firmado.asc
gpg: Firmado el vie 04 dic 2026 20:56:26 CET
gpg:                usando EDDSA clave 66764260E6AF524152BEEB9514A32487F1E7A61A
gpg: Firma correcta de "Juan" [total]
```
- Se verifica la firma.

Se simula que alguien altera el mensaje por el camino usando Usuario3. Primero se envía desde Usuario1 en sad01:

```bash
sad01@sad01:/ej$ scp firmado.asc sad03@10.0.2.13:/ej
sad03@10.0.2.13's password: 
firmado.asc                                        100%  313     1.7MB/s   00:00 
```

Usuario3 lo captura y edita:

```bash
sad03@sad03:/ej$ ls
firmado.asc  mensaje.enc
sad03@sad03:/ej$ nano firmado.asc
```

Cambia el contenido del mensaje (de 2027 a 2028):

```
  GNU nano 8.4                       firmado.asc *                              
-----BEGIN PGP SIGNED MESSAGE-----
Hash: SHA512

Nota confidencial, presupuesto 2028
-----BEGIN PGP SIGNATURE-----

iHUEARYKAB0WIQRmdkJg5q9SQVK+65UUoySH8eemGgUCaxMa6gAKCRAUoySH8eem
GtRIAPoCDoH4L9gzUauVgqc5TBJuieFEeYPIRwOTeN2i2S9GagEAjYI5Hl7hqJ4V
S4EutTRXwK+fiDNUHMPsNYkTEeBEKwk=
=JTjg
-----END PGP SIGNATURE-----
```

Y lo envía a Usuario2:

```bash
sad03@sad03:/ej$ scp firmado.asc sad02@10.0.2.12:/ej
The authenticity of host '10.0.2.12 (10.0.2.12)' can't be established.
ED25519 key fingerprint is SHA256:Hcru4rw8wZGiWuRbUovejoN/0pZYN9VC5rNl2Jcb/Rg.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '10.0.2.12' (ED25519) to the list of known hosts.
sad02@10.0.2.12's password: 
firmado.asc                                   100%  313     1.3MB/s   00:00 
```

Usuario2 lo abre y verifica:

```bash
sad02@sad02:/ej$ cat firmado.asc
-----BEGIN PGP SIGNED MESSAGE-----
Hash: SHA512

Nota confidencial, presupuesto 2028
-----BEGIN PGP SIGNATURE-----

iHUEARYKAB0WIQRmdkJg5q9SQVK+65UUoySH8eemGgUCaxMa6gAKCRAUoySH8eem
GtRIAPoCDoH4L9gzUauVgqc5TBJuieFEeYPIRwOTeN2i2S9GagEAjYI5Hl7hqJ4V
S4EutTRXwK+fiDNUHMPsNYkTEeBEKwk=
=JTjg
-----END PGP SIGNATURE-----
sad02@sad02:/ej$ gpg --verify firmado.asc
gpg: Firmado el vie 04 dic 2026 20:56:26 CET
gpg:                usando EDDSA clave 66764260E6AF524152BEEB9514A32487F1E7A61A
gpg: Firma INCORRECTA de "Juan" [total]
```
- Se detecta e identifica firma incorrecta.

## Tabla de claves

| Operación | Clave utilizada | ¿Quién la posee? | ¿Qué se consigue? |
|---|---|---|---|
| Cifrar el texto | Clave de sesión simétrica (AES), aleatoria y única por mensaje | Juan la genera al cifrar; viaja cifrada y solo Luis puede recuperarla | Confidencialidad con un algoritmo rápido, válido para cualquier tamaño |
| Cifrar la clave de sesión | Clave pública de Luis (subclave cv25519, `B7B84A2EF9A70E15`) | Luis la generó; Juan tiene una copia (es pública) | Solo Luis puede recuperar la clave de sesión, sin haber compartido ningún secreto previo |
| Firmar el mensaje | Clave privada de Juan (ed25519) | Solo Juan | Firma del hash SHA-512: autenticidad, integridad y no repudio |
| Descifrar la clave de sesión | Clave privada de Luis | Solo Luis | Recupera la clave de sesión y con ella el texto |
| Verificar la firma | Clave pública de Juan | Luis (copia verificada por huella) o cualquiera | Comprueba que lo firmó Juan y que no se ha modificado |

## Mejoras posibles

- Caducidad de las claves (en lugar de `never`), para limitar el impacto si una clave se compromete.
- Guardar el certificado de revocación (`~/.gnupg/openpgp-revocs.d/`) fuera de la máquina, para poder anular la clave si se pierde.
- Copia de seguridad de la clave privada exportada y protegida.
- Publicar las claves en un servidor de claves o mediante WKD, en lugar de intercambiarlas a mano.
- Verificación de huellas fuera de banda real (QR, teléfono) en lugar de comparar en el mismo canal.