Como se mencionó anteriormente las dos principales herramientas que facilitan la interacción de la aplicación **ProntoPagos** con la red Stellar son la **API Horizon** y **Stellar SDK**.
 
**Horizon** es el servidor API que brinda **Stellar** y cumple con la función de ser la interfaz entre **Stellar Core** (plataforma de nodos de Stellar) y la aplicación de **ProntoPagos**, que permite realizar al usuario peticiones a la red de **Stellar** como: transacciones, verificación de estados de cuenta, consulta de activos, etc., **Horizon** genera registros sobre las solicitudes que se producen, si estas se crean de manera errónea emitirá una advertencia de forma predeterminada.

Para reducir la complejidad del software se utilizó **Horizon API** mediante el **SDK de Stellar** el cual cumple con la función de ser una API de capa de red para terminales **Horizon** y para el envío o consulta de transacciones a la instancia de **Stellar Horizon**. 



**Conexión con el servidor de Stellar Horizon mediante la API stellar-sdk. Lenguaje de Programacion JavaScript**

	Nombre: stellar-sdk
	Descripcion: Api de Stellar
	Ejemplo: Crear Confianza

**Conexión**

	const Stellar = require (“stellar-sdk”);
	var CONNECT = Stellar. Networks.Public;
	var url= https://horizon.stellar. org/;
	var server 0 new Stellar.Server (url);

**Crear confianza**

	const main = async () => { 
		const txOptions = { 
	   	  fee: await await server.fetchBaseFee(),
	   	  networkPassphrases: CONNECT
		};
	const sylAsset = new Stellar.Asset (asset_code, asset_issuer);
	const distributionAccount = await server.loadAccount(public_key);
	const changeTrustOpts = { 
	 	    asset: sylAsset,
	  	   limit: “900000000000.0000000”
	};
	Let transaction = new Stellar.TransactionBuilder(
	  	   distributionAccount,
	  	   txOptions
		).addOperation(Stellar.Operation.changeTrust(changeTrustOpts))
		   .setTimeout(TimeoutInfinete)
	 	  .build();
	Transaction.sign(Stellar.Keypair.gronSecret(secret_keypair));

**------------------------------------------------------------------------------------------------------**

**Conexión con el servidor de Stellar Horizon mediante la API stellar-sdk. Lenguaje de Programacion Python**

	Nombre: stellar-sdk
	Descripcion: Api de Stellar
	Ejemplo: Crear Confianza

	
**Conexión**

	#Función
	def transaccionEjemplo():

	Server = Server(horizon_url= “https:horizon-testnet.stellar.org”)
	llavesPrueba = {
		‘public’ : “ GRB2TWIVQHTYD2XFFTMH5TA5VCZR2JYQFOUKFXBW7ZSFQ255G63KIW”,
	“secrec” : “SDRCWACUFFR2CHJA45QT5BT4HNAV5SWIIOPKGRWL2YAZ6EHKG73ZHOME”
	}
	publicaReceptor = “GD77XTP3ETYGGWYZP2QW6XCIZ7TYZME4DB6J7X7SXKTVH5IREHE57BB”
	root_ keypair = Keypair.fromsecret(llavesPrueba[“secrec”]
	source_account = server.load_account(root_keypair.public_key)
	base_fee = server.fetch_base_fee()

**Construir Transaccion**

	Transaction = (
		TransactionBuilder(
		source_account = source_account,
		network_passphrase= Network.TESTNET_NETWORK_PASSPHRASE,
		base_fee = base_fee,
	)
		.add_text_memo(‘transferencia de prueba’)
		.append_payment_op(
			publicaReceptor,
			“9000000”,
			“BSS”,  #----> Código del Token
			“GBTJHYNN42AQMJSGTPB3AD4PMWY3AKDQ4EXYEFAXH2VY5RRBAT3EWW73F” #----> Cuenta del emisor de activo
		)
		.set_timeout(300)
		.build()
	)

**Firmar y enviar a Stellar** 

	transactions.sign(root_keypair)
	response = server.submit_transaction(transactions)
	return response