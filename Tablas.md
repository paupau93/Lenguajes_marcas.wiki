#####**Tabla básica**

* Las tablas se usan con profusión en las páginas Web, muchas veces debido a que son el único instrumento con el que se cuenta, para asegurarse que las cosas estarán en su sitio. Para definir una tabla se usan las etiquetas:

<.TABLE> y <./TABLE> son las etiquetas donde está contenida la tabla
<.TR> y <./TR> son las etiquetas que indican el comienzo y fin de una fila (<.th> y <./th> si es una fila de cabecera)
<.TD> y <./TD> señalan una celda.

* La tabla se va definiendo declarando una fila y a continuación las celdas que contiene esa fila, luego otra fila y sus celadas, etc. No es necesario que todas las filas contengan el mismo número de celdas.

* La tabla (2x2) más sencilla que podemos hacer es la siguiente

|![](http://i.gyazo.com/28047c1daacaa58e42a5852ac1451f2b.png)|
|------------------------------------------------------------|

Todos los atributos son opcionales

BORDER="4". Indica el tamaño del borde en píxels, en este caso 4. Si no se indica nada carece de borde
WIDTH="5" o WIDTH="50%". Es el ancho de la tabla, puede especificarse en valor absoluto (5 píxels) o como un porcentaje (50% del ancho disponible)
CELLSPACING="2". Es el espacio entre las celdas, por defecto es 2
CELLPADDING="5". Es el espacio entre el contenido de las celdas y el borde de las mismas, por defecto es 1
ALIGN=" left", "right", "center". Alinea la tabla a la izquierda , derecha o en el centro.

* Veamos un ejemplo con atributos

|![](http://i.gyazo.com/5840360532965ea6fe3261aa90816940.png)|
|------------------------------------------------------------|

#####**Atributos de las etiquetas de fila y celda**

* Las etiquetas que soportan las filas y las celdas son:

WIDTH="30". Ancho de toda la fila o celda. También se puede dar en %
ALIGN=" left", "right", "center". Alinea el contenido a la izquierda, derecha o centro
VALIGN="top" , "middle" o "bottom". Alinea el contenido verticalmente arriba, en medio o abajo
BGCOLOR="#AACCEE". Pone un fondo del color especificado a la celda o fila
COLSPAN=3. Especifica el número de columnas que abarca la fila
ROWSPAN=2. Especifica el número de filas que abarca la columna

* Ejemplo

|![](http://i.gyazo.com/854d3c9412578b640103ea861e3d8d5f.png)|
|------------------------------------------------------------|

* Se pueden ir modificando los comandos básicos para obtener la tabla que deseemos.Es frecuente no escribir las etiquetas de cierre de fila y celda, los navegadores presentan la tabla igual.