**Para añadir videos y música**
Es necesario poner 3 formatos distintos por si tu navegador no lo tolera:
```html

<!doctype html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<title>Multimedia</title>
</head>

<body>
<!--estos son los 3 formatos que hay que poner obligatorios en la web para que nos lean los videos (ogv,webm,mp4-->

	<video controls="controls"	width="300" height=200 >
		<source src="http://techslides.com/demos/sample-videos/small.ogv" type="video/ogg" />
		<source src="http://techslides.com/demos/sample-videos/small.webm" type="video/webm" />
		<source src="http://techslides.com/demos/sample-videos/small.mp4" type="video/mp4" />
		Tu navegador no soporta video
	</video>
	
	<!--este es para poner 3 formatos distintos de audio por si uno no es compatible usar otro enlace.-->
	<!--preload es para que se vaya cargando el video-->
	<audio src="miaudio.ogg" control="controls" preload="preload" autoplay="autoplay">
		<source src="http://techslides.com/demos/sample-videos/small.ogg" type="video/ogg" />
		<source src="http://techslides.com/demos/sample-videos/small.mp3" type="video/mp3" />
		<source src="http://techslides.com/demos/sample-videos/small.wav" type="video/wav" />
		
		
		
		Tu navegador no soporta audio
	</audio>
</body>
</html>
```
**Con estos enlaces nos llevan directamente al video que queremos ver o a la musica que queremos escuchar.**
