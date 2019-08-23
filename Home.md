# API Reference

Nuestra API está basada en REST....

# Authentication

Nuestra API utiliza API Keys para autenticar las siguientes solicitudes:

- Crear un nuevo contrato
- Obtener la información actualizada de un contrato

Para autenticar esta solicitudes se deben agregar las siguientes cabeceras
`@todo`

# Errors

Utilizamos códigos de errores de HTTP como:

- `2xx`: para indicar que solicitudes exitosas
- `5xx`: para indicar que ocurrió algún error por nuestra parte
- `404`: para indicar que no hemos podido encontrar el recurso que has solicitado

# Contracts

Los contratos son....

[`POST /v1/contracts`](#crear-un-contrato)

[`GET /v1/contracts/:id`](#crear-un-contrato)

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
	  }
  ]
}
```

# Contract Items

Cada uno de los items del contrato...

[`PUT /v1/contract-items`](#crear-un-contrato)

[`PUT /v1/contract-items/make-upload-token`](#crear-un-contrato)
