Inicialmente HTML estaba diseñado para que el usuario recibiera datos del servidor, pero no para que el usuario enviara datos al servidor, con el din de solucionar esta deficiencia se diseñaron los formularios.

Hay varias formas de construir estos programas pero la mas habitual es utilizar un lenguaje de programación para crear un script en el servidor, los lenguajes mas utilizados son C, Perl, Java, ASP y sobretodo PHP

#####**<.form>**

* Sirve para insertar un formulario en el documento
* **<.form>** es un elemento de bloque que puede contener a su ver a los elementos: input, button, select, option, optgroup, textarea.

#####**<.input>**

* Sirve para insertar un elemento, definido por "type", dentro del formulario.
* Atributos > **%attrs, type (indica el tipo de control de formulario), name (nombre del control), value, size, maxlength, checked, alt, disable, readonly, usemap, ismap, tabindex, acceskey, onfocus, onblur, onselect, onchange, accept.**

#####**<.button>**

* Sirve para insertar un botñon como los creados por input pero con  mas posiblidiades de formato (por ejemplo, incluir imágenes dentro del botón)

|![](http://i.gyazo.com/8058dad8c4d8d2506debaea2ae8fa235.png)|
|------------------------------------------------------------|

#####**<.select>**

* Sirve para insertar un menú de formulario con varias opciones
* Atributos > **%attrs, name, size, multiple, disable, tabindex, onfocus, onblur, onchange**

#####**<.option>**

* Sirve para indicar cada opción de un menú de formulario
* Aatributos > **%attrs, select (este booleano indica que la opcion está preselecionada), disable, label (especifica un rótulo para la opción de menú), value**

#####**<.optgroup>**

* Sirve para defenir grupos de opciones
* Atributos > **%attrs, disable, label**

#####**<.textarea>**

* Sirve para insertar un cuadrado de texto con muchas líneas
* Atributos > **%attrs, name, rows, cols, disabled, readonly, tabindex, acceskey, onfocus, onblur, onseletc, onchange**

#####**<.label>**

* Sirve para asignar un titulo a un control
* Atributos > **%attrs, for, acceskey, onfocus, onblur**

#####**<.fieldset>**

* Sirve para agrupar los controles y sus titulos por temas
*Atributos > **%attrs**

#####**<.legend>**

* Sirve para asignar un rótulo a un fieldset
* Atributos > **%attrs, acceskey**