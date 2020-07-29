# API Reference

Some features of our API:

* It is based on REST: payloads for `request` and` response` must be in `JSON` format
* Only supports `HTTPS`

## Base URL

The base URL of our API are:

* Development: https://api.stg.keynua.com
* Production: https://api.keynua.com

# Authentication

Our API uses ** API Keys ** and ** Authorization tokens ** to authenticate the following operations:

- Create a contract
- Get a contract

To authenticate requests, the following headers must be added:

- `Authorization`

  Single authorization token

- `x-api-key`

  API Key to access the service

> Both, token and key, will be provided by ** Keynua **.

# Errors

We use HTTP error codes like:

- `2xx`: to indicate that successful requests
- `5xx`: to indicate that an error occurred on our part
- `4xx`: to indicate any user error

# Contracts

A contract is the object that contains the documents, users, and items that will be used to complete a signature.

It is made up of the following:

1. ** Main information **

   - `id`

     Unique identifier of the contract.

   - `accountId`

     Unique identifier of the account with which the contract was created.

   - `createdAt`

     Contract creation date.

   - `startedAt`

     Start date of the contract signing process.

   - `title`

     Contract title.

   - `description`

     Some description of the contract.

   - `finishedAt`

     End date of the contract signing process.

   - `language`

     Language of the contract.

   - `metadata`

     Contract metadata.

   - `reference`

     Contract reference

   - `shortCode`

     Short contract code to facilitate identification.

   - `itemsCount`

     Quantity of items that the contract has.

1. ** Users **: `" users ": []`

   The users who will sign the contract documents. Each element of the arrangement is made up of:

   - `id`

     Unique identifier of the user in the contract.

   - `ref`

     User reference.

   - `name`

     The user's name.

   - `email`

     The user's email.

   - `phone`

     The user's phone.

   - `token`

     The token of the user that will be used to perform the signature (update the values ​​of each item).

1. ** Documents **: `" documents ": []`

   The documents that are going to be signed with this contract.

   - `id`

     Unique identifier of the document in the contract.

   - `name`

     Name of the document including its extension.

   - `ext`

     Document length.

   - `sha`

     Document sha256 code.

   - `size`

     Byte size of the document.

   - `type`

     Document type.

   - `url`

     The URL to view the document

1. ** Items **: `" items ": []`

   See the [Contract Items] section (# contract-items) to know the structure of these elements.

Currently supported operations for contracts are:

* Create a contract: [`PUT / contracts / v1`] (# create-a-contract)

* Get a contract: [`GET / contracts / v1 /: id`] (# get-a-contract)

## Create a contract

### Method and Route

`PUT / contracts / v1`

### Request

#### Headers

- `Content-Type: application / json`
- `Authorization: some: token`
- `x-api-key: some: key`

#### Body

To create the contract, the following concepts must be sent as a single JSON object:

1. ** Main information **

   - `title`

     Contract title

   - `language`

     Language of the contract. Currently supported languages: `" is "` and `" en "`

   - `templateId`

     It is the identifier for the template to be used when creating the certificate.

1. ** Documents **

   The documents to be signed. Minimum 1, maximum 10.

   - `name`

     Name of the document including its extension. For example: `contract-loan.pdf`

   - `base64`

     Base64 encoded file

1. ** Users **

   The users who will sign the documents. Minimum 1, maximum 10.

   - `name`

     The name of a user.

   - `email` <sub><sup>optional</sup> </sub>

     The email of a user

Example of the body of a request to create a contract:

`` ''
{
    "title": "Loan agreement",
    "language": "es",
"templateId": "company-t-001 '
    "documents": [{
        "name": "Contract between two parts.pdf",
        "base64": {content encoded in base64}
    }],
    "users": [
        {"name": "Carlos", "email": "carlos@mail.com"},
        {"name": "Andrea", "email": "andrea@mail.com"}
    ]
}
`` ''

### Response

Returns the certificate object if the creation was successful. Otherwise, it will return the code and the error message of the operation.

Example of a response body after successful contract creation:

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

## Get a contract

### Method and Route

`GET / contracts / v1 /: id`

Where:

- `: id`

  It is the id of the certificate you want to obtain

### Request

#### Headers

- `Content-Type: application / json`
- `Authorization: some: token`
- `x-api-key: some: key`

### Response

Returns the certificate object if the requested id is valid it was successful. Otherwise it will return the 404 code.

Example of the response body:

`` ''
{
  "id": "some: id",
  "createdAt": "2019-08-23T17: 54: 44.266Z",
  "startedAt": "2019-08-23T17: 54: 44.945Z",
  "users": [
    {
      "id": 0,
      "ref": null,
      "name": "Carlos",
      "email": "carlos@mail.com",
      "phone": null,
      "token": "some: token"
    },
    {
      "id": 1,
      "ref": null,
      "name": "Andrea",
      "email": "andrea@mail.com",
      "phone": null,
      "token": "some: token"
    }
  ],
  "documents": [
    {
      "id": 0,
      "name": "Contract between two parts.pdf",
      "ext": "txt",
      "sha": "sha-of-document",
      "size": 10,
      "type": "application / pdf",
      "url": "https: // url-of-document"
    }
  ],
  "items": [
    {
      "id": 0,
      "version": 0,
      "state": "pending",
      "userId": 0,
      "reference": "photo",
      "title": "DNI Photo",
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
      "title": "DNI Photo",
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
      "title": "Video Signature",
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
      "title": "Video Signature",
      "type": "video",
      "stageIndex": 0,
      "value": null
    }
  ]
}
`` ''

# Contract Items

To carry out the flow of signing a contract, each user must enter the information necessary to sign. For example: the photo of your ID, the video saying the short code or the number of your ID. We call each of these elements `item` and we call the procedure of entering each` item` _update the value of the item_.

The `item` object consists of the following:

- `id`

  Item identifier

- `version`

  Item version. The latest available version will always be displayed

- `userId`

  The identifier of the user to which this item is related

- `reference`

  The item reference (is related to the contract template)

- `title`

  A title referring to the item

- `type`

  The type of the item

- `stageIndex`

  The index of the level to which the item belongs. Normally there will only be one level.

- `value`

  The value of the item. The structure varies according to the type of the item.

- `state`

  The status of the item. It can have the following values: `" success "| "pending" | "working" | "error" `

## Update the value of an item

In order to update the value of each item, the information obtained after creating a certificate or obtaining a certificate by id must be used. Thus, we can know the types (`type`) of each item and follow the next steps to perform the update.

> ⚠️ This procedure only applies to items of the type ** image ** and ** video **

### Step 1: request information before uploading a file

#### Method and Route

`POST /contracts/v1/sign/upload`

#### Request

##### Headers

- `Content-Type: application / json`

##### Body

- `token`

  The token of the user from which the item will be updated.

- `name`

  The name of the file to be uploaded. You must include your extension.

- `md5` <sub><sup>optional</sup> </sub>

  The md5 value of the file.

Example of request:

`` ''
{
  token: "some: user: token"
  name: "some_file.pdf"
  md5: "9a333cae630cf48165d18a9b1d33f5dd"
}
`` ''

#### Response

If the request was successful, the response will have the information so that you can upload the content of the file.

Example of the answer:

`` ''
{
  "linkId": "some: id",
  "url": "https: // some: url: for: upload",
  "method": "PUT",
  "headers": {
    "Content-Type": "application / pdf"
    "Content-MD5": "only if md5 was sent"
  }
}
`` ''

### Step 2: upload the file contents

With the information obtained in step 1, the file will be uploaded.

Example with cURL:

`` ''
curl -X PUT -T some_file.pdf -L "https: // some: url: for: upload" -H "Content-Type: application.pdf" -H "Content-MD5: 9a333cae630cf48165d18a9b1d33f5dd"
`` ''

> If there were no errors while uploading the file, the status code `200` will be returned

### Step 3: update the item value

In this step, the image or video of the item will be updated.

#### Method and Route

`PUT / contracts / v1 / sign`

#### Request

##### Headers

- `Content-Type: application / json`

##### Body

- `token`

  The token of the user from which the item will be updated.

- `itemId`

  The identifier of the item for which the value will be updated.

- `version`

  The version of the item for which the value will be updated.

- `value.linkId`

  The value obtained in step 1.

> The `itemId` and` version` values ​​are obtained from the response to create a certificate or obtain a certificate by id.

Example of a request

`` ''
{
  "token": "user: token",
  "itemId": 0,
  "version": 0,
  "value": {
    "linkId": "linkid: from: upload: response"
  }
}
`` ''

#### Response

If the update was successful, the body of the updated item will be returned. For example:

`` ''
{
   item: {
    id: 0,
    Version 1,
    userId: 0;
    reference: "some: reference",
    title: "some: title",
    type: "image"
    stageIndex: 0;
    value: {
"original": {
        "bucket": "some: bucket",
        "key": "some: key",
        "contentType": "image / jpeg",
        "hash": "some: hash",
        "size": 20336,
        "source": "uploadlink",
        "url": "https: // some: url: of: file"
      }
}
   }
}
`` ''