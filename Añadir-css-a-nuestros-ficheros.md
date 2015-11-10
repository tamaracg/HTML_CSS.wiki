 **Añadir css a nuestros ficheros**

**Primera forma que no se debe de utilizar**
```html
 <!doctype html>
<html>
<head>
<title>Page Title</title>
</head>
<body style="color:#FF0000">
Hola Mundo
</body>
</html>
```
**Segunda forma que se utiliza en raras ocasiones, cuando nuestra web es de una sola página.**

```html
<!doctype html>
<html>

<head>
<title>Page Title</title>
<style>body {color: red;}</style>
</head>

Hola Mundo
</body>
</html>
```
Tercera forma, uso correcto para incrustar css
```html

<!doctype html>
<html>

<head>
<title>Page Title</title>
<link rel="stylesheet" href="micss.css">
</head>
<body>
Hola Mundo
</body>
</html>
```