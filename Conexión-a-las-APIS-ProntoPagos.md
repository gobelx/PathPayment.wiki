Las APIS que permiten el funcionamiento del PPG Bot son: **KeyStore** la cual es una billetera que almacena una clave secreta cifrada permitiendo al usuario realizar el login encriptando su contraseña de forma segura.

Por otro lado la API **Stellar-hd-wallet**  ofrece métodos que facilitan la creación de billeteras de claves de Stellar y por último la **node-telegrambot-api** que permite el recibir mensajes de los usuarios y darles respuesta.




**Conexion con las APIS**

**Conexion con la API Keystore**

**Ejemplo: Crear una keystore a partir de la keypair y una contraseña**

	Nombre: stellar-keystore
	Descripcion: Api de Keystore
	
**Conexión**

	const StellarKeystore = require (‘stellar-keystore’);
	async function main(){
	var pass= 123;
	var keypair = “Colocar keypair”
	var keystore = await StellarKeystore.StellarKeystore.prototype.create(pass, keypair);
	}

**Obtener el Keypair a partir del Keystore**

	const StellarKeystore = require (‘stellar-keystore’);
	async function main(){
	var pass= 123;
	var keystore = “Colocar keystore”
	var keystore = await StellarKeystore.StellarKeystore.prototype.keypair(pass, keystore);
	}

**------------------------------------------------------------------------------------------------------**

**Ejemplo: Crear una Billetera**

	Nombre: stellar-hd-wallet
	Descripción: Api de creación de billeteras HD de Stellar

**Conexión**

	var StellarHDWallet = require(‘stellar-hd-wallet’); ---> Generar Billetera
	var frase = StellarHDWallet.generateMnemonic(); ---> Generar Frase 
	var wallet= StellarHDWallet.fromMnemonic(frase); ---> Obtener la wallet mediante la frase
	var keypair = wallet.getKeypair(0); ---> Obtener el keypair de la primera derivacion desde la wallet.

**------------------------------------------------------------------------------------------------------**

**Ejemplo: Enviar un mensaje con un botón de Telegram.**

	Nombre: node-telegram-bot-api
	Descripcion: Api de Telegram

**Conexión**

	const TelegramBot = require(‘node-telegram-bot-api’);
	var token = ‘Colocar el token del bot’;
	const bot = new TelegramBot (token, { polling : true});
	const telegram = Colocar Id de telegram (int)
	const text = Colocar mensaje a enviar (string)
	const bt = {
		reply markup : { 
			inline keyboard : [
				[
					{ 
						Text: ‘Mensaje del botón,
						Callback_data: ‘Callback del boton’
					}
				]
			]
		},
			parse_mode: “HTML”
	};

	bot.sendMessage (telegram , text, btn);

**El Botón es de tipo Array, se puede insertar tanto inline_keyboard como keyboard**