<!DOCTYPE HTML5>
<head>
  <title>Ingreso Mezcal Colibrí</title>
  <meta charset="utf-8">
</head>

<body>
  <center><h1>Ingreso del Producto</h1>
  <form action="ingresolib.php" method="post" enctype="multipart/form-data">

     <table class="default">
	<tr> <th> Ingrese el ID:</th><td> <input type="text" name="idmez"> </td> </tr>
	<tr> <th> Ingrese Titulo:</th><td> <input type="text" name="nombre"> </td> </tr>
	<tr> <th> Ingrese Autor:</th><td> <textarea cols="21" rows="3" name="descrip"> </textarea></td> </tr>
	<tr> <th> Ingrese Existencia:</th><td> <input type="text" name="existe"> </td> </tr>
	<tr> <th> Ingrese Costo Neto:</th><td> <input type="text" name="coston"> </td> </tr>
	<tr> <th> Ingrese Costo Venta:</th><td> <input type="text" name="costov"> </td> </tr>
	<tr> <th> Seleccione Imagen del Libro:</th><td> <input type="file" name="foto"> </td> </tr>
	<tr> <th> Escriba nombre de la Imagen:</th><td> <input type="text" name="nomimagen"> </td> </tr>	
        </table> <br>
	<input type="submit" value="Registrar">
  </form></center>
</body>
</html>