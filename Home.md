# API Reference

Algunas características de nuestra API:

* Está basada en REST: los payload para los `request` y `response` deben estar en formato `JSON`
* Solo soporta `HTTPS`

## Base URL

La URL base de nuestra API son:

* Desarrollo: https://api.dev.keynua.com
* Producción: https://api.keynua.com

# Authentication

Nuestra API utiliza **API Keys** y **Authorization tokens** para autenticar las siguientes operaciones:

- Crear un contrato
- Obtener un contrato

Para autenticar las solicitudes se deben agregar las siguientes cabeceras:

- `Authorization`

  Token único de autorización

- `x-api-key`

  API Key para acceder al servicio

> Ambos, token y key, serán provistos por **Keynua**.

# Errors

Utilizamos códigos de errores de HTTP como:

- `2xx`: para indicar que solicitudes exitosas
- `5xx`: para indicar que ocurrió algún error por nuestra parte
- `4xx`: para indicar algún error del usuario

# Contracts

Un contrato es el objeto que contiene los documentos, usuarios e items que se utilizarán para completar una firma.

Está compuesto por lo siguiente:

1. **Información principal**

   - `id`

     Identificador único del contrato.

   - `accountId`

     Identificador único de la cuenta con la que se creó el contrato.

   - `createdAt`

     Fecha de creación del contrato.

   - `startedAt`

     Fecha de inicio del proceso de firma del contrato.

   - `title`

     Título del contrato.

   - `description`

     Alguna descripción del contrato.

   - `finishedAt`

     Fecha de finalización del proceso de firma del contrato.

   - `language`

     Lenguaje del contrato.

   - `metadata`

     Metadata del contrato.

   - `reference`

     Referencia del contrato

   - `shortCode`

     Código corto del contrato para facilitar su identificación.

   - `itemsCount`

     Cantidad de items que tiene el contrato.

1. **Usuarios**: `"users":[]`

   Los usuarios que firmarán los documentos del contrato. Cada elemento del arreglo está compuesto por:

   - `id`

     Identificador único del usuario en el contrato.

   - `ref`

     Referencia del usuario.

   - `name`

     El nombre del usuario.

   - `email`

     El correo electrónico del usuario.

   - `phone`

     El teléfono del usuario.

   - `token`

     El token del usuario que se utilizará para realizar la firma (actualizar los valores de cada item).

1. **Documentos**: `"documents":[]`

   Los documentos que van a ser firmados con el presente contrato.

   - `id`

     Identificador único del documento en el contrato.

   - `name`

     Nombre del documento incluyendo su extensión.

   - `ext`

     Extensión del documento.

   - `sha`

     Código sha256 del documento.

   - `size`

     Tamaño en bytes del documento.

   - `type`

     Tipo del documento.

   - `url`

     La URL para poder visualizar el documento

1. **Items**: `"items":[]`

   Ver la sección de [Contract Items](#contract-items) para conocer la estructura de estos elementos.

Las operaciones acutalmente soportadas para los contratos son:

* Crear un contrato: [`PUT /contracts/v1`](#crear-un-contrato)

* Obtener un contrato: [`GET /contracts/v1/:id`](#obtener-un-contrato)

## Crear un contrato

### Método y Ruta

`PUT /contracts/v1`

### Request

#### Headers

- `Content-Type: application/json`
- `Authorization: some:token`
- `x-api-key: some:key`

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

   Los documentos que van a ser firmados. Mínimo 1, máximo 10.

   - `name`

     Nombre del documento incluída su extensión. Por ejemplo: `contrato-prestamo.pdf`

   - `base64`

     Archivo encodificado en base64

1. **Usuarios**

   Los usuarios que firmarán los documentos. Mínimo 1, máximo 10.

   - `name`

     El nombre de un usuario.

   - `email` <sub><sup>opcional</sup></sub>

     El correo electrónico de un usuario

Ejemplo del cuerpo de una solicitud para crear un contrato:

```
{
    "title": "Contrato de préstamo",
    "language": "es",
	"templateId": "empresa-t-001'
    "documents": [{
        "name": "Contrato entre dos partes.pdf",
        "base64": {contenido encodificado en base64}
    }],
    "users": [
        { "name": "Carlos", "email": "carlos@mail.com" },
        { "name": "Andrea", "email": "andrea@mail.com" }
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
      "name": "Carlos",
      "email": "carlos@mail.com",
      "phone": null,
      "token": "some:token"
    },
    {
      "id": 1,
      "ref": null,
      "name": "Andrea",
      "email": "andrea@mail.com",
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
  "items": [
    {
      "id": 0,
      "version": 0,
      "state": "pending",
      "userId": 0,
      "reference": "photo",
      "title": "Foto del DNI",
      "type": "image",
      "stageIndex": 0,
      "value": null
    },
    {
      "id": 1,
      "version": 0,
      "state": "pending",
      "userId": 1,
      "reference": "photo",
      "title": "Foto del DNI",
      "type": "image",
      "stageIndex": 0,
      "value": null
    },
    {
      "id": 2,
      "version": 0,
      "state": "pending",
      "userId": 0,
      "reference": "video",
      "title": "Video Firma",
      "type": "video",
      "stageIndex": 0,
      "value": null
    },
    {
      "id": 3,
      "version": 0,
      "state": "pending",
      "userId": 1,
      "reference": "video",
      "title": "Video Firma",
      "type": "video",
      "stageIndex": 0,
      "value": null
    }
  ]
}
```

## Obtener un contrato

### Método y Ruta

`GET /contracts/v1/:id`

Donde:

- `:id`

  Es el id del certificado que se quiere obtener

### Request

#### Headers

- `Content-Type: application/json`
- `Authorization: some:token`
- `x-api-key: some:key`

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
      "name": "Carlos",
      "email": "carlos@mail.com",
      "phone": null,
      "token": "some:token"
    },
    {
      "id": 1,
      "ref": null,
      "name": "Andrea",
      "email": "andrea@mail.com",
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
  "items": [
    {
      "id": 0,
      "version": 0,
      "state": "pending",
      "userId": 0,
      "reference": "photo",
      "title": "Foto del DNI",
      "type": "image",
      "stageIndex": 0,
      "value": null
    },
    {
      "id": 1,
      "version": 0,
      "state": "pending",
      "userId": 1,
      "reference": "photo",
      "title": "Foto del DNI",
      "type": "image",
      "stageIndex": 0,
      "value": null
    },
    {
      "id": 2,
      "version": 0,
      "state": "pending",
      "userId": 0,
      "reference": "video",
      "title": "Video Firma",
      "type": "video",
      "stageIndex": 0,
      "value": null
    },
    {
      "id": 3,
      "version": 0,
      "state": "pending",
      "userId": 1,
      "reference": "video",
      "title": "Video Firma",
      "type": "video",
      "stageIndex": 0,
      "value": null
    }
  ]
}
```

# Contract Items

Para llevar a cabo el flujo de firma de un contrato, cada uno de los usuarios deberá ingresar la información necesaria para firmar. Por ejemplo: la foto de su DNI, el video diciendo el código corto o el número de su DNI. A cada uno de estos elementos lo llamamos `item` y al procedimiento de ingresar cada `item` lo llamamos _actualizar el valor del item_.

El objeto `item` está compuesto por lo siguiente:

- `id`

  Identificador del item

- `version`

  Versión del item. Siempre se mostrará la última versión disponible

- `userId`

  El identificador del usuario al que está relacionado este item

- `reference`

  La referencia del item (está relacionado con la plantilla del contrato)

- `title`

  Un título referente al item

- `type`

  El tipo del item

- `stageIndex`

  El índice del nivel al que pertenece el item. Normalmente solo se tendrá un nivel.

- `value`

  El valor del item. La estructura varía de acuerdo al tipo del item.

- `state`

  El estado del item. Puede tener los siguientes valores: `"success" | "pending" | "working" | "error"`

## Actualizar el valor de un item

Para poder actualizar el valor de cada item, se debe utilizar la información que se obtiene luego de crear un certificado o de obtener un certificado por id. Así, podemos saber los tipos (`type`) de cada item y seguir los siguientes pasos para realizar la actualización.

> ⚠️ Este procedimiento solo aplica para los items del tipo **image** y **video**

### Paso 1: solicitar la información antes de subir un archivo

#### Método y Ruta

`POST /contracts/v1/sign/upload`

#### Request

##### Headers

- `Content-Type: application/json`

##### Body

- `token`

  El token del usuario del cual se actualizará el item.

- `name`

  El nombre del archivo que se va a subir. Debe incluir su extensión.

- `md5` <sub><sup>opcional</sup></sub>

  El valor md5 del archivo.

Ejemplo del request:

```
{
  token: "some:user:token"
  name: "some_file.pdf"
  md5: "9a333cae630cf48165d18a9b1d33f5dd"
}
```

#### Response

Si la solicitud fue satisfactoria, la respuesta tendrá la información para que puedas subir el contenido del archivo.

Ejemplo de la respuesta:

```
{
  "linkId": "some:id",
  "url": "https://some:url:for:upload",
  "method": "PUT",
  "headers": {
    "Content-Type": "application/pdf"
    "Content-MD5": "solo si se envió md5"
  }
}
```

### Paso 2: subir el contenido del archivo

Con la información obtenida en el paso 1, se subirá el archivo.

Ejemplo con cURL:

```
curl -X PUT -T some_file.pdf -L "https://some:url:for:upload" -H "Content-Type: application.pdf" -H "Content-MD5: 9a333cae630cf48165d18a9b1d33f5dd"
```

> Si no hubo errores al subir el archivo, se retornará el código de estado `200`

### Paso 3: actualizar el valor del item

En este paso se realizará la actualización de la imagen o el video del item.

#### Método y Ruta

`PUT /contracts/v1/sign`

#### Request

##### Headers

- `Content-Type: application/json`

##### Body

- `token`

  El token del usuario del cual se actualizará el item.

- `itemId`

  El identificador del item del que se actualizará el valor.

- `version`

  La versión del item del que se actualizará el valor.

- `value.linkId`

  El valor obtenido en el paso 1.

> Los valores `itemId` y `version` se obtienen de la respuesta de crear un certificado o de obtener un certificado por id

Ejemplo de un request

```
{
  "token": "user:token",
  "itemId": 0,
  "version": 0,
  "value": {
    "linkId": "linkid:from:upload:response"
  }
}
```

#### Response

Si la actualización fue exitosa, se devolverá el cuerpo del item actualizado. Por ejemplo:

```
{
   item: {
    id: 0,
    version: 1,
    userId: 0;
    reference: "some:reference",
    title: "some:title",
    type: "image"
    stageIndex: 0;
    value: {
	  "original": {
        "bucket": "some:bucket",
        "key": "some:key",
        "contentType": "image/jpeg",
        "hash": "some:hash",
        "size": 20336,
        "source": "uploadlink",
        "url": "https://some:url:of:file"
      }
	}
   }
}
```
