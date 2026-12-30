# HTB Starting Point: Oopsie

## Resumen
[Máquina Linux de nivel inicial en HackTheBox (Starting Point). La cadena completa: manipulación de cookies para escalar privilegios de aplicación, information disclosure para obtener un ID de administrador, subida de archivo PHP para ejecución remota de código, credenciales expuestas en código fuente, y escalada a root abusando de una variable de entorno mal configurada en un binario SUID.]

## Reconocimiento
[Escaneo de puertos y servicios con nmap para identificar la aplicación web expuesta.]

## Explotación
### 1. Manipulación de cookies
[La aplicación usa una cookie de rol (role) sin validar en el servidor. Cambiando su valor se escala de usuario normal a un nivel con más permisos dentro de la app.]

### 2. Information disclosure
[Con el acceso elevado, un endpoint expone el ID interno del usuario administrador — dato que no debería ser visible, pero que la aplicación entrega sin control de acceso.]

## 4. Subida de archivo malicioso -> RCE
[El panel de subida de imágenes no valida correctamente el tipo de archivo. Subiendo un archivo PHP disfrazado de imagen se logra ejecución remota de código en el servidor.]

## 5. Credenciales en código fuente
[Revisando los archivos de configuración de la aplicación (db.php) aparecen credenciales en texto plano, que dan acceso SSH al usuario robert.]

## 6. Escalada a root
[El usuario robert puede ejecutar un binario SUID (bugtracker) que llama a otro programa sin especificar su ruta completa. Manipulando la variable PATH para que apunte primero a un binario propio con el mismo nombre, se consigue ejecución como root (PATH hijacking).]

## Lección clave
[Nunca confíes en datos del lado del cliente (cookies) para control de acceso, valida tipo de archivo real (no solo extensión) en cualquier subida, y nunca uses rutas relativas en binarios con permisos SUID.]