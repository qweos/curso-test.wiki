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

Las **Hojas de estilo en cascada** (_CSS: Cascading Style Sheets_) conforman un lenguaje de estilo, que se puede utilizar conjuntamente con _HTML_, para definir la presentación de los documentos web de forma bastante precisa.

Originalmente, _HTML_ no fue pensado para definir la apariencia y ha estado bastante limitado a la hora de aplicarle forma y estilo a sus elementos. Esto es así porque fue concebido para unos usos distintos a los actuales, ahora mucho más amplios y exigentes.

A diferencia de la maquetación sobre soporte papel, donde el control sobre la forma y aspecto es prácticamente total, antes de la aparición de _CSS_ los diseñadores se encontraban grandes dificultades a la hora de controlar el estilo de los documentos web. 

Entre las prácticas habituales de la época encontrábamos la utilización de tablas para controlar la disposición (_layout_) de los elementos. La complejidad de las tablas aumentaba con la del diseño, por lo que el mantenimiento y los tiempos de carga de las páginas se veía seriamente afectado. Otras técnicas se valían de imágenes (_GIF_) transparentes para ajustar los espacios o del uso de diversos elementos _HTML_ simplemente por cómo eran representados por el navegador, en lugar de por su valor semántico. 

Estos “trucos sucios” solían provocar inconsistencias y comportamientos inesperados en los navegadores porque, en definitiva, intentaban forzar la precisión de los diseños en un medio que originariamente no estaba preparado para tal propósito.


## 2. ¿Y cómo surgió _CSS_?

_CSS_ no apareció hasta 1996, cinco años después del nacimiento del _WWW_. En un principio, los lenguajes de estilo _HTML_ eran internos, es decir, eran utilizados por el navegador y no estaban disponibles para el autor del documento. Pronto resultó evidente que el control de la presentación debía estar, de alguna manera, separado de las reglas de interpretación internas del navegador y disponible para el autor web. En 1994, [Håkon Wium Lie](https://en.wikipedia.org/wiki/H%C3%A5kon_Wium_Lie) publicó el primer borrador de _Cascading HTML StyleSheets_, las Hojas de estilo en cascada en _HTML_.

Håkon imaginó que el lenguaje de estilo debía combinar las preferencias del creador y del usuario del documento web. Su propuesta se materializaba mediante una “cascada” que seguía múltiples reglas de estilo y un sistema bien definido que determinaba la importancia de cada regla si existía algún conflicto entre ellas. _CSS_ emergió rápidamente como un estándar para el diseño web.

Internet Explorer 3 fue el primer navegador que implementó _CSS_ en agosto de 1996, antes incluso de que _CSS_ fuera una recomendación oficial. Netscape le siguió, y desde entonces, casi todos los navegadores, en mayor o menor medida, han dado soporte a esta tecnología.

## 1.1 ¿Por qué usar CSS? Separar estructura y presentación: todo son ventajas

La separación completa entre el contenido (estructura) y presentación (estilo o apariencia) tiene las ventajas inherentes de obtener un código más limpio y de menos peso. Supone una situación ideal que permite:

* A los escritores y expertos en documentación y contenidos crear la información sin perder el tiempo en su forma visual.

* A los diseñadores y desarrolladores definir cómo se va a mostrar, y comportar, esa información.

En general, usar _CSS_ tiene como resultados:

* Una **mayor productividad**, disminuyendo el trabajo de producción y mantenimiento.

* **Aumenta la accesibilidad** del documento, al contar con un buen código estructural separado de la presentación visual y del comportamiento: nuestras páginas son más accesibles y entendidas por una mayor audiencia (personas, dispositivos, plataformas).

* **Reducen la cantidad de código** necesario, mejorando el tiempo de respuesta y la velocidad de carga de la página.

## 1.2 El estándar _CSS_

El _World Wide Web Consortium_ (W3C) publicó la primera recomendación _CSS_ (CSS 1) el 17 de diciembre de 1996. El 12 de mayo de 1998 creó la especificación _CSS 2_ que mejoraba, corregía y ampliaba a la primera edición, ésta también fue revisada el 25 de febrero de 2004 dando lugar a la especificación _CSS 2.1_. 

A medida que el estándar _CSS 2_ se hacía más extenso y versátil, también era más difícil de manejar, por lo que el _W3C_ decidió dividir la versión actual, **_CSS 3_**, en diferentes módulos que llevan su propio ritmo de desarrollo hasta que lleguen al estado de _Recommendation (REC)_.

* La [**referencia oficial de todos los módulos CSS**](https://www.w3.org/TR/#tr_CSS) se encuentra en el W3C.


## 1.3 Anatomía una regla de estilo

![Anatomía de una regla de estilos CSS](http://qweos.net/docs/cursos/frontend_2016/anatomia_css.png)

Una hoja de estilo está formada por una o varias **reglas** que controlan cómo deben representarse los elementos seleccionados.

Cada regla tiene dos partes:

1. Un **selector** que define el elemento, o elementos, _HTML_ a los que se les aplica la regla de estilo.

1. Un **bloque de declaración**, definido entre llaves `{` y `}`. 

La declaración, además, contiene una colección de uno o más conjuntos de **propiedad** y **valor** separados por dos puntos (`:`). 

Cada declaración se termina seguida de un punto y coma (`;`), con la excepción del último conjunto, en el que es opcional añadirlo. Sin embargo, en este manual siempre utilizaremos punto y coma al finalizar cada pareja de propiedad/valor, entendiendo que es un buen hábito para evitar la confusión de cuándo ponerlo y cuándo no.

Las **propiedades** son estilos que queremos aplicar al selector, por ejemplo: `color`, `border`, etc. Las propiedades se acompañan con los **valores** exactos que se quieren establecer, por ejemplo: `red`, `1px`, etc.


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

```css
<h2 style="color: red;">
	Encabezado
</h2>
```

### 1.4.2 Definiéndolas en el encabezado (`<head>`) del documento _HTML_

Por ejemplo:

```css
<head>
	...
	<style>
		p { color: red; }
	</style>
	...
</head>
```

### 1.4.3 Importándolas de forma externa en el encabezado (`<head>`) del documento _HTML_

Por ejemplo:

```css
<head>
	...
	<style>
		@import "estilos.css";
	</style>
	...
</head>
```


### 1.4.4 Enlazándolas de forma externa en el encabezado del documento.

Por ejemplo:

```css
<head>
	...
	<link rel="stylesheet" href="reset.css">
	...
</head>
```

# 2. Selectores

## 2.1 Selector universal

REV

El selector universal, escrito con el carácter comodín asterisco, se corresponde con cualquier tipo de elemento al que se le puede aplicar una regla de estilo.

Normalmente, su uso es innecesario y puede evitarse.

REV

Existe un selector universal, escrito con el carácter comodín asterisco "*", y se corresponde con cualquier tipo de elemento al que se le puede aplicar una regla de estilo.

Si el selector universal no es el único componente, el asterisco puede omitirse.

Algunos ejemplos:

```css
/* {...}
```

```css
/*.estilo {...}
```

```css
.estilo * {...}
```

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
