# HTB Starting Point: Vaccine

## Resumen
Máquina Linux de nivel inicial en HackTheBox (Starting Point). La cadena completa: credenciales FTP anónimas para obtener un backup.zip protegido, crackeo de contraseña con John y rockyou.txt, acceso de administrador con hash MD5 crackeado, SQL injection en PostgreSQL mediante sqlmap (stacked queries) para obtener una reverse shell como postgres, y escalada a root abusando de sudo mal configurado sobre /bin/vi.

## Reconocimiento
Escaneo de puertos y servicios con nmap para identificar los servicios expuestos (FTP y el panel web).

## Explotación

### 1. Acceso FTP anónimo
El servidor permite login FTP sin autenticación, exponiendo un archivo backup.zip protegido con contraseña.

### 2. Crackeo del ZIP
Usando John the Ripper con la wordlist rockyou.txt se obtiene la contraseña del backup.zip, que contiene el código fuente de la aplicación web.

### 3. Crackeo del hash de login
Dentro del código fuente aparece un hash MD5 de la contraseña de administrador. Se crackea con John/rockyou para obtener acceso al panel de login.

### 4. SQL injection con sqlmap
El panel de administrador es vulnerable a SQL injection sobre PostgreSQL. Usando sqlmap con stacked queries se obtiene un os-shell, y desde ahí una reverse shell como el usuario postgres.

### 5. Escalada a root
El usuario tiene permisos de sudo mal configurados sobre /bin/vi para editar pg_hba.conf. Desde vi, usando el comando `:!bash`, se obtiene una shell como root.

## Lección clave
El acceso anónimo a servicios como FTP sigue siendo una puerta de entrada común, las contraseñas reutilizadas o con hashes débiles (MD5) son triviales de crackear con diccionarios conocidos, y dar permisos de sudo sobre editores de texto (vi, vim, nano) sin restricciones es equivalente a dar shell completa como root.