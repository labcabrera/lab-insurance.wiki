= AWS Elastic Beanstalk

La forma más rápida de desplegar microservicios que he encontrado es utilizando AWS Elastic Beanstalk (siempre y cuando estos no requieran demasiada infraestructura).

Actualmente lo estoy utilizando para el servidor de configuración y el registro de eureka.

== Pasos

Una vez creado la aplicación en Beanstalk iremos a _Actions » Create environment_

Seleccionaremos el tipo _Web server_:

_Predefined configuration: java_
_Environment type: load balancing_

Después en la elección del _source_ subiremos manualmente el jar generado localmente (de momento en local no tengo montado nada de integración contínua)

La configuración de _deployment_ la dejamos como viene por defecto:

_Policy: rolling_
_Healthy threshold: ok_
_Ignore health check: false_
_Batch size: 30%_

En la informacion de entorno seleccionaremos el nombre. En este caso estoy utilizando `lab-insurance-${moduleName}`

Utilizo el mismo valor tanto para el nombre, la URL y la descripción.

No selecciono VPC (la configuración que tengo creada actualmente está mal y estos servicios carecen de infraestructura, de modo que con la configuración por defecto es suficiente).

En _Configuration details_ seleccionamos el tipo de instancia (t1.micro dado que es free tier y en desarrollo no queremos pagar demasiado).

Como tenemos _Spring Actuator_ en todos los proyectos utilizaremos la opción _Application health check url_ con el valor `application/health` (este es el valor de Spring Boot 2, antes carecía del prefijo `application`)

Seleccionamos el tamaño mínimo de disco (8Gb actualmente)

Dejamos el resto de opciones por defecto y avanzamos hasta la ventana de selección de variables de entorno.

En este punto mapearemos el puerto de nuestra aplicación al 80 para no tener que estar tocando la configuración de la VPC.

Para ello en nuestra configuración definimos:

----
server:
  port: ${PORT:12345}
----

De tal modo que utiliza la variable $PORT si no está definida o el valor por defecto cuando no lo está.

Finalmente seleccionamos el _instance profile_ y el _service role_ que ya tenemos creados previamente, revisamos si nuestra configuración es correcta y voila, si no nos hemos equivocado en ningún paso tendremos nuestra aplicación creándose y lista para ser invocada.