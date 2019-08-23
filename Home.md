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

	  Lenguaje del contrato. Lenguajes soportados actualmente: `"es"`, `"en"`

1. **Documentos**

	Los documentos que van a ser firmados. Mínimo 1, máximo 20.

	* `name`

	  Nombre del documento incluída su extensión. Por ejemplo: `contrato-prestamo.pdf`

	* `base64`

	  Nombre del documento incluída su extensión. Por ejemplo: `contrato-prestamo.pdf`

### Response



# Contract Items

Son cada uno de los items del contrato...

PUT /v1/contract-items

PUT /v1/contract-items/make-upload-token

