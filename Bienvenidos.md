**Bienvenidos**

Prontopagos es una billetera exchance que surge de la idea de realizar pagos de productos y servicios de manera rápida y sencilla. Inicio sus operaciones en el mundo de las Criptomonedas (Bitcoin, Etherum, etc) donde posteriormente conoce la red Stellar que permite convertir cualquier objeto del mundo real o digital en un activo abriendo un mundo de posibilidades entre los usuarios.

A continuación se presenta la documentación de carácter privado y técnico de ProntoPagos con el objetivo de explicar conceptos y ejemplos claves del proyecto que responden a preguntas relevantes para que futuros desarrolladores puedan tener una visión clara de la estructura de la aplicación.


 **Conexión a la red Stellar** 

Para utilizar la red Stellar es necesaria la API HTTP llamada Horizon esta se encarga de almacenar y recibir los datos producidos por la red Stellar para poder ser utilizadas por la billetera ProntoPagos mediante peticiones web. Además, se utiliza Stellar SDK que facilita el desarrollo del software gracias a las herramientas y funciones que brinda.  [(Ver más)](https://gitlab.com/papayagroup20/prontopago/-/wikis/Conexi%C3%B3n-a-la-red-Stellar)

**Conexión a las APIS**

ProntoPagos utiliza APIS que permiten el uso de funciones, subrutinas, definiciones y protocolos de distintas librerías. Las APIS utilizadas en la aplicación son: KeyStore, Stellar-hd wallet, Node-telegram-bot-api. [(Ver más)](https://gitlab.com/papayagroup20/prontopago/-/wikis/Conexi%C3%B3n-a-las-APIS-ProntoPagos)


**Documentacion del Codigo PPG Bot**

En este apartado se explica la documentación del código con el cual fue desarrollado ProntoPagos Bot, analizando las funciones y las operaciones que se utilizan para realizar las peticiones a la red Stellar. 

-Funcion de Activos [(Ver mas)](https://gitlab.com/papayagroup20/prontopago/-/wikis/Documentacion-del-Codigo-PPG-Bot/Funci%C3%B3n-de-Activos) -Funcion de Logins [(Ver mas)](https://gitlab.com/papayagroup20/prontopago/-/wikis/Documentacion-del-Codigo-PPG-Bot/Funci%C3%B3n-de-Logins) -Funcion de Mensajes [(Ver mas)](https://gitlab.com/papayagroup20/prontopago/-/wikis/Documentacion-del-Codigo-PPG-Bot/Funci%C3%B3n-de-Mensajes) -Funcion de Mercado [(Ver mas)](https://gitlab.com/papayagroup20/prontopago/-/wikis/Documentacion-del-Codigo-PPG-Bot/Funci%C3%B3n-de-Mercado) 

-Funcion de Registro [(Ver mas)](https://gitlab.com/papayagroup20/prontopago/-/wikis/Documentacion-del-Codigo-PPG-Bot/Funci%C3%B3n-de-Registro) -Funcion de Usuario[(Ver mas)](https://gitlab.com/papayagroup20/prontopago/-/wikis/Documentacion-del-Codigo-PPG-Bot/Funci%C3%B3n-de-Usuario)-Operacion Authxdr[(Ver mas)](https://gitlab.com/papayagroup20/prontopago/-/wikis/Documentacion-del-Codigo-PPG-Bot/Operacion-Authxdr) -Operacion de Balance[(Ver mas)](https://gitlab.com/papayagroup20/prontopago/-/wikis/Documentacion-del-Codigo-PPG-Bot/Operacion-de-Balance)

-Operacion de Compra[(Ver mas)](https://gitlab.com/papayagroup20/prontopago/-/wikis/Documentacion-del-Codigo-PPG-Bot/Operaci%C3%B3n-de-Compra)-Operacion de Confianza[(Ver mas)](https://gitlab.com/papayagroup20/prontopago/-/wikis/Documentacion-del-Codigo-PPG-Bot/Operaci%C3%B3n-de-Confianza) -Operacion de Pago[(Ver mas)](https://gitlab.com/papayagroup20/prontopago/-/wikis/Documentacion-del-Codigo-PPG-Bot/Operaci%C3%B3n-de-Pago) -Operacion de Solicitud[(Ver mas)](https://gitlab.com/papayagroup20/prontopago/-/wikis/Documentacion-del-Codigo-PPG-Bot/Operaci%C3%B3n-de-Solicitud)


-Operacion de Transferencia[(Ver mas)](https://gitlab.com/papayagroup20/prontopago/-/wikis/Documentacion-del-Codigo-PPG-Bot/Operaci%C3%B3n-de-Transferencia)

**Documentacion del Codigo PPG Web**

En esta sección se detallaran las funciones y operaciones con las cuales trabaja ProntoPagos Web para comunicarse con la red Stellar y cumplir con las peticiones que realiza el usuario. 

-Función Balance [(Ver mas)](https://gitlab.com/papayagroup20/prontopago/-/wikis/Documentacion-del-Codigo-PPG-Web/Funciones-de-Balance) -Función Comercio [(Ver mas)](https://gitlab.com/papayagroup20/prontopago/-/wikis/Documentacion%20del%20Codigo%20PPG%20Web/Comercio)-Función Deposito [(Ver mas)](https://gitlab.com/papayagroup20/prontopago/-/wikis/Documentacion%20del%20Codigo%20PPG%20Web/Deposito)


-Función General [(Ver mas)](https://gitlab.com/papayagroup20/prontopago/-/wikis/Documentacion%20del%20Codigo%20PPG%20Web/General)-Función Retiros [(Ver mas)](https://gitlab.com/papayagroup20/prontopago/-/wikis/Documentacion%20del%20Codigo%20PPG%20Web/Retiros)-Función Transferencia [(Ver mas)](https://gitlab.com/papayagroup20/prontopago/-/wikis/Documentacion%20del%20Codigo%20PPG%20Web/Transferencia)

**Funcionamiento y conexión a la base de datos de ProntoPagos**

ProntoPagos es una herramienta que facilita la comunicación directa entre el usuario y la red Stellar, permitiendo la conversión y el intercambio de todas las representaciones digitales de dinero. Además utiliza una base de datos propia desarrollada en PostGreSql donde se almacenan únicamente información de la aplicación. [(Ver más)](https://gitlab.com/papayagroup20/prontopago/-/wikis/Funcionamiento-y-Conexi%C3%B3n-a-la-Base-de-Datos-de-ProntoPagos)


**Protocolos SEP** 

Los **Protocolos SEP** son reglas o archivos que le permiten a **ProntoPagos** representar a los usuarios en la red **Stellar**.

-Protocolo Sep-0001[(Ver mas)](https://gitlab.com/papayagroup20/prontopago/-/wikis/Protocolos-SEP/Protocolo-Sep-0001) -Protocolo Sep-0006[(Ver mas)](https://gitlab.com/papayagroup20/prontopago/-/wikis/Protocolos-SEP/Protocolo-Sep-0006) -Protocolo Sep-0010[(Ver mas)](https://gitlab.com/papayagroup20/prontopago/-/wikis/Protocolos-SEP/Protocolo-Sep-0010) -Protocolo Sep-0024[(Ver mas)](https://gitlab.com/papayagroup20/prontopago/-/wikis/Protocolos-SEP/Protocolo-Sep-0024)
