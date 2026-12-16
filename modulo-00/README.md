# Módulo 0 · Introducción y entorno

## 0.1 Qué es DevOps
DevOps no es una herramienta, es una cultura, un modo de trabajo, une el trabajo entre desarrollo y operaciones, agiliza el proceso de entrega automatizando a través de script o pipelines las tareas de publicación para llevar el software a producción.
## 0.2 Qué es la nube
 La nube es el servicio que se brinda, donde se pone a disposicion de uno, servidores, bases datos y redes en internet, donde se paga por uso, dependiendo de lo que requieras, si necesitas un servicio PaaS donde solo necesitas subir tus apps, o si requieres de un IaaS para montar todo un sistema, dependiendo de los que requieras y de lo que actives haces tus pagos. Existen varios tipos de servicios donde se diferencian fundamentalmente el quien tiene la responsabilidad de su mantenimiento y puesta en función, donde se comparten las distintas responsabilidades. De manera general, Las responsabilidades físicas y de conexión están gestionades por el proveedor del servicio, mientras que los datos por uno mismo. IaaS, es donde se nos renta el espacio, para la publicación de Sistemas, aplicaciones y datos; aca, uno tiene la responsabilidad de proteger y mantener estos datos y el sistema, mientras que el proveedor, se encarga del harware, la red física y las virtualizaciones. Está también la PaaS, en esta tenemos la responsabilidad de gestionar los datos y las aplicaciones mientras el proveedor se encarga de gestionar el resto incluyendo el sistema operativo. SaaS, aquí nuestra función, nuestra gestión esta basada en el uso y en los datos, mientras qeu el proveedor se encarga de todo. Por último tenemos Serverless, en esta nos encargamos de la gestión del código de la función y el proveedor de servicio de todo y escala a cero. Las regiones y las zonas son ubicaciones para los centros de datos, de manera general tenemos las regiones, donde se hace referencia a las ubicaciones geográficas donde el o los proveedores cloud tienen varios centros de datos y zonas diponibles; mientras que una zona es una ubicación física que contiene uno o mas centros de datos.
## 0.3 Entorno
Se estuvo realizando la apertura de las cuentas AWS y Azure cloud, dentro de estas se estuvo realizando las configuraciones de seguridad de dos pasos y las configuraciones de presupuestos.
Creación del perfil en Docker y las instalaciones de las diferentes herramientas:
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
Description:    Ubuntu 26.04.1 LTS
Release:        26.04
