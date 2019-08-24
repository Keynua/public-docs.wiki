# API Reference

Nuestra API está basada en REST....

# Authentication

Nuestra API utiliza API Keys para autenticar las siguientes solicitudes:

- Crear un contrato
- Obtener un contrato

Para autenticar esta solicitudes se deben agregar las siguientes cabeceras:

* `Authorization`

  Token único de autorización

* `x-api-key`

  API Key para acceder al servicio

> Ambos, token y key, serán provistos por **Keynua**.

# Errors

Utilizamos códigos de errores de HTTP como:

- `2xx`: para indicar que solicitudes exitosas
- `5xx`: para indicar que ocurrió algún error por nuestra parte
- `4xx`: para indicar algun error del usuario

# Contracts

Los contratos son....

[`PUT /contracts/v1`](#crear-un-contrato)

[`GET /contracts/v1/:id`](#obtener-un-contrato)

## Crear un contrato

### Request

#### Cabecera

- `Content-Type: application/json`

#### Body

Para crear el contrato, se tiene que enviar como un solo objeto JSON los siguientes conceptos:

1. **Información principal**

   - `title`

     Título del contrato

   - `language`

     Lenguaje del contrato. Lenguajes soportados actualmente: `"es"` y `"en"`

   - `templateId`

     Es el identificador para la plantilla que se utilizará al crear el certificado.

1. **Documentos**

   Los documentos que van a ser firmados. Mínimo 1, máximo 20.

   - `name`

     Nombre del documento incluída su extensión. Por ejemplo: `contrato-prestamo.pdf`

   - `base64`

     Archivo encodificado en base64

1. **Usuarios**

   Los usuarios que firmarán los documentos. Mínimo 1, máximo 20.

   - `name`

     El nombre de un usuario.

   - `email` <sub><sup>opcional</sup></sub>

     El correo electrónico de un usuario

Ejemplo del cuerpo de una solicitud para crear un contrato:

```
{
    "title": "Contrato de préstamo",
    "language": "es",
	"templateId": "mi-banco-t-001'
    "documents": [{
        "name": "Contrato entre dos partes.pdf",
        "base64": {contenido encodificado en base64}
    }],
    "users": [
        { "name": "Alfredo", "email": "alfredo@keynua.com" },
        { "name": "Manuel", "email": "manuel@keynua.com" }
    ]
}
```

### Response

Devuelve el objeto del certificado si la creación fue satisfactoria. De lo contrario, devolverá el código y el mensaje de error de la operación.

Ejemplo del cuerpo de una respuesta luego de una creación satisfactoria de un contrato:

```
{
  "id": "some:id",
  "createdAt": "2019-08-23T17:54:44.266Z",
  "startedAt": "2019-08-23T17:54:44.945Z",
  "users": [
    {
      "id": 0,
      "ref": null,
      "name": "Alfredo",
      "email": "alfredo@keynua.com",
      "phone": null,
      "token": "some:token"
    },
    {
      "id": 1,
      "ref": null,
      "name": "Manuel",
      "email": "manuel@keynua.com",
      "phone": null,
      "token": "some:token"
    }
  ],
  "documents": [
    {
      "id": 0,
      "name": "Contrato entre dos partes.pdf",
      "ext": "txt",
      "sha": "sha-of-document",
      "size": 10,
      "type": "application/pdf",
      "url": "https://url-of-document"
    }
  ],
  "items":[
	{
	  "id": 0
	  "refId":
	}
  ]
}
```

## Obtener un contrato

### Request

#### Método y Ruta

`GET /contracts/v1/:id`

Donde:

- `:id`:

  Es el id del certificado que se quiere obtener

#### Cabecera

- `Content-Type: application/json`

### Response

Devuelve el objeto del certificado si el id solicitado es válido fue satisfactoria. De lo contrario, devolverá el código 404.

Ejemplo del cuerpo de la respuesta:

```
{
  "id": "some:id",
  "createdAt": "2019-08-23T17:54:44.266Z",
  "startedAt": "2019-08-23T17:54:44.945Z",
  "users": [
    {
      "id": 0,
      "ref": null,
      "name": "Alfredo",
      "email": "alfredo@keynua.com",
      "phone": null,
      "token": "some:token"
    },
    {
      "id": 1,
      "ref": null,
      "name": "Manuel",
      "email": "manuel@keynua.com",
      "phone": null,
      "token": "some:token"
    }
  ],
  "documents": [
    {
      "id": 0,
      "name": "Contrato entre dos partes.pdf",
      "ext": "txt",
      "sha": "sha-of-document",
      "size": 10,
      "type": "application/pdf",
      "url": "https://url-of-document"
    }
  ],
  "items":[
	{
	  "id": 0
	  "refId":
	}
  ]
}
```

# Contract Items

Para llevar a cabo el flujo de firma de un contrato, cada uno de los usuarios deberá ingresar la información necesaria para firmar. Por ejemplo: la foto de su DNI, el video diciendo el código corto o el número de su DNI. A cada uno de estos elementos lo llamamos `item` y al procedimiento de ingresar cada `item` lo llamamos _actualizar el valor del item_.

El objeto `item` está compuesto por lo siguiente:

* `id`

  Identificador del item

* `version`

  Versión del item. Siempre se mostrará la última versión disponible

* `userId`

  El identificador del usuario al que está relacionado este item

* `reference`

  La referencia del item (está relacionado con la plantilla del contrato)

* `title`

  Un título referente al item

* `type`

  El tipo del item

* `stageIndex`

  El índice del nivel al que pertenece el item. Normalmente solo se tendrá un nivel.

* `value`

  El valor del item. La estructura varía de acuerdo al tipo del item.

* `state`

  El estado del item. Puede tener los siguientes valores: `"success" | "pending" | "working" | "error"`

## Actualizar el valor de un Item

Para poder actualizar el valor de cada item, se debe utilizar la información que se obtiene luego de crear un certificado o de obtener un certificado por id. Así, podemos saber los tipos (`type`) de cada item y seguir los siguientes pasos para realizar la actualización.

> Este procedimiento solo aplica para los items del tipo **image**, **video** y **text**. Si el item es de tipo **text**, solo realizar el Paso 3.

Cada uno de los items del contrato...

[`POST /contracts/v1/sign/upload`](#crear-un-contrato)
paso 1
request
{
token:string
name:string con ext
md5:opcional
}

response
{
"linkId": "some:id",
"url": "https://some:url",
"method": "PUT",
"headers": {
"Content-Type": "image/jpeg"
"Content-MD5": "si se envio md5"
}
}

Paso 2
put a la url con la data del archivo que se quiere subir
response 200

Paso 3

[`PUT /contracts/v1/sign`](#crear-un-contrato)

request

```
{
  "token": "user:token",
  "itemId": 0,
  "version": 1,
  "value":
  {
    "linkId": "linkid:from:upload:response"
  }
}
```

response

```
{
   item: {
     /**
     * The id of the item
     */
    id: number;
    /**
     * The current version of the item
     */
    version: number;
    /**
     * The user id to which it belongs or null if it
     * is a global item
     */
    userId: number | null;
    /**
     * The reference id
     */
    reference: string;
    /**
     * The title of the item
     */
    title: string;
    /**
     * The type of the item
     */
    type: string;
    /**
     * The stage index to which it belongs
     */
    stageIndex: number;
    /**
     * The value for this item
     */
    value: any;
   }
}
```
