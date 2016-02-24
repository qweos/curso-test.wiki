# 1. _CSS_ (_Cascading Style Sheets_)

Las **Hojas de estilo en cascada** (_CSS: Cascading Style Sheets_) conforman un lenguaje de estilo, que se puede utilizar conjuntamente con _HTML_, para definir la presentación de los documentos web de forma bastante precisa.

Originalmente, _HTML_ no fue pensado para definir la apariencia y ha estado bastante limitado a la hora de aplicarle forma y estilo a sus elementos. Esto es así porque fue concebido para unos usos distintos a los actuales, ahora mucho más amplios y exigentes.

A diferencia de la maquetación sobre soporte papel, donde el control sobre la forma y aspecto es prácticamente total, antes de la aparición de _CSS_ los diseñadores se encontraban grandes dificultades a la hora de controlar el estilo de los documentos web. 

Entre las prácticas habituales de la época encontrábamos la utilización de tablas para controlar la disposición (_layout_) de los elementos. La complejidad de las tablas aumentaba con la del diseño, por lo que el mantenimiento y los tiempos de carga de las páginas se veía seriamente afectado. Otras técnicas se valían de imágenes (_GIF_) transparentes para ajustar los espacios o del uso de diversos elementos _HTML_ simplemente por cómo eran representados por el navegador, en lugar de por su valor semántico. 

Estos “trucos sucios” solían provocar inconsistencias y comportamientos inesperados en los navegadores porque, en definitiva, intentaban forzar la precisión de los diseños en un medio que originariamente no estaba preparado para tal propósito.


## 2. ¿Y cómo surgió _CSS_? Un poco de historia

_CSS_ no apareció hasta 1996, cinco años después del nacimiento del _WWW_. En un principio, los lenguajes de estilo _HTML_ eran internos, es decir, eran utilizados por el navegador y no estaban disponibles para el autor del documento. Pronto resultó evidente que el control de la presentación debía estar, de alguna manera, separado de las reglas de interpretación internas del navegador y disponible para el autor web. En 1994, [Håkon Wium Lie](https://en.wikipedia.org/wiki/H%C3%A5kon_Wium_Lie) publicó el primer borrador de _Cascading HTML StyleSheets_, las Hojas de estilo en cascada en _HTML_.

Håkon imaginó que el lenguaje de estilo debía combinar las preferencias del creador y del usuario del documento web. Su propuesta se materializaba mediante una “cascada” que seguía múltiples reglas de estilo y un sistema bien definido que determinaba la importancia de cada regla si existía algún conflicto entre ellas. _CSS_ emergió rápidamente como un estándar para el diseño web.

Internet Explorer 3 fue el primer navegador que implementó _CSS_ en agosto de 1996, antes incluso de que _CSS_ fuera una recomendación oficial. Netscape le siguió, y desde entonces, casi todos los navegadores, en mayor o menor medida, han dado soporte a esta tecnología.

## 3. ¿Por qué usar CSS? Separar estructura y presentación: todo son ventajas

La separación completa entre el contenido (estructura) y presentación (estilo o apariencia) tiene las ventajas inherentes de obtener un código más limpio y de menos peso. Supone una situación ideal que permite:

* A los escritores y expertos en documentación y contenidos crear la información sin perder el tiempo en su forma visual.

* A los diseñadores y desarrolladores definir cómo se va a mostrar, y comportar, esa información.

En general, usar _CSS_ tiene como resultados:

* Una **mayor productividad**, disminuyendo el trabajo de producción y mantenimiento.

* **Aumenta la accesibilidad** del documento, al contar con un buen código estructural separado de la presentación visual y del comportamiento: nuestras páginas son más accesibles y entendidas por una mayor audiencia (personas, dispositivos, plataformas).

* **Reducen la cantidad de código** necesario, mejorando el tiempo de respuesta y la velocidad de carga de la página.

## 4 El estándar _CSS_

El _World Wide Web Consortium_ (W3C) publicó la primera recomendación _CSS_ (CSS 1) el 17 de diciembre de 1996. El 12 de mayo de 1998 creó la especificación _CSS 2_ que mejoraba, corregía y ampliaba a la primera edición, ésta también fue revisada el 25 de febrero de 2004 dando lugar a la especificación _CSS 2.1_. 

A medida que el estándar _CSS 2_ se hacía más extenso y versátil, también era más difícil de manejar, por lo que el _W3C_ decidió dividir la versión actual, **_CSS 3_**, en diferentes módulos que llevan su propio ritmo de desarrollo hasta que lleguen al estado de _Recommendation (REC)_.

* La [**referencia oficial de todos los módulos CSS**](https://www.w3.org/TR/#tr_CSS) se encuentra en el W3C.


## 4.1 Anatomía una regla de estilo

![Anatomía de una regla de estilos CSS](http://qweos.net/docs/cursos/frontend_2016/anatomia_css.png)

Una hoja de estilo está formada por una o varias **reglas** que controlan cómo deben representarse los elementos seleccionados.

Cada regla tiene dos partes:

1. Un **selector** que define el elemento, o elementos, _HTML_ a los que se les aplica la regla de estilo.

1. Un **bloque de declaración**, definido entre llaves `{` y `}`. 

La declaración, además, contiene una colección de uno o más conjuntos de **propiedad** y **valor** separados por dos puntos (`:`). 

Cada declaración se termina seguida de un punto y coma (`;`), con la excepción del último conjunto, en el que es opcional añadirlo. Sin embargo, en este manual siempre utilizaremos punto y coma al finalizar cada pareja de propiedad/valor, entendiendo que es un buen hábito para evitar la confusión de cuándo ponerlo y cuándo no.

Las **propiedades** son estilos que queremos aplicar al selector, por ejemplo: `color`, `border`, etc. Las propiedades se acompañan con los **valores** exactos que se quieren establecer, por ejemplo: `red`, `1px`, etc.


## 4.2 ¿Dónde se puede aplicar _CSS_?

### 4.2.1 En un elemento _HTML_ (_inline CSS_)

El estilo puede aplicarse dentro de una etiqueta o elemento _HTML_ concreto. Se denomina **en línea** puesto que se coloca en la misma línea del código al que se quiere aplicar el estilo. Para ello se utiliza el **atributo `style`** junto a la declaración de estilos.

Por ejemplo:

```css
<h2 style=”color: blue; text-transform: uppercase;”>Un encabezado diferente</h2>
```

### 4.2.2 En una página _HTML_ concreta (_embedded CSS_)

El estilo también puede ser definido dentro del encabezado `<head>` del documento _HTML_ y valiéndonos de la etiqueta `<style>`.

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

### 4.2.3 En un sitio web completo (_external CSS_)

Enlazando un archivo .css externo que contiene todas las reglas de estilo. Esta forma es la recomendada y **la única que separa completamente los estilos de la estructura** de los documentos web, lo que nos ofrece varias ventajas:

* Si se realiza alguna modificación en el archivo _CSS_, automáticamente se produce el cambio de estilos en todos los documentos _HTML_ asociados.

* Tenemos un único punto de declaración de estilos, mejorando de esta forma el mantenimiento y modificación de las _CSS_.

* Acelera la carga de las páginas al eliminar las partes de código referentes a los estilos que antes estaban dentro de los documentos _HTML_. Además, el archivo _CSS_ externo no necesita ser descargado por el navegador cada vez que se carga una nueva página _HTML_ que enlaza con él, por lo que se aumenta el rendimiento.

Existen dos formas de enlazar los archivos .css externos:

1. Incluyendo la etiqueta `<link>` dentro del encabezado `<head>` del documento _HTML_. Por ejemplo:

```css
<head>
	...
	<link rel="stylesheet" href="reset.css">
	...
</head>
```

1. Usando `@import` dentro del encabezado `<head>` del documento _HTML_. Por ejemplo:

```css
<head>
	...
	<style>
		@import "estilos.css";
	</style>
	...
</head>
```