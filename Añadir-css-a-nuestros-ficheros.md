**Añadir css a nuestros ficheros**

1ª forma

NO debe usarse

<!doctype html>
<html>

<head>
<title>Page Title</title>
</head>
<body style="color:#FF0000">
Hola Mundo
</body>
</html>


2ª forma
Se usa en raras ocasiones, cuando nuestra web consta de una sola página.


<!doctype html>
<html>

<head>
<title>Page Title</title>
<style>body {color: red;}</style>
</head>
<body style="color:#FF0000">
Hola Mundo
</body>
</html>

3ª forma
Uso correcto para incrustar CSS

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