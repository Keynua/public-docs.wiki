# Webhooks

Webhooks allows you to subscribe to certain events on Keynua.com. When one of these events is triggered, we will send an HTTP POST request to the configured webhook URL.

## HTTP request

#### headers

- **content-type**

`STRING` - The content type of the request. Always with the value `application / json`.

* **x-keynua-webhook-sig**

`STRING` - Digital signature to control the manipulation of the request.

* **x-keynua-webhook-ts**

`STRING` - Number of milliseconds since UNIX Epoch (01/01/1970) when the event was sent.

* **x-keynua-webhook-type**

`STRING` - Name of the emitted event.

#### Body

* **type**

`STRING` - Name of the emitted event.

* **accountId**

`STRING` - Code of the account that owns the webhook.

* **payload**

`OBJECT` - Event data that varies according to the value of` type`.

## Events

- ContractCreated
- ContractStarted
- ContractItemUpdated
- ContractFinished

### ContractCreated

Issued when the contract has been created.

#### payload

* **contractId**

`STRING` - Contract code.

* **reference**

`NULL | STRING` - Contract reference

* **title**

`STRING` - Contract title

* **description**

`STRING` - Contract description

* **language**

`STRING` - Idima of the contract

* **createdAt**

`STRING` - Contract creation date

* **docCount**

`INTEGER` - Number of documents that the contract has. The value is 0 because it cannot be calculated at this time.

* **itemCount**

`INTEGER` - Quantity of items that the contract has. The value is 0 because it cannot be calculated at this time.

* **userCount**

`INTEGER` - Number of users that have the contract

* **metadata**

`OBJECT` - Metadata of the contract

#### example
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

Issued when the contract signing process has started.

#### payload

* **contractId**

`STRING` - Contract code.

* **reference**

`NULL | STRING` - Contract reference.

* **title**

STRING - Title of the contract.

* **language**

`STRING` - Idima of the contract.

* **createdAt**

`STRING` - Date of creation of the contract.

* **startedAt**

`STRING` - Start date of the contract signing process.

* **docCount**

`INTEGER` - Number of documents that the contract has. The value is 0 because it cannot be calculated at this time.

* **itemCount**

`INTEGER` - Quantity of items that the contract has. The value is 0 because it cannot be calculated at this time.

* **userCount**

`INTEGER` - Number of users that the contract has.

* **longCode**

`STRING` - Long contract code.

* **shortCode**

`STRING` - Short contract code to facilitate identification.

* **metadata**

`OBJECT` - Metadata of the contract

* **users**

`ARRAY <OBJECT>` - Fix with list of users

* **id**

`INTEGER` - User identifier for the contract.

* **name**

`INTEGER` - User name.

* **email**

`NULL | STRING` - User email.

* **phone**

`NULL | STRING` - User identifier for the contract.

* **ref**

`NULL | STRING` - User reference.

* **groups**

`ARRAY <STRING>` - Fix with the list of groups the user belongs to.

* **documents**

`ARRAY <OBJECT>` - Fix with list of users

* **name**

`STRING` - Name of the document.

* **type**

`STRING` - Type of the document in MIME format.

* **size**

`INTEGER` - Weight of the document in bytes.

* **url**

`INTEGER` - Link of the document. It expires in 24 hours.

#### example
```json
{
	"type": "ContractStarted",
	"accountId": "00000000-0000-0000-0000-000000000000",
	"payload": {
		"contractId": "00000000-0000-0000-0000-000000000001",
		"reference": null,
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

Issued when an element of the contract has changed state. The states can be:

- working
- success
- error

#### payload

* **contractId**

`STRING` - Contract code.

* **reference**

`NULL | STRING` - Contract reference.

* **title**

STRING - Title of the contract.

* **language**

`STRING` - Idima of the contract.

* **description**

`STRING` - Description of the contract.

* **createdAt**

`STRING` - Date of creation of the contract.

* **startedAt**

`STRING` - Start date of the contract signing process.

* **docCount**

`INTEGER` - Number of documents that the contract has. The value is 0 because it cannot be calculated at this time.

* **itemCount**

`INTEGER` - Quantity of items that the contract has. The value is 0 because it cannot be calculated at this time.

* **userCount**

`INTEGER` - Number of users that the contract has.

* **longCode**

`STRING` - Long contract code.

* **shortCode**

`STRING` - Short contract code to facilitate identification.

* **metadata**

`OBJECT` - Metadata of the contract

* **item**

`OBJECT` - The contract element that has changed state

* **id**

`INTEGER` - Identifier of the element for the contract.

* **refId**

`STRING` - Id of the element in the template used.

* **state**

`STRING` - State of the element.

* **version**

`INTEGER` - Version of the element.

* **stageIndex**

`INTEGER` - Id of the stage to which the element belongs.

* **type**

`STRING` - Type of the element.

* **title**

`STRING` - Title of the element.

* **value**

`NULL | OBJECT` - Value of the element.

* **user**

`NULL | OBJECT` - User to which the modified element belongs. If the value is `null` the element belongs to all users.

* **id**

`INTEGER` - User identifier for the contract.

* **name**

`INTEGER` - User name.

* **email**

`NULL | STRING` - User email.

* **phone**

`NULL | STRING` - User identifier for the contract.

* **ref**

`NULL | STRING` - User reference.

* **groups**

`ARRAY <STRING>` - Fix with the list of groups the user belongs to.

#### example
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

Issued when the certificate has concluded.

#### payload

* **contractId**

`STRING` - Contract code.

* **reference**

`NULL | STRING` - Contract reference.

* **title**

STRING - Title of the contract.

* **language**

`STRING` - Idima of the contract.

* **createdAt**

`STRING` - Date of creation of the contract.

* **startedAt**

`STRING` - Start date of the contract signing process.

* **finishedAt**

`STRING` - End date of the contract signing process.

* **docCount**

`INTEGER` - Number of documents that the contract has. The value is 0 because it cannot be calculated at this time.

* **itemCount**

`INTEGER` - Quantity of items that the contract has. The value is 0 because it cannot be calculated at this time.

* **userCount**

`INTEGER` - Number of users that the contract has.

* **longCode**

`STRING` - Long contract code.

* **shortCode**

`STRING` - Short contract code to facilitate identification.

* **metadata**

`OBJECT` - Metadata of the contract

* **users**

`ARRAY <OBJECT>` - Fix with list of users

* **id**

`INTEGER` - User identifier for the contract.

* **name**

`INTEGER` - User name.

* **email**

`NULL | STRING` - User email.

* **phone**

`NULL | STRING` - User identifier for the contract.

* **ref**

`NULL | STRING` - User reference.

* **groups**

`ARRAY <STRING>` - Fix with the list of groups the user belongs to.

* **documents**

`ARRAY <OBJECT>` - Fix with list of users

* **name**

`STRING` - Name of the document.

* **type**

`STRING` - Type of the document in MIME format.

* **size**

`INTEGER` - Weight of the document in bytes.

* **url**

`INTEGER` - Link of the document. It expires in 24 hours.

#### example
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