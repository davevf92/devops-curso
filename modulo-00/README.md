# Módulo 0 · Introducción y entorno

## 0.1 Qué es DevOps
(tu respuesta de entrevista corregida)
DevOps no es una herramienta, es una cultura, un modo de trabajo, elimina lo que es el enlace entre lo que es los desarrolladores y los de operaciones, agiliza el proceso de entrega automatizando a traves de script o pipelines las tareas de publicacion.Evita las largas demoras en aprobaciones por un superior u otro departamento, realiza las pruebas, validaciones y publica en el acto.

## 0.2 Qué es la nube
(IaaS / PaaS / SaaS, regiones y zonas, responsabilidad compartida)
La nube es el espacio donde se brindan servicios, rentan los servidores o servicios a clientes para sus Sistemas, aplicaciones o almacenes de datos. Existen varios tipos de servicios donde se diferencias fundamentalmente el quien tiene la responsabilidad de su mantenimiento y puesta en funcion, donde se comparten las distintas responsabilidades. De manera general, Las responsabilidades fisicas y de conexion estan gestionades por el proveedor del servicio, mientras que los datos por uno mismo. IaaS, es donde se nos renta el espacio, para la publicacion de Sistemas, aplicaciones y datos; aca, uno tiene la responsabilidad de proteger y mantener estos datos y el sistema, mientras que el proveedor, se encarga del harware, la red fisica y las virtualizaciones. Esta tambien la PaaS, en esta tenemos la responsabilidad de gestionar los datos y las aplicaciones mientras el proveedor se encarga de gestionar el resto incluyendo el sistema operativo. SaaS, aqui nuestra funcion, nuestra gestion esta basada en el uso y en los datos, mientras qeu el proveedor se encarga de todo. Por ultimo tenemos Serverless, en esta nos encargamos de la gestion del codigo de la funcion y el proveedor de servicio de todo y escala a cero. Las regiones y las zonas son ubicaciones para los centros de datos, de manera general tenemos las regiones, donde se hace referencia a las ubicaciones geograficas donde el o los proveedores cloud tienen varios centros de datos y zonas diponibles; mientras que una zona es una ubicacion fisica que contiene uno o mas centros de datos.
## 0.3 Entorno
(qué instalaste y versiones, sin datos personales)
Se estuvo realizando la apertura de las cuentas AWS y Azure cloud, dentro de estas se estuvo realizando las configuraciones de seguridad de dos pasos y las configuraciones de presupuestos.
Creacion del perfil en Docker y las instalaciones de las diferentes herramientas:
AWS
aws-cli/2.44.1 Python/3.14.10 Linux/6.18.58.1-microsoft-standard-WSL2 exe/x86_64.ubuntu.26

AZURE
  "azure-cli": "2.94.1",
  "azure-cli-core": "2.94.1",
  "azure-cli-telemetry": "1.1.0"

GIT
git version 2.53.0

VisualStudioCode
1.151.0 b0a88f1ae0e77a6c2f8c67a67ff4f514ab307a97 x64

Docker
Docker version 29.10.1, build c48360f

UBUNTU