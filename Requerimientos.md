En esta página se definen todos los requerimientos que se necesitan para el buen funcionamiento de nuestra appi.

## Crear cuenta
El actor podra crear una cuenta para poder ser un usuario dentro de la aplicacion.

Flujo normal

## Iniciar Sesión
El usuario debe ser capaz de ingresar sus credenciales para darle acceso al sistema, de estar registrado se le dará acceso, de lo contrario se le negara y el sistema desplegará un mensaje de error de que el usuario no existe o sus credenciales están incorrectas.
Actores: Usuario registrado en la aplicacion.

Flujo Normal:
1. El sistema pide que ingresen los campos de usuario y sontraseña.
2. El actor ingresa sus credenciales en los campos correspondientes, usuario y contraseña.
3. El sistema verifica que las informacion es correcta.
4. El sistema da acceso a la aplicacion.
5. El usuario es redirigido a la pagina de inicio.


## Cerrar Sesión 
El usuario cierra su sesión activa en la aplicación, el sistema debe de cerrar dicha actividad y redirigir al usuario a la página de iniciar sesión. De no poder cerrar la sesión de manera correcta el sistema desplegará un mensaje de que ocurrió un error y volverá a intentar.

Flujo normal 
1. El usuario pide a la app que cierre la sesion.
2. El sistema procede a cerrar la sesion.
3. El usuario es redirigido a la pagina de iniciar sesion.


## Registrar límite
El usuario registrará un estimado de lo que quiere gastar como límite, una vez que se empieza a acercar a dicho límite la aplicación desplegará una alerta avisando al usuario que se acerca a su limite establecido, si dicho limite se llega o lo sobrepasa la aplicación desplegará un mensaje de advertencia donde se estipula "Has rebasado tu límite definido, se mas cuidadoso con tus gastos"

Flujo normal
1. El sistema le pide al usuario que ingrese el monto como limite.
2. El usuario ingresa el monto. 
3. El usurio guarda el monto.
4. El sistema registra el monto.


## Registrar ingresos
El usuario debe de registrar sus ingresos con una categoria, una breve descripcion (opcional) y fecha.

Flujo normal
1. El sistema le pide al usuario que ingrese el monto de sus ingresos.
2. El usuario ingresa el monto.
3. El usuario guarda el monto.
4. El sistema guarda el monto ingresado.

## Definir plan de gastos 
El usuario define un plan para llevar un registro de los gastos que hace por dia.

Flujo normal
1. El sistema le pide al usuario que ingrese un egreso a registrar.
2. El usuario lo registra.
3. El sistema le pregunta al usuario si desea registrar otro egreso.
4. Si el usuario desea registrar otro egreso, vuelve al paso 1.
5. El sistema guarda el plan de gastos.

## Generar tabla de consumos
La aplicacion genera una tabla para dar una retroalimentacion visual de los gastos e ingresos que se registraron dentro de la aplicacion. 

Flujo normal
1. El usuario le pide al sistema la tabla de consumos.
2. El sistema muestra la tabla de consumos.

## Registrar egresos
El usuario debe de registrar sus egresos con una categoria, una breve descripcion (opcional) y fecha.

Flujo normal
1. El sistema le pide al usuario que ingrese el monto de sus egresos.
2. El usuario ingresa el monto.
3. El usuario guarda el monto.
4. El sistema guarda el monto ingresado.

## Registrar ahorro ideal por mes
El usuario registrara un monto a cumplir como meta a fin de mes.

Flujo normal
1. El sistema le pide al asuario que ingrese el monto ideal a ahorrar.
2. El usuario ingresa el monto.
3. El usuario guarda el monto.
4. El sistema guarda el monto.


