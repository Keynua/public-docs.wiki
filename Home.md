# API Reference

Nuestra API está basada en REST....

# Authentication

Nuestra API utiliza API Keys para autenticar las siguientes solicitudes:

* Crear un nuevo contrato
* Obtener la información actualizada de un contrato

Para autenticar esta solicitudes se deben agregar las siguientes cabeceras
`@todo`

# Errors

Utilizamos códigos de errores de HTTP como:

* `2xx`: para indicar que solicitudes exitosas
* `5xx`: para indicar que ocurrió algún error por nuestra parte
* `404`: para indicar que no hemos podido encontrar el recurso que has solicitado

# Pagination

Algunos de nuestro métodos soportan la paginación de sus elementos.

# Contracts

Los contratos son....

[`POST /v1/contracts`](#crear-un-contrato)

[`GET /v1/contracts/:id`](#crear-un-contrato)

## Crear un contrato

### Request

#### Cabecera

* `Content-Type: application/json`

#### Body

Para crear el contrato, se tiene que enviar como un solo objeto JSON los siguientes conceptos:

1. **Información principal**

	* `title`

	  Título del contrato

	* `language`

	  Lenguaje del contrato. Lenguajes soportados actualmente: `"es"` y `"en"`

	* `templateId`

	  Es el identificador para la plantilla que se utilizará al crear el certificado.

1. **Documentos**

	Los documentos que van a ser firmados. Mínimo 1, máximo 20.

	* `name`

	  Nombre del documento incluída su extensión. Por ejemplo: `contrato-prestamo.pdf`

	* `base64`

	  Archivo encodificado en base64

1. **Usuarios**

	Los usuarios que firmarán los documentos. Mínimo 1, máximo 20.

	* `name`

	  El nombre de un usuario.

	* `email`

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



# Contract Items

Son cada uno de los items del contrato...

PUT /v1/contract-items

PUT /v1/contract-items/make-upload-token

