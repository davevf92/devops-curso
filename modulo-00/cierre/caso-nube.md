1.  Su web pública (una aplicación Java, Spring Boot).
    PaaS => Eligo un servicio PaaS porque me permite subir aplicaciones, y en este caso puedo desplegar Spring Boot.
    
    El responsable de parchear el sistema operativo es el proveedor, yo me encargo de las aplicaciones y los datos

    AWS: AWS Elastic Beanstalk
    Azure: Azure App Service

2.  Una base de datos PostgreSQL con datos de alumnos.
IaaS => porque puedo intalar PostgreSQL como una maquina virtual, y aqui poder administrar los datos.
en este caso, yo soy el encargado de gestionar el Systema Operativo y los datos.

    AWS: Amazon EC2
    Azure: Azure Virtual Machines

3.  Un proceso que genera certificados en PDF cuando alguien termina un curso (unas 50 veces al día).
Serverless => Genera un certificado cuando se termina un curso, es ideal para tareas bajo demanda
El proveedor se encarga de Parchear el Systema Operativo

    AWS: AWS Lamda
    Azure: Azure Functions

4.  Un proceso nocturno que recalcula estadísticas y puede repetirse si se interrumpe.
Serverless => Se pueden generar funciones programadas
El proveedor se encarga de Parchear el Systema Operativo

    AWS: AWS Lamda + EventBridge
    Azure: Azure Functions + Timer Trigger
    
5.  El correo electrónico de la empresa.
    SaaS => el correo es un servicio terminado que simplemente se utiliza
    El proveedor se encarga de Parchear el Systema Operativo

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

