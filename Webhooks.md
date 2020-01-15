# Webhooks

Los Webhooks le permite suscribirse a ciertos eventos en Keynua.com. Cuando se actvia uno de estos eventos, enviaremos una peticion HTTP POST a la URL configurada del webhook.

## Peticion HTTP

#### cabeceras

- **Content-Type**

	`STRING` - El tipo de contenido de la peticion.

- **Host**

	`STRING` - El nombre de dominio o dirección IP. Siempre con el valor de `keynuya.com`.

* **X-Keynua-Webhook-Sig**

	`STRING` - Firma digital para el control de la manipulacion de la peticion.

* **X-Keynua-Webhook-Ts**

	`STRING` - Numero de millisegundos desde UNIX Epoch (01/01/1970) cuando se envio el evento.

* **X-Keynua-Webhook-Type**

	`STRING` - Nombre del evento emitido.

"X-Amzn-Trace-Id": "Root=1-5e1f5b4c-d3cbf52c5d8921cdb5490c9c",
"X-Forwarded-For": "3.92.74.184",
"X-Forwarded-Port": "443",
"X-Forwarded-Proto": "https",

#### cuerpo

* **type**

	`STRING` - Nombre del evento emitido.

* **accountId**

	`STRING` - Codigo de la cuenta propietaria del webhook.

* **payload**

	`OBJECT` - Datos del evento que varian segun el valor de `type`.


## Eventos

- ContractCreated
- ContractStarted
- ContractItemUpdated
- ContractFinished

### ContractCreated

Se emite cuando el contrato ha sido creado.

#### payload

* **contractId**

	`STRING` - Codigo del contrato.

* **reference**

	`NULL|STRING` - Referencia del contrato

* **title**

	`STRING` - Titulo del contrato

* **description**

	`STRING` - Descripcion del contrato

* **language**

	`STRING` - Idima del contrato

* **createdAt**

	`STRING` - Fecha de creacion del contrato

* **docCount**

	`INTEGER` - Cantidad de documentos que tiene el contrato. El valor es de 0 porque no puede ser calculado en este momento.

* **itemCount**

	`INTEGER` - Cantidad de items que tiene el contrato. El valor es de 0 porque no puede ser calculado en este momento.

* **userCount**

	`INTEGER` - Cantidad de usuarios que tiene el contrato

* **metadata**

	`OBJECT` - Metada del contrato

#### ejemplo
```json
{
	"type": "ContractCreated",
	"accountId": "00000000-0000-0000-0000-000000000000",
	"payload": {
		"contractId": "00000000-0000-0000-0000-000000000001",
		"reference": "",
		"title": "Mi primer webhook",
		"description": "Ejemplo de mi primer webhook",
		"language": "es",
		"createdAt": "2020-01-01T00:00:00.000Z",
		"docCount": 0,
		"itemCount": 0,
		"userCount": 1,
		"metadata": {}
	}
}
```

### ContractStarted

Se emite cuando el proceso de firma del contrato ha empezado.

#### payload

* **contractId**

	`STRING` - Codigo del contrato.

* **reference**

	`STRING` - Referencia del contrato.

* **title**

	`STRING` - Titulo del contrato.

* **language**

	`STRING` - Idima del contrato.

* **createdAt**

	`STRING` - Fecha de creacion del contrato.

* **startedAt**

	`STRING` - Fecha de inicio del proceso de firma del contrato.

* **docCount**

	`INTEGER` - Cantidad de documentos que tiene el contrato. El valor es de 0 porque no puede ser calculado en este momento.

* **itemCount**

	`INTEGER` - Cantidad de items que tiene el contrato. El valor es de 0 porque no puede ser calculado en este momento.

* **userCount**

	`INTEGER` - Cantidad de usuarios que tiene el contrato.

* **longCode**

	`STRING` - Código largo del contrato.

* **shortCode**

	`STRING` - Código corto del contrato para facilitar su identificación.

* **metadata**

	`OBJECT` - Metada del contrato

* **users**

	`ARRAY<OBJECT>` - Arreglo con la lista de los usuarios

	* **id**

		`INTEGER` - Idenfiticador del usuario para el contrato.

	* **name**

		`INTEGER` - Nombre del usuario.

	* **email**

		`NULL|STRING` - Correo del usuario.

	* **phone**

		`NULL|STRING` - Idenfiticador del usuario para el contrato.

	* **ref**

		`NULL|STRING` - Referencia del usuario.

	* **groups**

		`ARRAY<STRING>` - Arreglo con la lista de grupos que el usuario pertenece.

* **documents**

	`ARRAY<OBJECT>` - Arreglo con la lista de los usuarios

	* **name**

		`STRING` - Nombre del documento.

	* **type**

		`STRING` - Tipo del documento en formato MIME.

	* **size**

		`INTEGER` - Peso del documento en bytes.

	* **url**

		`INTEGER` - Link del documento. Expira en 24 horas.

#### ejemplo
```json
{
	"type": "ContractStarted",
	"accountId": "00000000-0000-0000-0000-000000000000",
	"payload": {
		"contractId": "00000000-0000-0000-0000-000000000001",
		"reference": "",
		"title": "Mi primer webhook",
		"language": "es",
		"createdAt": "2020-01-01T00:00:00.000Z",
		"startedAt": "2020-01-01T01:00:00.000Z",
		"docCount": 1,
		"itemCount": 14,
		"userCount": 1,
		"longCode": "1a2b3c4d5e6f7a8b9c0d1e2f3a4b5c6d7e8f9a0b1c2d3e4f5a6b7c8d9e0f1a2b",
		"shortCode": "123456",
		"metadata": {},
		"users": [
			{
				"id": 0,
				"name": "John Doe",
				"email": "example@keynua.com",
				"phone": null,
				"ref": null,
				"groups": [
					"signers"
				]
			}
		],
		"documents": [
			{
				"name": "sample.pdf",
				"type": "application/pdf",
				"size": 3028,
				"url": "https..."
			}
		]
	}
}
```

### ContractItemUpdated

Se emite cuando un elemento del contrato ha cambiado de estado. Los estados pueden ser:

- working
- success
- error

#### payload

* **contractId**

	`STRING` - Codigo del contrato.

* **reference**

	`NULL|STRING` - Referencia del contrato.

* **title**

	`STRING` - Titulo del contrato.

* **language**

	`STRING` - Idima del contrato.

* **description**

	`STRING` - Descripcion del contrato.

* **createdAt**

	`STRING` - Fecha de creacion del contrato.

* **startedAt**

	`STRING` - Fecha de inicio del proceso de firma del contrato.

* **docCount**

	`INTEGER` - Cantidad de documentos que tiene el contrato. El valor es de 0 porque no puede ser calculado en este momento.

* **itemCount**

	`INTEGER` - Cantidad de items que tiene el contrato. El valor es de 0 porque no puede ser calculado en este momento.

* **userCount**

	`INTEGER` - Cantidad de usuarios que tiene el contrato.

* **longCode**

	`STRING` - Código largo del contrato.

* **shortCode**

	`STRING` - Código corto del contrato para facilitar su identificación.

* **metadata**

	`OBJECT` - Metada del contrato

* **item**

	`OBJECT` - El elemento del contrato que ha cambiado de estado

	* **id**

		`INTEGER` - Idenfiticador del elemento para el contrato.

	* **refId**

		`STRING` - Id del elemento en el template utilizado.

	* **state**

		`STRING` - Estado del elemento.

	* **version**

		`INTEGER` - Version del elemento.

	* **stageIndex**

		`INTEGER` - Id de la etapa a la que pertence el elemento.

	* **type**

		`STRING` - Tipo del elemento.

	* **title**

		`STRING` - Titulo del elemento.

	* **value**

		`NULL|OBJECT` - Valor del elemento.

* **user**

	`NULL|OBJECT` - Usuario al que pertence el elemento modificado. Si el valor es `null` el elemento le pertenece a todos los usuarios.

	* **id**

		`INTEGER` - Idenfiticador del usuario para el contrato.

	* **name**

		`INTEGER` - Nombre del usuario.

	* **email**

		`NULL|STRING` - Correo del usuario.

	* **phone**

		`NULL|STRING` - Idenfiticador del usuario para el contrato.

	* **ref**

		`NULL|STRING` - Referencia del usuario.

	* **groups**

		`ARRAY<STRING>` - Arreglo con la lista de grupos que el usuario pertenece.

#### ejemplo
```json
{
	"type": "ContractItemUpdated",
	"accountId": "00000000-0000-0000-0000-000000000000",
	"payload": {
		"contractId": "00000000-0000-0000-0000-000000000001",
		"reference": null,
		"title": "Testing WH CC",
		"language": "es",
		"createdAt": "2020-01-01T00:00:00.000Z",
		"startedAt": "2020-01-01T01:00:00.000Z",
		"docCount": 1,
		"itemCount": 14,
		"userCount": 1,
		"longCode": "1a2b3c4d5e6f7a8b9c0d1e2f3a4b5c6d7e8f9a0b1c2d3e4f5a6b7c8d9e0f1a2b",
		"shortCode": "123456",
		"metadata": {},
		"item": {
			"id": 0,
			"refId": "signersemail",
			"state": "working",
			"version": 1,
			"stageIndex": 0,
			"type": "email",
			"title": "Mail de inicio de firma",
			"value": null
		},
		"user": {
			"id": 0,
			"name": "John Doe",
			"email": "example@keynua.com",
			"phone": null,
			"ref": null,
			"groups": [
				"signers"
			]
		}
	}
}
```

### ContractFinished

Se emite cuando el certificado ha concluido.

#### payload

* **contractId**

	`STRING` - Codigo del contrato.

* **reference**

	`NULL|STRING` - Referencia del contrato.

* **title**

	`STRING` - Titulo del contrato.

* **language**

	`STRING` - Idima del contrato.

* **createdAt**

	`STRING` - Fecha de creacion del contrato.

* **startedAt**

	`STRING` - Fecha de inicio del proceso de firma del contrato.

* **finishedAt**

	`STRING` - Fecha de finalización del proceso de firma del contrato.

* **docCount**

	`INTEGER` - Cantidad de documentos que tiene el contrato. El valor es de 0 porque no puede ser calculado en este momento.

* **itemCount**

	`INTEGER` - Cantidad de items que tiene el contrato. El valor es de 0 porque no puede ser calculado en este momento.

* **userCount**

	`INTEGER` - Cantidad de usuarios que tiene el contrato.

* **longCode**

	`STRING` - Código largo del contrato.

* **shortCode**

	`STRING` - Código corto del contrato para facilitar su identificación.

* **metadata**

	`OBJECT` - Metada del contrato

* **users**

	`ARRAY<OBJECT>` - Arreglo con la lista de los usuarios

	* **id**

		`INTEGER` - Idenfiticador del usuario para el contrato.

	* **name**

		`INTEGER` - Nombre del usuario.

	* **email**

		`NULL|STRING` - Correo del usuario.

	* **phone**

		`NULL|STRING` - Idenfiticador del usuario para el contrato.

	* **ref**

		`NULL|STRING` - Referencia del usuario.

	* **groups**

		`ARRAY<STRING>` - Arreglo con la lista de grupos que el usuario pertenece.

* **documents**

	`ARRAY<OBJECT>` - Arreglo con la lista de los usuarios

	* **name**

		`STRING` - Nombre del documento.

	* **type**

		`STRING` - Tipo del documento en formato MIME.

	* **size**

		`INTEGER` - Peso del documento en bytes.

	* **url**

		`INTEGER` - Link del documento. Expira en 24 horas.

#### ejemplo
```json
{
	"type": "ContractFinished",
	"accountId": "00000000-0000-0000-0000-000000000000",
	"payload": {
		"contractId": "00000000-0000-0000-0000-000000000001",
		"reference": null,
		"title": "Testing WH CC",
		"language": "es",
		"createdAt": "2020-01-01T00:00:00.000Z",
		"startedAt": "2020-01-01T01:00:00.000Z",
		"finishedAt": "2020-01-01T02:00:00.000Z",
		"docCount": 1,
		"itemCount": 14,
		"userCount": 1,
		"longCode": "1a2b3c4d5e6f7a8b9c0d1e2f3a4b5c6d7e8f9a0b1c2d3e4f5a6b7c8d9e0f1a2b",
		"shortCode": "123456",
		"metadata": {},
		"users": [
			{
				"id": 0,
				"name": "John Doe",
				"email": "example@keynua.com",
				"phone": null,
				"ref": null,
				"groups": [
					"signers"
				]
			}
		],
		"documents": [
			{
				"name": "sample.pdf",
				"type": "application/pdf",
				"size": 3028,
				"url": "https..."
			}
		]
	}
}
```
