# Widget

El widget de firma de Keynua (en adelante Widget) es la manera de firmar contratos y este puede ser incrustado en cualquier sitio Web.

## ¿Cómo incrustar el Widget de firma?

### El script

Lo primero que debes hacer es agregar el Widget `<header>` tag de tu sitio web.

**Ejemplo:**

```html
<header>
  <script src="https://sign.keynua.com/widgets/widget.js"></script>
</header>
```

### El token de firma

Un dato muy importante para poder realizar la firma es el **token**, este le pertenece al usuario que va a realizar la firma usando el Widget, este token se genera al momento de crear el contrato, consulta con el administrador de sistema sobre las formas de obtener este token.

El token debe ser colocado dentro de una etiqueta `<div>` en la propiedad `data-token` y la clase `keynua-widget`.

**Ejemplo:**

```html
<body>
  <div class="keynua-widget" data-token="***TOKEN***"></div>
</body>
```

### Ejecutar el Widget

Como paso final es necesario ejecutar el Widget para que este pueda funcionar con el `token` proporcionado, como se muestra en el siguiente ejemplo.

**Ejemplo:**

```html
<script>
  window.Keynua.run();
</script>
```

### Opciones (options) del Widget

Adicionalmente puedes pasarle una serie de parámetros a la función `Keynua.run()` para usos más avanzados, ten en cuenta que al hacerlo de esta manera deberas indicar siempre el `token` de firma.

### token (requerido):
El token de firma del usuario generado al momento de crear el contrato.

**Ejemplo:**
```html
<div class="keynua-widget"></div>

<script>
  window.Keynua.run({
    token: "***TOKEN***"
  });
</script>
```

### widgetContainer (opcional):
Keynua proporciona una clase llamada `keynua-widget`, este muestra al Widget ocupando todo el espacio disponible, si deseas, puedes reemplazarlo y deberás indicar la nueva clase en las opciones.

**Ejemplo:**
```html
<div class="mi-widget"></div>

<script>
  window.Keynua.run({
    token: "***TOKEN***",
    widgetContainer: "mi-widget"
  });
</script>
```

### uiCallback (opcional):
Adicionalmente puedes agregar una función que se ejecuta una vez que el proceso de firma culmina, esto es particularmente útil cuando deseas redireccionar al usuario a un sitio una vez finalice el proceso de firma.

**Ejemplo:**
```html
<div class="mi-widget"></div>

<script>
  window.Keynua.run({
    token: "***TOKEN***",
    uiCallback: () => window.location.href = "https://www.mi-web.com"
  });
</script>
```

## Listado de errores

Aquí una lista de los errores que pueden verse al momento de incrustar el Widget:
* **Component does not have a token**:
	Este error se muestra cuando el Widget no ha podido encontrar el atributo `token` dentro de las opciones al momento de llamar a `Keynua.run()`
* **403 - Forbidden**:
	Este error sucede cuando el atributo `data-token` contiene un token inválido.
* **Pantalla en blanco (white screen)**:
	Algunas veces puede suceder que al momento de ejecutar el Widget no logres visualizarlo, esto puede pasar principalmente porque no es posible obtener el contenedor del Widget `widgetContainer`.
* **error when trying to upload the value**:
	Este error indica que no ha podido culminar el proceso de firma debido a que no ha podido subir los archivos como las fotografías y videos, esto puede ser provocado principalmente por una conexión inestable a internet.