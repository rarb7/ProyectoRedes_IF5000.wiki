#### Documentación de las Funciones Principales del Programa
***
Ya que el propósito principal del programa es el envio de imágenes, los metodos principales de nuestro proyecto son las que tengan que ver con la función del envío de las mismas.

* El primer metodo se trata de **Partirimágenes**, este método posee como parámetro un Burrefed image, que es la imagen que desea enviar el usuario. Partirá la imagen en las partes deseadas, respecto a la alguna y al ancho de la imagen. Las subimagenes que han sido creadas se aguardarán en un arraylist tipo subImagen (clase creada que posee un BufferedImage y un int del numero en para el orden), con su repectivo número.
Este metodo se tomo como apoyo de [Cortar imágnes en Java](https://tpec05.blogspot.com/2017/05/dividir-imagenes-en-java-recortar-en-n.html)

* **imagetoString** es un método que convierte una imagen a un String, para enviarlo mediante XML.Se usa un ByteArrayOutputStream y un Base.64 decoder, que hace el trabajo del flujo de salida de la imagen en bytes para convertirla en un String para su envio.
Este metodo lo utilizamos cuando creamos un arreglo de SubImagenes codificadas, que se enviaran al servidor.

* Cuando se envian las imagenes al servidor tenemos que decodificarlas por lo que tenemos un metodo llamado **readImage**, que lo que hace es decodificar la imagen y almacenarla, para guardarla en un arreglo de subimagenes dentro del servidor.

* El método **unirImagenes** es el unos de los principales ya que lo que hace es ensamblar toda la imagen original. lo que hace basicamente es juntar las imágenes de forma horizontal hasta llegar al ancho de la imagen, y guardarla. Aqui llama a un metodo interno llamado JoinImage, que lo que hace es unir dos imagenes en una sola. cuando ya el total de subimagenes hayan sido juntadas, se llama al metodo **mergefiles** que es básicamente el metodo de **JoinImages**, pero de manera vertical, donde se juega con la altura de las subimagenes y poder llegar a la altura de la imagen original.
Estos métodos fueron recuperados de: [mergingFiles](https://stackoverflow.com/questions/2318020/merging-two-images)

* Tomando en cuenta que nuestras imágenes se envian desordenadas, tenemos un metodo llamado **ordenarxnumero**, que lo que hace es ordenar el arreglo de subimágenes por su numero asignado, de manera descendiente, teniendo de esta manera el orden de las imagenes de manera correcta.
