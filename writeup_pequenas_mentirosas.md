# 🕵️ Writeup – Máquina *Pequeñas Mentirosas*

> **Objetivo:** obtener acceso inicial y escalar privilegios a `root` en el host `172.17.0.2`.  
> **Notas:** sin imágenes ni conclusión; cada comando incluye explicación de banderas/argumentos.

---

## 1) Reconocimiento (Nmap)

**Comando**
```bash
nmap -sS -sV -sC -p- -n 172.17.0.2
```

**Explicación**
- `-sS`: **SYN scan** (semi-abierto). Envía paquetes SYN y deduce estado por la respuesta (SYN/ACK=abierto, RST=cerrado). Es rápido y discreto comparado con `-sT`.
- `-sV`: **detección de versiones**. Tras detectar puertos abiertos, envía *probes* para identificar producto/versión (ej. “OpenSSH 9.2p1”).
- `-sC`: ejecuta **scripts NSE por defecto** (detección banner, info básica, comprobaciones seguras).
- `-p-`: **todos los puertos TCP** (1–65535). Evita perder servicios en puertos no estándares.
- `-n`: **no resolver DNS** (acelera en laboratorios sin necesidad de nombres).
- `172.17.0.2`: **objetivo**.

**Resultado esperado**  
Servicios expuestos en `22/tcp (SSH)` y `80/tcp (HTTP/Apache)`.

---

## 2) Enumeración Web

**Acceso al sitio**
```bash
xdg-open http://172.17.0.2/
```
- Abre la página principal para inspección manual. En este caso, aparece una pista del tipo “encuentra la clave para A en los archivos”.

**Descubrimiento de rutas/archivos (Gobuster)**
```bash
gobuster dir -u http://172.17.0.2 \
  -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt \
  -x php,html,txt
```

**Explicación**
- `dir`: modo de **descubrimiento de directorios/archivos** por diccionario.
- `-u http://172.17.0.2`: **URL objetivo**.
- `-w <wordlist>`: **diccionario** de nombres a probar (a mayor tamaño, más hallazgos y más tiempo).
- `-x php,html,txt`: añade **extensiones** para forzar existencia de archivos (`.php`, `.html`, `.txt`).
- *(opcional)* `-t 20`: **hilos concurrentes**; subir si el host responde bien.

**Observación**  
Si solo aparece `index.html` y `server-status` (403), es probable que la vía real sea credenciales/SSH.

---

## 3) Ataque de contraseña a SSH (Hydra)

**Fuerza bruta con usuario fijo**
```bash
hydra -l spencer -P /usr/share/wordlists/rockyou.txt ssh://172.17.0.2 -f -t 4
```

**Explicación**
- `-l spencer`: **usuario** objetivo.
- `-P rockyou.txt`: **diccionario de contraseñas** (una por línea).
- `ssh://172.17.0.2`: indica **módulo de servicio** (`ssh`) y **host**; Hydra asume puerto 22 (se puede forzar con `-s 22`).
- `-f`: **detener al primer acierto**, ahorra tiempo.
- `-t 4`: **4 hilos** concurrentes (prudente para no saturar un host frágil).

**Variantes**
- Varios usuarios: `-L users.txt` (ej. `admin`, `root`, `a`, `spencer`).
- Limitar intentos por conexión (si hay rate limit), bajar `-t` o usar `-W` (timeout de espera entre intentos).

**Resultado esperado**  
Credenciales válidas para `spencer` (ej. `spencer:password1`).

---

## 4) Acceso inicial por SSH

**Conexión**
```bash
ssh spencer@172.17.0.2
```

**Puntos clave**
- En el primer acceso, SSH pedirá confirmar la **huella** (fingerprint) del host → responder `yes`.
- Introducir la **contraseña** encontrada por Hydra.
- Verificar contexto:
```bash
whoami
hostname
id
```

---

## 5) Enumeración local del sistema

**Listar usuarios**
```bash
cat /etc/passwd
```
- Muestra entradas con formato `usuario:x:UID:GID:comentario:home:shell`.
- **UID ≥ 1000** suelen ser cuentas humanas (`spencer`, `a`, …).
- Interesa localizar posibles objetivos (p. ej., `a`) y sus **directorios home**.

**Comprobar permisos sudo**
```bash
sudo -l
```
- Lista **comandos permitidos vía sudo** para el usuario actual.
- Si aparece algo como:
  ```
  (spencer) NOPASSWD: /usr/bin/python3
  ```
  significa que `spencer` puede ejecutar **/usr/bin/python3 como root sin contraseña** (configuración peligrosa).

---

## 6) Escalada de privilegios (sudo + Python)

**Abusar sudoers mal configurado**
```bash
sudo /usr/bin/python3 -c 'import os; os.system("/bin/sh")'
```

**Explicación**
- `sudo`: ejecuta el binario con **privilegios elevados** según políticas de sudoers.
- `/usr/bin/python3`: **intérprete** autorizado en sudoers.
- `-c '...'`: ejecuta un **one-liner** de Python.
- `os.system("/bin/sh")`: invoca una **shell**; al correr bajo `sudo`, la shell resultante corre como **root**.

**Validar el nuevo contexto**
```bash
whoami
id
```
- Debe devolver `root` y `uid=0`.

**Mejorar TTY (opcional)**
```bash
python3 -c 'import pty; pty.spawn("/bin/bash")'
```
- Asigna un **pseudo-terminal interactivo** (historial, atajos, señales).

---

## 7) Notas y pequeñas variantes

**Nmap rápido (si quieres priorizar velocidad)**
```bash
nmap -F -sV -n 172.17.0.2
```
- `-F`: escanea solo **puertos frecuentes**.

**Gobuster con más hilos (si el host aguanta)**
```bash
gobuster dir -u http://172.17.0.2   -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt   -x php,html,txt -t 20
```

**Hydra con puerto explícito**
```bash
hydra -l spencer -P /usr/share/wordlists/rockyou.txt -s 22 -t 4 -f 172.17.0.2 ssh
```

**SSH con clave privada (si aparece una `id_rsa`)**
```bash
ssh -i id_rsa spencer@172.17.0.2
```
