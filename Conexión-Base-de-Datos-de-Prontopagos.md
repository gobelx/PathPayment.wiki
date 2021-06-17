ProntoPagos se divide en dos herramientas que permiten al usuario interactuar con la red Stellar mediante  plataformas diferentes. 

**ProtoPagos Bot** está basado en el lenguaje de programación **JavaScript** el cual facilita la implementación de funciones complejas permitiendo una conexión con la red **Stellar** y posibilitando su uso a través de la aplicación de mensajería Telegram gracias a uso de librerías y dependencias.  

Fue creado en el entorno de desarrollo **NodeJs** que permite ejecutar el servidor de manera asíncrona gracias al motor **V8** de **Google**. 

**ProntoPagos Web** esta desarrollado bajo el lenguaje de programación **Python** que facilita la programación orientada a objetos permitiendo así que la web organice el código en clases que se relacionan entre si para cumplir las peticiones del usuario. 

Se utilizo el entorno de desarrollo **Visual Studio Code** que cuenta con soporte para controlar versiones de código gracias al git agilizando los procesos de programación.

Utiliza una conexión a una base de datos **PostGreSQL** en la cual se almacena el keystore, el directorio, la lista de activos de ProntoPagos, etc., mientras que las operaciones y transacciones se realizan mediante la conexión que permite la librería **Stellar-sdk** y el servidor **API Horizon** a la red Stellar.

Conexión a la base de datos: 

La conexión a la base de datos es utilizada por la aplicación para realizar el logueo del usuario, la búsqueda por directorio, operaciones de activos y transacciones entre los diferentes bancos registrados en PPG.


**Conexión a la Base de datos mediante JavaScript**

	Nombre: Base de Datos
	Descripción: PPG Bot
	Ejemplo: Conectar a la Base de Datos 

	const { Client} = requiere (‘pg’); 

	const connectionData = { 
		user: ‘root’;
		host: 1.1.1.1’,
		database: ‘ejemplo’.
		password: ‘abc123’,
		port: 5000,
	}
	const sql = new Client(connectionData)
	sql,connect(); module.exports = sql;

**------------------------------------------------------------------------------------------------------**

**Conexión a la Base de datos mediante Python**

	Nombre: Base de Datos
	Descripción: PPG Web
	Ejemplo: Conectar a la Base de datos 


	DATABASES = { 
		‘default’ : {
			‘ENGINE’ : ‘postgresql’,
			‘NAME’     : ‘ejemplo’ , 
			‘USER’     : ‘root’,
			‘HOST’     : ‘ 1.1.1.1’,
			‘PASSWORD’: ‘abc123’,
		}
	}