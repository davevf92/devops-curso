1.  Su web pública (una aplicación Java, Spring Boot).
    Elegiría PaaS porque permite desplegar la aplicación sin tener que administrar directamente las máquinas virtuales ni instalar y parchear el sistema operativo.
    El proveedor administra la infraestructura y la plataforma subyacente. Yo soy responsable de la aplicación, sus datos, las dependencias y la configuración que me corresponde.
    AWS: AWS Elastic Beanstalk
    Azure: Azure App Service

2.  Una base de datos PostgreSQL con datos de alumnos.
IaaS => porque puedo intalar PostgreSQL como una maquina virtual, y aqui poder administrar los datos.
en este caso, yo soy el encargado de gestionar el Systema Operativo y los datos.

    AWS: Amazon EC2
    Azure: Azure Virtual Machines
pero, eligiria PaaS si es para una empresa pequeña, elegiría una base de datos gestionada. Así evito administrar una máquina virtual y delego en el proveedor buena parte del mantenimiento operativo, como las copias de seguridad, los parches del servicio y las opciones de alta disponibilidad.
AWS: Amazon RDS for PostgreSQL.
Azure: Azure Database for PostgreSQL.

Yo sigo siendo responsable de los datos, los usuarios y permisos, la configuración de seguridad, las consultas y el diseño de la base de datos.
3.  Un proceso que genera certificados en PDF cuando alguien termina un curso (unas 50 veces al día).
Elijo Serverless porque es una tarea que se ejecuta bajo demanda cuando un alumno termina un curso. Serverless permite ejecutar el código sin administrar servidores permanentemente y pagar según el uso.
El proveedor administra los servidores y el sistema operativo subyacente. Yo mantengo el código, las dependencias, los permisos y los datos. La duración y memoria de cada ejecución deben mantenerse dentro de los límites del servicio; en AWS Lambda, el máximo por ejecución es de 15 minutos.

    AWS: AWS Lamda
    Azure: Azure Functions

4.  Un proceso nocturno que recalcula estadísticas y puede repetirse si se interrumpe.
Elijo IaaS con instancias Spot, porque el proceso tolera interrupciones y puede reanudarse desde un punto guardado.
En esta solución el proveedor administra la infraestructura física, pero yo debo administrar el sistema operativo de la VM, el entorno de ejecución, el proceso y sus datos.
AWS: instancias Amazon EC2 Spot, iniciadas mediante una programación (por ejemplo, con Amazon EventBridge y un mecanismo de ejecución).
Azure: máquinas virtuales Azure Spot, iniciadas mediante una programación y automatización.
    
5.  El correo electrónico de la empresa.
    SaaS, el correo es una aplicación terminada que la empresa utiliza sin administrar los servidores ni la plataforma.
    El proveedor administra la aplicación y la infraestructura. La empresa debe gestionar usuarios, permisos, políticas de acceso y el uso seguro de la información.

    AWS: Amazon WorkMail
    Azure: Microsoft 365 / Exchange Online


• ¿Qué región elegirías para AWS y para Azure, y por qué? Ten en cuenta latencia, precio y servicios disponibles.
AWS-South America (Sao Paulo)
sa-east-1

- Es una región geográficamente cercana a Uruguay.
- Puede ofrecer menor latencia que regiones de Estados Unidos o Europa.
- Permite mantener los datos y servicios en Sudamérica.
- Tiene un catálogo amplio de servicios AWS.

Azure-Brazil South (Sao Paulo)
brazilsouth
- Está relativamente cerca de Uruguay.
- Es una región adecuada para alojar aplicaciones dirigidas al mercado sudamericano.
- Permite utilizar servicios de Azure como App Service y Azure Functions, sujeto a disponibilidad de cada característica.
- Facilita mantener los recursos principales en una ubicación geográfica cercana.

estos no son los que mejores precios ofrecen, pero, es de las mas cercanas y nos permite tener una buena altencia y una amplia gama de servicios, por temas de precios se puede valorar Virginia del norte (us-east-1) que suele ser una alternativa que vale la pena comparar por precio y disponibilidad de servicios


• ¿En cuál de las 5 necesidades usarías instancias spot y en cuál nunca? Justifícalo.
utilizaría instancias Spot únicamente para el procesamiento nocturno de estadísticas, porque es una tarea programada que puede tolerar interrupciones y reanudarse desde el último punto de procesamiento guardado. Esto permite aprovechar recursos de menor coste.Y nunca para la base de datos principal, porque es un componente crítico que necesita disponibilidad y estabilidad. Una interrupción podría afectar las operaciones de la aplicación.

• ¿Qué etiquetas pondrías a todos los recursos y cómo los agruparías en Azure?


asignaría las siguientes etiquetas a todos los recursos del proyecto, utilizando pares clave=valor:
Clave=Valor
proyecto=mate-y-codigo
entorno=prod
responsable=david

Según el recurso: 
componente=web
componente=bd
componente=certificados
componente=estadisticas
componente=correo

Por ejemplo:
- Aplicación web: componente=web
- Base de datos PostgreSQL: componente=bd
- Generación de certificados: componente=certificados
- Proceso de estadísticas: componente=estadisticas
- Servicio de correo: componente=correo

Agrupación de recursos en Azure
Utilizaría un grupo de recursos para producción:
rg-mateycodigo-prod

Dentro de este grupo organizaría los recursos correspondientes al entorno productivo:
- Azure App Service (aplicación web).
- Azure Database for PostgreSQL (base de datos).
- Azure Functions (generación de certificados).
- Recursos de cómputo y automatización para estadísticas.
- Recursos relacionados con el correo, si corresponde.



- Web-Prod: aplicación pública.
- Database-Prod: base de datos.
- Functions-Prod: generación de certificados y estadísticas.
- Monitoring: registros, métricas y alertas.

• ¿Qué presupuestos y alertas configurarías?
Elegiría el tipo de presupuesto dependiendo de qué aspecto del consumo necesito controlar.

**Presupuesto de costos (Cost Budget):**

Lo utilizaría para la aplicación web y la base de datos, estableciendo un importe mensual previsto y configurando alertas preventivas y alertas para tomar medidas cuando se alcancen determinados porcentajes del presupuesto.

**Presupuesto de uso (Usage Budget):**

Lo utilizaría para controlar el consumo de servicios como AWS Lambda, estableciendo límites de utilización, por ejemplo, en la cantidad de invocaciones o solicitudes. También configuraría alertas para detectar incrementos inesperados en el consumo.

De esta manera, podría controlar tanto el gasto económico como la utilización de los recursos de la infraestructura.



























Parte E — ¿Por qué el contenedor dice Alpine si mi máquina es Ubuntu?

Mi máquina utiliza Ubuntu 26.04 como sistema operativo, pero el comando docker run --rm alpine cat /etc/os-release ejecuta un contenedor creado a partir de la imagen Alpine. El contenedor tiene su propio sistema de archivos y espacio de usuario, por eso /etc/os-release muestra Alpine 3.25.1 y no Ubuntu.

Docker comparte el kernel de Linux del host, pero la imagen del contenedor aporta su propio entorno de usuario y sus herramientas. Por eso pueden ejecutarse aplicaciones basadas en distintas distribuciones dentro de contenedores en una misma máquina Linux.


Parte F:
davevf92@DESKTOP-EEI666K:~/devops-curso$ git log --oneline
487c601 (HEAD -> cierre-modulo-00, origin/cierre-modulo-00) Cierre del modulo 0: ejercicio practico
7796160 (origin/main, origin/HEAD, main) Merge pull request #2 from davevf92/Modulo-00
b860bd0 (origin/Modulo-00) Correcion del Readme
a4e727c Correcion del Readme
bebeaf9 Modulo 0 completado
6e03f80 Annadir evidencia de la leccion 0.4
0cd7370 Modulo 0: resumen de lecciones y evidencias
a62d143 README modulo 00
bc23d9b Correccion de Informacion Personal
e03bd25 Estructura inicial del repositorio del curso




Examen del Módulo 0
Sin mirar el curso ni Mi resumen. 15 preguntas, 1 punto cada una; aprobado con 12. En las de opción múltiple hay una respuesta correcta: indica la letra y explica en una línea por qué. Sin explicación, la pregunta vale medio punto.
Opción múltiple
1. ¿Qué describe mejor DevOps?
• b) Una cultura y un conjunto de prácticas que unen desarrollo y operaciones para entregar más rápido y con menos errores
Por qué: DevOps fomenta la colaboración, la automatización y la retroalimentación continua para entregar software de forma más frecuente y confiable.

2. En un equipo, cada commit se compila y se prueba automáticamente y queda listo para producción. La jefa de producto decide cuándo pulsar el botón que lo publica. ¿Qué practican?
• d) Entrega continua
Por qué: Cada cambio queda integrado, probado y preparado para producción, pero la publicación requiere una decisión o aprobación manual.


3. ¿Qué es la infraestructura como código?
• a) Describir servidores, redes y otros recursos en ficheros versionados en Git, en lugar de crearlos a mano
Por qué: La infraestructura se define mediante archivos que pueden versionarse, revisarse, reutilizarse y desplegarse de forma automatizada.


4. Una empresa quiere publicar su aplicación web sin tener que instalar ni parchear el sistema operativo. ¿Qué modelo le conviene?
• c) PaaS
Por qué: En PaaS el proveedor administra la plataforma y el sistema operativo, mientras el cliente se concentra en la aplicación y sus datos.


5. Tienes una VM en Amazon EC2. ¿Quién instala los parches de seguridad de su sistema operativo?
• d) Tú
Por qué: EC2 es IaaS: el proveedor administra la infraestructura física, pero el cliente administra el sistema operativo de la máquina virtual.


6. ¿Qué afirmación es correcta?
• a) Una región contiene varias zonas de disponibilidad, cada una con uno o más centros de datos independientes
Por qué: Las zonas de disponibilidad son ubicaciones aisladas dentro de una región y permiten diseñar servicios con mayor tolerancia a fallos.


7. Tienes un proceso de cálculo que tarda 6 horas y puede repetirse desde el principio si se interrumpe. Quieres que sea lo más barato posible. ¿Qué eliges?
• c) Instancias spot
Por qué: Las instancias Spot aprovechan capacidad sobrante a menor precio y son adecuadas para trabajos tolerantes a interrupciones.

8. Sobre el usuario raíz de AWS, ¿qué es correcto?
• c) Es la identidad dueña de la cuenta, con acceso total, y solo debe usarse para tareas que lo exigen
Por qué: La cuenta raíz tiene privilegios amplios, por lo que conviene protegerla y reservar su uso para tareas excepcionales.

9. Tienes un presupuesto de 5 USD en AWS y un servidor olvidado hace que el gasto llegue a 7 USD. ¿Qué ocurre?
• a) Recibes una alerta por email, pero el servidor sigue encendido y cobrando
Por qué: Los presupuestos normalmente notifican que se alcanzaron umbrales, pero no detienen automáticamente los recursos.


10. ¿Cuál es el orden correcto en Azure, de mayor a menor?
• c) Grupo de administración → suscripción → grupo de recursos → recurso
Por qué: Esa jerarquía permite organizar y administrar políticas, facturación y recursos desde niveles superiores hasta cada recurso.

11. En curl -sL https://aka.ms/..., ¿qué hace la opción -L?
• d) Sigue las redirecciones a otra dirección
Por qué: La opción -L indica a curl que siga las respuestas de redirección HTTP hasta llegar al destino.


Respuesta corta
12. ¿Qué diferencia hay entre cd ~ y cd -? Pon un ejemplo de cuándo usarías cada uno.
La diferencia radica hacia donde te dirige cada uno, cd ~ te dirige a la carpeta personal del usuario mientras que cd - te lleva al directorio anterior al que se esta trabajando. 
Por ejemplo cd ~, lo usaría para volver rápidamente a mi carpeta personal desde cualquier ubicación.
Por ejemplo cd -, si estoy en /home/usuario/proyecto y cambio a /var/log, puedo ejecutar cd - para volver a /home/usuario/proyecto. Es útil para alternar entre dos directorios.


13. Descubres que subiste a un repositorio público un fichero .env con una clave de acceso de AWS. Enumera en orden los pasos que das. Explica por qué borrar el fichero y hacer un commit nuevo no basta.
Lo primero que haria es, cambiar contrasennas de la base de datos,  generar nuevas keys y revocar las credenciales antiguas.
Reviso la actividad de la cuenta, para detectar usos no autorizados de esas credenciales.
Reviso la facturación y los recursos creados para detectar consumos o recursos inesperados.
Luego elimino el archivo de git, luego modificaria el gitignore para agregar .env, asi no se vuelve a subir este tipo de archivos.
luego, antes de hacer un nuevo commit compruebo que ya no se vaya a poder subir el archivo con:
git check-ignore -v .env
para comprobar que el gitignore me lo esta bloqueando y no lo vuelva a subir

Borrar el fichero y crear un commit nuevo no basta porque Git conserva los commits anteriores. La clave puede seguir visible en el historial del repositorio, aunque el archivo ya no aparezca en la última versión. Además, alguien pudo haber copiado la clave mientras estuvo publicada; por eso lo prioritario es revocarla y revisar la actividad de la cuenta.

14. En git log ves e03bd25 (origin/main), pero sabes que en GitHub ya fusionaste un Pull Request con más commits. ¿Por qué tu terminal no lo muestra y qué comando lo arregla?
Mi terminal lo sigue mostrando porque mi repositorio local tiene las referencias desactualizadas de la rama origin/main
y lo puedo solucionar utilizando 
git fetch origin
y luego 
git pull origin main

15. Explica con tus palabras, como en una entrevista, el modelo de responsabilidad compartida. Incluye un ejemplo en IaaS y otro en PaaS que muestren cómo cambia tu parte de responsabilidad.
El modelo de responsabilidad compartida, es la responsabilidad de cada parte que tiene sobre la seguridad y actualizacion del sistema operativo, los servicios y los datos sobre el servicio que se esta rentando. En IaaS, yo tengo responsabilidad sobre el Systema operativo, los datos y la aplicacion, mientras qeu el proveedor del servicio tiene la responsabilidad de la seguridad y estabilidad de la red fisica, del harware u los componentes. Mientras que en PaaS, yo me responsabilizo de la aplicacion y los datos, mientras qeu el proveedor de servicio se encarga del Sistema Operativo y todo lo demas