# Hojas de estilo en Cascada


Jerarquía, herencia y cascada. 
Selectores, Pseudo-clases y Pseudo elementos habituales. 
Unidades CSS. 
Normalización. 
Box Model. 
Compatibilidad, prefijos propietarios y cuándo podré usar esas reglas de estilo tan molonas.
Colores y tipografía web. 
Efectos visuales + introducción a la animación y transformación CSS. 
Hojas de estilo con súper-vitaminas usando SCSS


***

# 1. _CSS_ (_Cascading Style Sheets_)

REV

Originalmente, HTML no fue pensado para definir la presentación.

CSS se materializa mediante una “cascada” que sigue múltiples reglas de estilo.

REV

CSS es un lenguaje de estilo que se puede utilizar conjuntamente con HTML para definir, de forma bastante precisa, la presentación visual de nuestros documentos Web.

HTML siempre ha estado limitado a la hora de aplicarle forma y estilo a un documento. Esto es así porque fue concebido para unos usos distintos a los actuales, ahora mucho más amplios y exigentes.

Antes de la aparición de las Hojas de estilo en cascada (CSS: Cascading Style Sheets), los diseñadores tenían que conformarse con sacar el máximo provecho a la presentación usando los elementos HTML, diseñados únicamente para la estructura, olvidando, en la mayoría de los casos, su función original. Se utilizaban (y, lamentablemente, aun se utilizan) técnicas tales como la utilización de tablas para la maquetación de la interfaz de usuario (GUI), imágenes (GIF) transparentes para ajustar los elementos, utilización de etiquetas que no pertenecían a la definición estándar, etc.

Estos “trucos”, en muchos casos, provocaban comportamientos inesperados en los navegadores y, aun utilizándolos, los diseñadores fracasaban en su intento por la dificultad con la que se encontraban a la hora de maquetar las páginas, ya que muchos de ellos venían maquetando páginas sobre soporte papel, donde el control sobre la forma del documento es total.

REV: Quién

CSS no apareció hasta 1996, cinco años después del nacimiento del WWW. En un principio, los lenguajes de estilo HTML eran internos, utilizados por el navegador y no disponibles para el autor del documento. Pronto resultó evidente que el control de la presentación debía estar, de alguna manera, separado de las reglas de interpretación internas del navegador y disponible para el autor Web. En 1994, Håkon Wium Lie publicó el primer borrador de Cascading HTML StyleSheets, las Hojas de estilo en cascada en HTML.

Håkon imaginó que el lenguaje de estilo debía combinar, de alguna manera, las preferencias del autor y del usuario. Su propuesta se materializaba mediante una “cascada” que seguía múltiples reglas de estilo y un sistema bien definido que determinaba la importancia de cada regla si existía algún conflicto entre ellas.

CSS emergió rápidamente como un estándar para el diseño Web, en parte, como reacción ante el uso excesivo de complejas tablas, cuyo mantenimiento y carga eran nefastos, que intentaban forzar la precisión de los diseños en un medio que originariamente no estaba preparado para tal propósito.

El World Wide Web Consortium (W3C) publicó la primera recomendación CSS (CSS 1) el 17 de diciembre de 1996. El 12 de mayo de 1998 creó la especificación CSS 2 que mejoraba, corregía y ampliaba a la primera edición, ésta también fue revisada el 25 de febrero de 2004 dando lugar a la especificación CSS 2.1. En el momento de escribir estas líneas, CSS 3 está en desarrollo.

Internet Explorer 3 fue el primer navegador que implementó CSS en agosto de 1996, antes incluso de que CSS fuera una recomendación oficial. Netscape le siguió, y desde entonces, casi todos los navegadores, en mayor o menor medida, han dado soporte a esta tecnología.

## 1.1 ¿Por qué usar CSS? Separar estructura y presentación: todo son ventajas

La separación completa entre el contenido (estructura) y presentación (estilo o apariencia) tiene las ventajas inherentes de obtener un código más limpio y de menos peso. Supone una situación ideal que permite, por una parte, a los escritores y expertos en documentación y contenidos crear la información sin perder el tiempo en su forma visual y, por otra, a los diseñadores y desarrolladores definir cómo se va a mostrar, y comportar, esa información.

En general, usar CSS tiene como resultados:

* Una mayor productividad, disminuyendo el trabajo de producción y mantenimiento.

* Aumenta la accesibilidad del documento, al contar con un buen código estructural separado de la presentación visual y del comportamiento: nuestras páginas son accesibles y entendidas por una mayor audiencia (personas, dispositivos, plataformas).

* Reducen la cantidad de código necesario, mejorando el tiempo de respuesta y la velocidad de presentación de la página.

## 1.2 El estándar _CSS_

REV

Ref. doc oficial

REV

The powers that be have decided to split CSS3 into multiple ‘modules’, as the monolithic CSS2 would have become far too unwieldy when expanded to the degree that CSS3 has been. Splitting CSS into modules also allows the W3C to bring those modules up to Recommendation level at different rates.

https://www.w3.org/TR/#tr_CSS

## 1.3 Anatomía una regla de estilo

Una regla de estilo: selector, propiedad y valor (declaración)

REV

http://nimbupani.com/css-vocabulary.html

CSS Vocabulary

    Property: The style that you are applying to a selector, e.g. border.
    Value: The value that the property can have, e.g. 1px.
    Keyword: A word that is defined within the CSS specs and hence must never appear within quotes when used. E.g. red, solid, dotted.

    Length Units:Values can be declared in units (e.g., 1px, 2%). This summarizes major units you should be concerned with.
    Functional Notation: Any value that is specified as a function (an identifier followed by ()). Mainly used to denote colors, URIs, attributes, and transforms: e.g. rgba(0, 0, 0, 0.5), url('im.png'), attr('href'), scale(20). Here are some more details on functional notation.

    Declaration: The set of property names and values like so:

    background: red;

    Declaration Block: A set of declarations within {}, e.g.

    {
    clear: both;
    color: sky; 
    }

    Rule or Rule Set: Selector(s) followed by a declaration block. E.g.

    #lovelyweather {
    clear: both;
    color: skyblue;
    }  



## 1.4 ¿Dónde aplicar _CSS_?

REV

Dónde aplicar estilos: inline, head (https://medium.com/coding-design/f98103d09ce1) y externas

El modo de funcionamiento de las CSS consiste en definir, mediante una sintaxis especial, la forma de presentación que le aplicaremos a: 
Un Sitio Web entero. Con el uso de CSS, los autores pueden cambiar todo el diseño de un sitio con sólo modificar la hoja de estilos del mismo, en lugar de actualizar las etiquetas en cada uno de los documentos HTML existentes en el mismo.
Un documento HTML, se puede definir el estilo, a través de un pequeño trozo de código en la cabecera del documento HTML, a toda la página.
Una porción del documento, aplicando estilos en un determinado lugar de la página.
Un elemento o etiqueta, llegando incluso a poder definir varios estilos diferentes para una única etiqueta dependiendo del contexto donde se encuentre.

### 1.4.1 En un elemento (_inline_)

Por ejemplo:

´´´css
<h2 style="color: red;">
	Encabezado
</h2>
´´´

### 1.4.2 Definiéndolas en el encabezado (`<head>`) del documento _HTML_

Por ejemplo:

´´´css
<head>
	...
	<style>
		p { color: red; }
	</style>
	...
</head>
´´´

### 1.4.3 Importándolas de forma externa en el encabezado (`<head>`) del documento _HTML_

Por ejemplo:

´´´css
<head>
	...
	<style>
		@import "estilos.css";
	</style>
	...
</head>
´´´


### 1.4.4 Enlazándolas de forma externa en el encabezado del documento.

Por ejemplo:

´´´css
<head>
	...
	<link rel="stylesheet" href="reset.css">
	...
</head>
´´´

# 2. Selectores

## 2.1 Selector universal

REV

El selector universal, escrito con el carácter comodín asterisco, se corresponde con cualquier tipo de elemento al que se le puede aplicar una regla de estilo.

Normalmente, su uso es innecesario y puede evitarse.

REV

Existe un selector universal, escrito con el carácter comodín asterisco "*", y se corresponde con cualquier tipo de elemento al que se le puede aplicar una regla de estilo.

Si el selector universal no es el único componente, el asterisco puede omitirse.

Algunos ejemplos:

´´´css
/* {...}
´´´

´´´css
/*.estilo {...}
´´´

´´´css
.estilo * {...}
´´´

## 2.2 Selectores de etiquetas

Aplican estilo sobre elementos HTML

***


Box model:
*  http://www.chenhuijing.com/blog/that-navigation-bar-design/

Selectores:
* Selectores pro: https://www.sitepoint.com/premium/courses/css-selectors-targeting-html-like-a-pro-2876
* http://learn.shayhowe.com/advanced-html-css/complex-selectors/
* Selectores interactivo: http://benhowdle.im/cssselectors/

Animaciones/transformaciones:
* 3d transforms: http://rupl.github.io/unfold/
* https://codyhouse.co/course/mastering-css-transitions-transformations-animations/

* http://www.sitepoint.com/12-little-known-css-facts/

* http://mdo.github.io/code-guide/
* http://cssguidelin.es/
* http://enjoycss.com/
* http://adamschwartz.co/magic-of-css/
* quiz CSS: http://davidshariff.com/quiz/
* Viejuno: http://css3generator.com/
* http://www.css3.info/

http://www.thedotpost.com/2015/12/rachel-andrew-the-new-css-layout

* [Flexbox playground (codepen)](http://codepen.io/enxaneta/full/adLPwv/)

* libro: [CSS3 for Web Designers (Second Edition), de Dan Cederholm](https://abookapart.com/products/css3-for-web-designers)
* libro: [Sass for Web Designers, de Dan Cederholm](https://abookapart.com/products/sass-for-web-designers)
* libro: [HTML5 & CSS3 for the Real World, de Alexis Goldstein, Louis Lazaris y Estelle Weyl](http://www.sitepoint.com/store/html5-css3-for-the-real-world/)
* libro: [Sass & Compass For Designers, de Ben Frain](http://sassandcompass.com/)


* _Screencast_: [Introduction to Sass](https://www.youtube.com/watch?v=aTaaohyPtnY)


Tablas responsive
http://gergeo.se/RWD-Table-Patterns/
http://elvery.net/demo/responsive-tables/

***
© MMXVI José R. Quevedo y Carlos Hernández

![Licencia Creative Commons](https://i.creativecommons.org/l/by-nc-nd/3.0/88x31.png)

Esta obra está bajo una [licencia Creative Commons](http://creativecommons.org/licenses/by-nc-nd/3.0/) (Reconocimiento-NoComercial-SinObraDerivada 3.0 Unported). No está permitido publicar total o parcialmente este documento sin el consentimiento previo y por escrito de los autores, excepto en citas de pequeños fragmentos entrecomillados indicando la fuente y autoría.