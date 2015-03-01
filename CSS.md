#### **Cómo incluir CSS en el documento**

Vamos a ver 3 formas distintas de integrar hojas de estilo en documentos HTML

* CSS en línea
* CSS interno
* CSS externo

##### **CSS en línea**

* Se utiliza para indicar el estilo particular de la línea

|![](http://i.gyazo.com/e67eb3aea9c3f0b54681fa99369374aa.png)|
|------------------------------------------------------------|

##### **CSS interno**

* Se utiliza para indicar los estilos propios de esta página, que se complementan con los estilos globales del sitio web, y suelen definirse en un archivo css externo

|![](http://i.gyazo.com/feac64f5526b15c97c7879502f3495e9.png)|
|------------------------------------------------------------|

#####**CSS externo**

* Creamos el archivo estilos.css es una carpeta como /css.

|![](http://i.gyazo.com/1ad9f554c3a95fd7cbedfee681de0602.png)|
|------------------------------------------------------------|

* Después insertamos el documento el enlace mediante <.link>

|![](http://i.gyazo.com/c01b008facf6a61fd3a65d4b2a9ed7b6.png)|
|------------------------------------------------------------|

* Hay otra forma de enlazar el archivo.css mediante la regla @import

|![](http://i.gyazo.com/e5a08c67517902b3b8ec8de0e15cb51a.png)|
|------------------------------------------------------------|

####**Como construir las reglas CSS**

Cada regla CSS sirve para definir un estilo y consiste en la unión de un selector mas una declaración entre llaves. A su vez, cada declaración se compone de una o mas parejas de propriedades con su valor, terminadas en punto y coma

**selector{propiedad: valor;propiedad:valor;...;}**
**p{font-family: Verdana; font-size: medum;}**

* Las reglas se pueden agrupar en caso de compartir la declaratorio o el selector.

|![](http://i.gyazo.com/462ae1ec2e28dbd1101720d588434693.png)||
|------------------------------------------------------------|

####**Selectores**

Existen varios tipos de selectores:

* Selector universal.
Sirve para selecionar todos los elementos de la página

|![](http://i.gyazo.com/aca0a720bfd2056f71be5ef766bdd559.png)|
|------------------------------------------------------------|

* Selector de tipo.

Seleccionar todos los elementos de la página cuya etiqueta coincida con el selector por ejemplo:

|![](http://i.gyazo.com/6231c2641275c7e7571553927c48a1b9.png)|
|------------------------------------------------------------|

* Selector descendiente.

El selector descendiente se puede construir con 2 o mas selectores simples separados por un espacio en blanco.

* Selector hijo.

Sirve para selecionar el primer descendiente de un elemento, es decir, el "hijo", excluyendo de la seleccion al resto de descendientes.
Un selector hijo se construye con el signo >

|![](http://i.gyazo.com/11d27e0a794028d3b5cc63917619f637.png)|
|------------------------------------------------------------|

* Selector adyacente.
Se emplea para seleccionar elementos que son hermanos (tienes el mismo padre) y son adyacentes (consecutivos) en el código.
Se construye con el signo + , de forma que una regla como E + M {declaración}, seleciona a todos los elementos de tipo M, tales que E y M tienen el mismo padre y E precede inmediatamente a M en el código (salvo comentarios)

|![](http://i.gyazo.com/1119dbeb01fb42570f3237f5d423e938.png)|
|------------------------------------------------------------|

* Selector de atributos.

El selector de atributos puede seleccionar de 4 formas distintas

|![](http://i.gyazo.com/5bc5fcaf1e86cb92818ced89961e06eb.png)|
|------------------------------------------------------------|

* Selector de clases.

Seleccionar una instacia en particular de un elemento

|![](http://i.gyazo.com/7c18a7b2717a90e7411cde277ece8c68.png)|
|------------------------------------------------------------|

* Selector de id.

Para seleccionar una sola linea de toda la página

|![](http://i.gyazo.com/8b9ce5ca7ab52ee5a14abf1720f08450.png)|
|------------------------------------------------------------|

##### **Modelo de cajas**

**Fundamentos**

El modelos de cajas es el elemento fundamental de CSS porque determina la composición de la página web. Todos los elementos que se insertan en el documento HTML se representan automaticamente mediante cajas rectangulares(excepto head)

En principio son cajas invisibles salvo que les asignemos bordes o color de fondo, para comprobar su apariencia podemos aplicarle bordes.

Las partes que componen cada caja y su orden de visualización son las siguientes:
1. Contenido(content): texto, imagenes, videos, listas, etc. del elemento.
2. Rellano(padding): espacio entre el contenido y el borde
3. Borde (border): linea que encierra completamente el contenido y su relleno.
4. Imagen de fondo:(backgroind-image): imagen que se muestrapor detras del contenido y el espacio de relleno
5. Color de fondo (background-color): color que muestra por detras del contenido y el espacio de relleno
6. Margen(margin): espacio libre entre la caja y las cajas adyacentes

* Padding y margin son transparentes.
* En el espacio ocupado por padding se muestra el color o imagen de fondo
* En el espacio ocupado por margin se muestra el color oimagen de fondo de su elemento padre.
* Si ningun elemento padre tiene definido un color o una imagen de fondo, se muestra el color o imagen de fondo de la pagina.
* Si una caja define tanto un color como una imagen de fondo, la imagen tiene mas prioridad y se visualiza antes que el color
* Si la imagen de fondo no cuvbre totalmente la caja del elemento o si la imagen tiene zonas transparentes, entonces se visualiza el color de fondo en dichas zonas


**Ancho, alto**
Las propiedades qwue controlan el ancho y el alto de una caja son width y heigth.

Propiedades: **width/height**
Significado: **ancho/alto de la caja**
Valores: **<.numerico px>|<.numerico%>| inherit | auto**
Aplicación: **elementos de bloque, imagenes y columnas de tabla

numerico px: establece un ancho/alto fijo de la caja en pixeles
numerico%: establace un ancho/alto fijo de la caja segun un porcentaje del ancho/alto del elemento padre.
unherit: establece un ancho/alto fijo heredado del elemento padre.
auto: es el valor por defecto y determina que el navegador debe calcular el ancho/alto teniendo en cuenta el espacio disponible en la pagina

**Margin, Padding** 

Propiedades: **margin, margin-top, margin-right, margin-botton, margin-left**
Valores: **numerico px, em | numerico%|inherit|auto**
Aplicación:**a todos los elementos(excepto margin-top y margin-botton)**

**margin: 0 auto;** significa margen superior e inferior 0 y margen derecho e izquierdo automatico


Propiedades: **padding, padding-top, padding-right, padding-botton, padding-left**
Valores: **numerico px, em | numerico%|inherit|auto**
Aplicación:**a todos los elementos(excepto padding-top y padding-botton)**

**margin: 0 auto;** significa margen superior e inferior 0 y margen derecho e izquierdo automatico


**Bordes**
Se pueden establecer tres tipos de propiedades a los bordes: el ancho, el color y el estilo.

Ancho > propiedades: **boder-width, border-top-width,...**
Significado: ancho de borde ...
Valores: px, em ..
Aplicación: a todos los elementos
