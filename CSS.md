# Hojas de estilo en Cascada

En esta unidad:

* 1. _CSS_ (_Cascading Style Sheets_)
	* 1.1 ¿Y cómo surgió _CSS_? Un poco de historia
	* 1.2. ¿Por qué usar CSS? Separar estructura y presentación: todo son ventajas
* 2. El estándar _CSS_
	* 2.1 Anatomía de una regla de estilo
	* 2.2 ¿Dónde se puede aplicar _CSS_?
		* 2.2.1 En un elemento _HTML_ (_inline CSS_)
		* 2.2.2 En una página _HTML_ concreta (_embedded CSS_)
		* 2.2.3 En un sitio web completo (_external CSS_)
* 3. Fundamentos de _CSS_
	* 3.1 Herencia (_Inheritance_)
	* 3.2 Cascada (_Cascade_)
	* 3.3 Modelo de caja (_Box model_)
	* 3.4 Bola extra: Box sizing: ¿sumas o restas?
* 4. CSS también es bello: sangrado y comentarios
	* 4.1 Sangrado
	* 4.2 Comentarios: `/* … */`
* 5. Selectores
	* 5.1 Selector universal
	* 5.2 Selectores de etiquetas
	* 5.3 Selectores de clase
	* 5.4 Selectores de clase múltiples
	* 5.5 Selectores de ID
	* 5.6 Selectores descendientes
	* 5.7 Selectores hermanos adyacentes
	* 5.8 Selectores de atributo
	* 5.9 Pseudo-clases
	* 5.10 Pseudo-elementos
	* 5.11 Agrupación de selectores
	* 5.12 Más selectores
* 6. Bola extra: Prefijos propietarios (_Vendor-prefixes_)
* 7. Propiedades _CSS_
* 8. Prueba, valida y vuelve a probar
	* 8.1 Validación
	* 8.2 Compatibilidad (_cross-browser testing_)
* 9. Si quieres seguir aprendiendo…

# 1. _CSS_ (_Cascading Style Sheets_)

Las **Hojas de estilo en cascada** (_CSS: Cascading Style Sheets_) conforman un lenguaje de estilo para definir, de forma bastante precisa, la presentación de los documentos web.

## 1.1. ¿Y cómo surgió _CSS_? Un poco de historia

Originalmente, _HTML_ no fue pensado para definir la apariencia y durante varios años estuvo muy limitado a la hora de aplicarle forma y estilo a sus elementos. Esto es así porque fue concebido para unos usos distintos a los actuales, actualmente mucho más amplios y exigentes.

_CSS_ no apareció hasta 1996, cinco años después del nacimiento del _WWW_. En un principio, los lenguajes de estilo _HTML_ eran internos, es decir, eran utilizados por el navegador y no estaban disponibles para el autor del documento. Pronto resultó evidente que el control de la presentación debía estar separado de las reglas de interpretación internas del navegador y disponible para el diseñador web. En 1994, [Håkon Wium Lie](https://en.wikipedia.org/wiki/H%C3%A5kon_Wium_Lie) publicó el primer borrador de _Cascading HTML StyleSheets_, las Hojas de estilo en cascada en _HTML_.

Håkon imaginó que el lenguaje de estilo debía combinar las preferencias del autor y del usuario del documento web. Su propuesta se materializaba mediante una “cascada” que seguía múltiples reglas de estilo y un sistema bien definido que determinaba la importancia de cada regla si existía algún conflicto entre ellas. _CSS_ emergió rápidamente como un estándar para el diseño web.

Internet Explorer 3 fue el primer navegador que implementó parcialmente _CSS_, en agosto de 1996, antes incluso de que _CSS_ fuera una recomendación oficial del _W3C_. Netscape le siguió, y desde entonces, casi todos los navegadores, en mayor o menor medida, han dado soporte a este estándar.

A diferencia de la maquetación sobre soporte papel, donde el control sobre la forma y aspecto es prácticamente total, antes de la aparición de _CSS_ los diseñadores se encontraban con grandes dificultades a la hora de controlar el estilo de los documentos web. 

Hasta que _CSS_ se fue extendiendo, una práctica habitual en la segunda mitad de los noventa era la utilización de tablas (`<table>`) para controlar la disposición (_layout_) de los elementos. La complejidad de las tablas aumentaba con la del diseño, por lo que el mantenimiento y los tiempos de carga de las páginas se veía seriamente afectado. Otras técnicas se valían de imágenes (_GIF_) transparentes para ajustar los espacios o del uso de diversos elementos _HTML_ simplemente por cómo eran representados por el navegador, en lugar de por su valor semántico. 

Estos “trucos sucios” solían provocar inconsistencias y comportamientos inesperados en los navegadores porque, en definitiva, intentaban forzar la precisión de los diseños en un medio que originariamente no estaba preparado para tal propósito.

## 1.2. ¿Por qué usar CSS? Separar estructura y presentación: todo son ventajas

La separación completa entre el contenido (estructura) y presentación (estilo o apariencia) tiene las ventajas inherentes de obtener un código más limpio y de menos peso. Supone una situación ideal que permite:

* A los expertos en documentación y contenidos crear la información sin perder el tiempo en su formato visual.

* A los diseñadores y desarrolladores definir cómo se va a mostrar, y comportar, esa información.

En general, usar _CSS_ tiene como resultados:

* Una **mayor productividad**, disminuyendo el tiempo de creación y mantenimiento.

* **Aumenta la accesibilidad** del documento, al contar con un buen código estructural (_HTML_) separado de la presentación (_CSS_) y del comportamiento (_JavaScript_), nuestras páginas son más accesibles y entendidas por una mayor audiencia (personas, dispositivos y plataformas).

* **Reducen la cantidad de código** necesario, mejorando el tiempo de respuesta y la velocidad de carga de las páginas.

## 2. El estándar _CSS_

El _World Wide Web Consortium_ (W3C) publicó la primera recomendación _CSS_ (CSS 1) el 17 de diciembre de 1996. El 12 de mayo de 1998 creó la especificación _CSS 2_ que mejoraba, corregía y ampliaba a la primera edición. Ésta también fue revisada el 25 de febrero de 2004 dando lugar a la especificación _CSS 2.1_. 

A medida que el estándar _CSS 2_ se hacía más extenso y versátil, también era más difícil de manejar, por lo que el _W3C_ decidió dividir la versión actual, **_CSS 3_**, en diferentes módulos que llevan su propio ritmo de desarrollo hasta que lleguen al estado de _Recommendation (REC)_.

* La [**referencia oficial de todos los módulos CSS**](https://www.w3.org/TR/#tr_CSS) se encuentra en el W3C.


## 2.1 Anatomía de una regla de estilo

![Anatomía de una regla de estilos CSS](http://qweos.net/docs/cursos/frontend_2016/anatomia_css.png)

Una hoja de estilo está formada por una o varias **reglas** que controlan cómo deben representarse los elementos seleccionados.

Cada regla tiene dos partes:

1. Un **selector** que define el elemento, o elementos, _HTML_ a los que se les aplica la regla de estilo.

1. Un **bloque de declaración**, definido entre llaves `{` y `}`. 

La declaración, además, contiene una colección de uno o más conjuntos de **propiedad** y **valor** separados por dos puntos (`:`). 

Cada declaración se termina seguida de un punto y coma (`;`), con la excepción del último conjunto, en el que es opcional añadirlo. Sin embargo, en este manual siempre utilizaremos punto y coma al finalizar cada pareja de propiedad/valor, entendiendo que es un buen hábito para evitar la confusión sobre cuándo ponerlo y cuándo no.

Las **propiedades** son estilos que queremos aplicar al selector, por ejemplo: `color`, `border`, etc. Las propiedades se acompañan con los **valores** exactos que se quieren establecer, por ejemplo: `red`, `1px`, etc.


## 2.2 ¿Dónde se puede aplicar _CSS_?

### 2.2.1 En un elemento _HTML_ (_inline CSS_)

El estilo puede aplicarse dentro de una etiqueta o elemento _HTML_ concreto. Se denomina **en línea** puesto que se coloca en la misma línea del código al que se quiere aplicar el estilo. Para ello se utiliza el **atributo `style`** junto a la declaración de estilos.

Este método ensucia el código puesto que mezcla los estilos (_CSS_) con el contenido (_HTML_). Por tanto, su uso es muy poco recomendable. 

Por ejemplo:

```css
<h2 style=”color: blue; text-transform: uppercase;”>Un encabezado diferente</h2>
```

### 2.2.2 En una página _HTML_ concreta (_embedded CSS_)

El estilo también puede ser definido dentro del encabezado `<head>` del documento _HTML_, valiéndonos de la etiqueta `<style>`:


```css
<head>
	...
	<style>
		p { color: red; }
	</style>
	...
</head>
```

Aunque esta técnica permite un código algo más “limpio”, ya que agrupa a todas las reglas de estilo en el encabezado del documento web, sigue forzando a que estilos y contenidos estén combinados en el mismo código _HTML_.


### 2.2.3 En un sitio web completo (_external CSS_)

Enlazando un archivo _.css_ externo que contiene todas las reglas de estilo. Esta forma es la recomendada y **la única que separa completamente los estilos (_CSS_) de la estructura (_HTML_)** de los documentos web. Como mencionábamos al principio, esto nos ofrece varias ventajas:

* Permite la **reutilización** de las reglas de estilos para varios documentos _HTML_. Si se realiza alguna modificación en el archivo _CSS_, automáticamente se produce el cambio de estilos en todos los documentos _HTML_ asociados.

* Tenemos **un único lugar** para declarar estilos, mejorando de esta forma el mantenimiento y modificación de las _CSS_.

* **Acelera la carga** de las páginas al eliminar las partes de código referentes a los estilos que antes estaban dentro de los documentos _HTML_. Además, el archivo _CSS_ externo no necesita ser descargado por el navegador cada vez que se carga una nueva página _HTML_ que enlaza con él, por lo que se aumenta el rendimiento.

Existen dos formas de enlazar los archivos _.css_ externos:

* 1) Incluyendo la etiqueta `<link>` dentro del encabezado `<head>` del documento _HTML_. Por ejemplo:

```css
<head>
	...
	<link rel="stylesheet" href="reset.css">
	...
</head>
```

* 2) Usando la regla [`@import`](https://www.w3.org/TR/css-cascade-3/#at-import). Por ejemplo:

```css
<head>
	...
	<style>
		@import "estilos.css";
	</style>
	...
</head>
```

## 3. Fundamentos de _CSS_

Existen tres conceptos fundamentales en _CSS_ que permiten que las cosas funcionen armoniosamente:

1. La **herencia** de estilo.
1. La **cascada** de las hojas de estilo.
1. El **modelo de caja**.

Es bastante probable que un elemento tenga asociado más de un estilo. La **herencia** y la **cascada** establecen las normas sobre cómo se deben aplicar los estilos sin que existan conflictos entre los elementos.

### 3.1 Herencia (_Inheritance_)

La herencia funciona del mismo modo que en _HTML_. Existen elementos “padres” que contienen a otros elementos “hijos”, descendientes del primero.

Un “padre” puede varios “hijos”, pero un “hijo” solo puede tener un único “padre”.

Algunos valores de estilo son heredados por los hijos de un elemento en la estructura del documento. Cada propiedad define si se hereda o no. También es posible forzar la herencia a través del valor `inherit`.

Por ejemplo:

Supongamos que hay un elemento `h1` con un elemento enfatizado (`em`) dentro:

```html
<h1>El título es <em>importante</em></h1>
```

Si no se ha asignado ningún color al elemento `<em>`, la palabra "importante" heredará el color del elemento padre. Por ejemplo, si `h1` tiene un color azul, el elemento `<em>` será también azul.

Si queremos evitar que un elemento hijo adquiera los estilos heredados del elemento padre que lo contiene, la solución pasa por definir una **regla de estilo más específica** para el elemento hijo:

```css
body { font-family: Times; }
p { font-family: Arial; }
```

En el ejemplo anterior la familia tipográfica determinada para todo el documento es una Times, por defecto, `<p>` heredará este estilo. Para evitarlo, podemos crear una regla específica para dicho elemento.

* _Screencast_: [HTML y CSS Esencial - Herencia](https://www.youtube.com/watch?v=7UD0VniqJX0)

#### _CSS Specificity_

Antes de continuar, deberías entender la **especificidad** en _CSS_:

* _Screencast_: [HTML y CSS Esencial - Especificidad](https://www.youtube.com/watch?v=nBzVvBxTQPU)
* [Specificity, en SitePoint](http://www.sitepoint.com/web-foundations/specificity/)
* [CSS Specificity](http://cssspecificity.com/)
* [Specificity, en HTML Dog](http://www.htmldog.com/guides/css/intermediate/specificity/)
* [CSS Specificity: Things You Should Know](https://www.smashingmagazine.com/2007/07/css-specificity-things-you-should-know/)


### 3.2 Cascada (_Cascade_)

Las hojas de estilo pueden tener tres orígenes diferentes: el **autor**, el **usuario** y la **aplicación**:

* **Autor**. El diseñador, o creador, de las páginas puede definir sus estilos, y como hemos visto, incluirlos en el propio documento _HTML_ o enlazarlos con archivos externos.

* **Usuario**. El usuario de las páginas también puede declarar estilos para un documento concreto.

* **Aplicación**. Los navegadores también aplican una hoja de estilo predeterminada. De esta forma, cualquier propiedad que no sea modificada por el autor o el usuario, mantendrá el estilo por defecto de la aplicación de usuario. Por ejemplo, el elemento `<em>` se representa usando una fuente itálica por este motivo. 

Las hojas de estilo con estos tres orígenes se superpondrán en su acción e interactuarán de acuerdo a un concepto denominado **cascada**. 

La **cascada _CSS_**, asigna un “peso” determinado a cada regla de estilo. Cuando varias reglas de orígenes diferentes se aplican, la de mayor importancia toma preferencia para evitar conflictos entre ellas.

De forma predefinida, las reglas de estilo siguen este orden básico, de mayor a menor importancia:

1. Las creadas por el autor.
1. Las definidas por el usuario.
1. Las incluidas por la aplicación.

Las hojas de estilo importadas (externas) también forman la cascada y **su “importancia” depende del orden** en las que han sido vinculadas.

Existe una forma de saltarse la cascada utilizando [la regla **`!important`**](http://webdesign.about.com/od/css/f/blcssfaqimportn.htm).

Más:

* [Documentación oficial _W3C_ - Cascading](https://www.w3.org/TR/css-cascade-3/#cascading)
* [The Cascade](http://www.sitepoint.com/web-foundations/cascade/)

#### Normalización

Los estilos que aplican de forma predeterminada los navegadores presentan variaciones, por lo que algunos elementos _HTML_ se pueden mostrar de forma diferente dependiendo del navegador en el que se visualicen. Para evitar esto, existen algunas [reglas de estilo que intentan “igualar” esas inconsistencias](https://es.wikipedia.org/wiki/Reset_CSS), entre las más populares encontramos:

* [Normalize.css](http://necolas.github.io/normalize.css/)
* [Reset CSS](http://meyerweb.com/eric/tools/css/reset/)


### 3.3 Modelo de caja (_Box model_)

El modelo de caja (_Box model_) es una herramienta visual de presentación que posee _CSS_. El _Box model_ define que **cualquier elemento de un documento _HTML_ puede representarse dentro de una caja rectangular** imaginaria. Estas cajas tienen una serie de propiedades de estilo que pueden aplicarse alrededor del contenido al que envuelven: 

* El **relleno** (`padding`)
* El **borde** (`border`)
* El **margen** (`margin`)

![Box Model CSS visto en perspectiva](http://qweos.net/docs/cursos/frontend_2016/3d-box-model.png)

_(CC) [Jon Hicks](http://www.hicksdesign.co.uk/boxmodel/)_

#### Algunos detalles importantes

Siempre que las cajas se dispongan verticalmente en el flujo normal del documento, los márgenes superior e inferior se superponen (según el _W3C_: “entran el colisión”). Por tanto, la distancia entre los bordes no es la suma de ambos márgenes, sino solo el tamaño del margen mayor.

Los márgenes que se “tocan” en los lados izquierdo y derecho no entran en colisión. En este caso, tal y como era de esperar, la distancia entre bordes es la sumatoria de los márgenes adyacentes.

Más sobre el Modelo de caja:

* _Screencast_: [HTML y CSS Esencial - El modelo de caja (box-model)](https://www.youtube.com/watch?v=CLbucbxTn54)
* [Make better Web pages by understanding the CSS box model](http://www.techrepublic.com/article/make-better-web-pages-by-understanding-the-css-box-model/)
* [Understanding the box model by building a navigation bar](https://www.chenhuijing.com/blog/that-navigation-bar-design/)
* [The CSS Box Model](https://css-tricks.com/the-css-box-model/)

### 3.4 Bola extra: Box sizing: ¿sumas o restas?

Tradicionalmente, la interpretación del tamaño del rectángulo definido por el _Box model_ ha seguido un diseño aditivo, es decir, es la **suma** del tamaño del contenido, su `padding` y `border`. Este cálculo era poco intuitivo porque obligaba a conocer los valores de relleno y borde para obtener el tamaño final del elemento. 

Con la especificación _CSS 3_, el _W3C_ introdujo la propiedad **`box-sizing`** que permite al autor elegir de qué forma se calcula el tamaño de la caja, es decir, sumando o restando los valores de `padding` y `border` al contenido.

De esta forma, con **`box-sizing: content-box;`** (_opción predeterminada_), se suman los valores de `padding` y `border` al contenido. Por el contrario, aplicando la regla de estilo **`box-sizing: border-box;`** se mantiene el tamaño a pesar de que se añada un relleno o borde.

![Ejemplos de Box-sizing con CSS](http://qweos.net/docs/cursos/frontend_2016/box-sizing.png)
  
_© css-tricks.com_

Más sobre _Box Sizing_:

* [Box Sizing - CSS-Tricks Almanac](https://css-tricks.com/almanac/properties/b/box-sizing/)
* [Box-Sizing: The Secret to Simple CSS Layouts](http://blog.teamtreehouse.com/box-sizing-secret-simple-css-layouts)


# 4. _CSS_ también es bello: sangrado y comentarios

![Ejemplos de comentarios en el código CSS](http://qweos.net/docs/cursos/frontend_2016/css_bello.png)

Al igual que _HTML_, el código _CSS_ también debe ser bello, es decir, elegante en su sintaxis, fácil de entender, sencillo de mantener y rápido en cargar. Debe ser compatible con los estándares web y sin elementos superfluos e innecesarios que dificulten la accesibilidad o la la experiencia de uso.

## 6.1 Sangrado

El sangrado (_indentation_) de los elementos en el código _CSS_ ayuda a entender la agrupación de las diferentes reglas de estilo y facilita la localización rápida de errores.

## 6.2 Comentarios: `/* … */`

A medida que aumentamos la complejidad de las reglas de estilo, el código puede convertirse en algo casi ilegible, para ello _CSS_ también cuenta con la posibilidad de insertar comentarios que ayudan a las personas que desarrollan y mantienen el código.

Los comentarios _CSS_ comienzan con la etiqueta `/*` y se cierran con esta otra `*/`. Entre ellas podemos insertar cualquier texto o aclaración, el mismo no se mostrará en el navegador tan solo se verá en el código _CSS_.

# 5. Selectores

## 5.1 Selector universal

Existe un selector universal, escrito con el carácter comodín asterisco `*`, y se corresponde con **cualquier tipo de elemento** al que se le puede aplicar una regla de estilo.

Si el selector universal no es el único componente, el asterisco puede omitirse. De hecho, normalmente, su uso es innecesario y puede evitarse.

Algunos ejemplos:

```css
	* {...}
```

```css
*.estilo {...}
```

```css
.estilo * {...}
```

## 5.2 Selectores de etiquetas

También denominados selectores de tipo, se corresponden con el nombre de un elemento en el lenguaje estructural del documento, es decir, aplican estilo sobre los elementos _HTML_ existentes.

Supongamos este _HTML_:

```html
<section>
	<h1>...</h1>
	<p>...</p>
</section>
```

Y estas reglas de estilo:

```css
h1 {...}
```

Solo a los elementos `<h1>` del documento _HTML_ se le aplicarán los estilos que se definan en _CSS_.


## 5.3 Selectores de clase

Es una forma especial de selector que puede asociarse a cualquier elemento _HTML_.

Supongamos este _HTML_:

```html
<section>
  <h1 class="estilo">...</h1>
  <p class="estilo">...</p>
</section>
```

Y estas reglas de estilo:

```css
.estilo {...}
```

Solo a los elementos con la clase `.estilo` del documento _HTML_ estarán afectados por los estilos que se definan en _CSS_.

## 5.4 Selectores de clase múltiples

Una forma avanzada de aplicar el caso anterior.

_HTML_:

```html
<section>
  <h1 class="graficos">...</h1>
  <p class="graficos vectoriales">...</p>
</section>
```

_CSS_:

```css
.graficos {...}
.graficos.vectoriales {...}
```

## 5.5 Selectores de ID

Es una forma especial de selector que puede asociarse a cualquier elemento _HTML_, pero a diferencia de `class`, `id` tiene un **valor único** que no puede repetirse.

_HTML_:

```html
<div>
  <h1 id="estilo">...</h1>
  <p class="estilo">...</p>
</div>
```

_CSS_:

```css
#estilo {...}
```

En el ejemplo anterior, la regla de estilo solo se aplicará al elemento `<h1>` y ningún otro elemento del documento _HTML_ puede tener otro `id` con el valor `estilo`.

## 5.6 Selectores descendientes

Únicamente se aplicarán los estilos a los elementos que se encuentren dentro del contexto definido.

_HTML_:

```html
<h2>...</h2>
<article>
  <h2>Este encabezado está afectado</h2>
  <div>
    <h2>Este encabezado también</h2>
  </div>
</article>
```

_CSS_:

```css
article h2 {...}
```

La regla de estilo anterior solo se aplicará a los elementos `<h2>` que se encuentren dentro de un `<article>`.

## 5.7 Selectores hermanos adyacentes

Únicamente se aplicarán los estilos cuando los elementos tienen el mismo padre (son hermanos) y, además, uno está inmediatamente a continuación del otro (adyacente).

_HTML_:

```html
<p>...</p>
<section>
  <p>...</p>
  <h2>...</h2>
  <p>Párrafo seleccionado</p>
  <div>
    <p>...</p>
  </div>
  <p>...</p>
</section>
```

_CSS_:

```css
h2 + p {...}
```

## 5.8 Selectores de atributo

Es posible aplicar reglas de estilo dependiendo de los atributos o sus valores. Algunos ejemplos básicos:

_CSS_:

* Con un **atributo** determinado.

```css
img[alt] {...}
```

* Con un atributo con un **valor exacto**.

```css
img[alt="casa"] {...}
```

* Con un atributo que **contiene** un valor.

```css
a[href*="login"] {...}
```

* Con un atributo que **comienza** con un valor.

```css
a[href^="http"] {...}
```

* Con un atributo que **termina** con un valor

```css
a[href$=".pdf"] {...}
```

## 5.9 Pseudo-clases

Similares a los selectores de clase `class`, pero hacen referencia al estado, posición o estructura de un elemento. Algunas pseudo-clases básicas:

_CSS_:

* Pseudo-clases de enlaces.

```css
a:link {...}
a:visited {...}
```

* Pseudo-clases de estado.

```css
:hover {...}
:active {...}
:focus {...}
```

* Pseudo-clases de posición.

```css
:first-child {...}
:last-child {...}
```

## 5.10 Pseudo-elementos

Permiten aplicar estilos a elementos dinámicos que en realidad no existen en el documento _HTML_ como tales.

_CSS_:

```css
:first-letter {...}
:first-line {...}
:before {...}
:after {...}
```

Más: 

* [Learning To Use The :before And :after Pseudo-Elements In CSS](https://www.smashingmagazine.com/2011/07/learning-to-use-the-before-and-after-pseudo-elements-in-css/)

## 5.11 Agrupación de selectores

Si separamos los selectores con coma, logramos aplicar estilos comunes en una única declaración, optimizando el código, su mantenimiento y los tiempos de carga.

_HTML_:

```html
<h1>...</h1>
<h2>...</h2>
<h3>...</h3>
```

Supongamos estas reglas _CSS_:

```css
h1 { color: red; }
h2 { color: red; }
h3 { color: red; }
```

Son equivalentes a:

```css
h1, h2, h3 { color: red; }
```


## 5.12 Más selectores

Las posibilidades que nos ofrecen los selectores son muy potentes, a continuación una una visión más completa:


* [Complex Selectors](http://learn.shayhowe.com/advanced-html-css/complex-selectors/)
* [The 30 CSS Selectors You Must Memorize](http://code.tutsplus.com/tutorials/the-30-css-selectors-you-must-memorize--net-16048)
* [CSS Tricks Almanac - Selectors](https://css-tricks.com/almanac/selectors/)
* _Para jugar un poco: [Learn CSS Selectors interactively](http://benhowdle.im/cssselectors/)
* _El estándar_: [W3C - Selectors Level 3](https://www.w3.org/TR/css3-selectors/)
* _Working draft_: [W3C - Selectors Level 4](https://www.w3.org/TR/selectors4/)

# 6. Bola extra: Prefijos propietarios (_Vendor-prefixes_)

![Ejemplo de prefijos propietarios en los principales navegadores](http://qweos.net/docs/cursos/frontend_2016/vendor_prefixes.png)

Los prefijos propietarios o _Vendor-prefixes_ permiten aplicar parte de las especificaciones _CSS_ que aún están siendo desarrolladas y aún no forman parte de la especificación o estándar final.

Estos prefijos, como `-webkit-`, `-moz-`, `-o-` o `-ms-`, se anteponen al nombre de la propiedad de estilo para que el navegador correspondiente reconozca esa característica.

Como herramienta que nos permite probar propiedades y valores de estilo de forma experimental, debe ser usado con suma precaución.

Más:

* [What are the Vendor Prefixes?](https://davidwalsh.name/vendor-prefixes)

# 7. Propiedades _CSS_

La especificación _CSS 3_ es extensa y está en evolución, por lo que lo mejor para conocer sus principales propiedades de estilo es recurrir a la documentación oficial o valernos de algunos recursos como:

* _Un libro básico_: [Jump Start CSS, de Louis Lazaris](https://www.sitepoint.com/premium/books/jscss1/online/index) - ([ePub](https://drive.google.com/file/d/0B7X9FlOwHFlsb01MZ2F5bmo0Y0U/view?usp=sharing))
* _Libro_: [CSS3 Foundations, de Ian Lunn](http://eu.wiley.com/WileyCDA/WileyTitle/productCd-1118356543.html) - ([PDF](https://drive.google.com/file/d/0B7X9FlOwHFlsSi1lNEYtcGlWU00/view?usp=sharing))
* _Libro_: [CSS3 for Web Designers (Second Edition), de Dan Cederholm](https://abookapart.com/products/css3-for-web-designers)
* _Libro_: [The Book of CSS3 (2nd Edition), de Peter Gasston](http://www.thebookofcss3.com/) - ([PDF](https://drive.google.com/file/d/0B7X9FlOwHFlsZm9IZTd4QWRHNGc/view?usp=sharing))
* _Libro_: [HTML5 & CSS3 for the Real World, de Alexis Goldstein, Louis Lazaris y Estelle Weyl](http://www.sitepoint.com/store/html5-css3-for-the-real-world/) - ([PDF](https://drive.google.com/file/d/0B7X9FlOwHFlsYV84QnFUc0FrVTA/view?usp=sharing))


## 8. Prueba, valida y vuelve a probar

### 8.1 Validación

Al igual que _HTML_, las reglas _CSS_ deben cumplir con los requisitos establecidos en el estándar.

Un **código _CSS_ válido** nos asegura un comportamiento más eficiente y previsible en los navegadores que lo interpretan.

Para poder depurar errores en la sintaxis _CSS_, el _W3C_ nos proporciona su servicio de validación:

* [**CSS Validation Service**](http://jigsaw.w3.org/css-validator/) 

### 8.2 Compatibilidad (_cross-browser testing_)

Para comprobar el soporte/compatibilidad de alguna característica de _CSS_, y _HTML, en los principales navegadores, existen unas herramientas maravillosas como:

* [Can I use](http://caniuse.com/)
* [HTML5 Please](http://html5please.com/)

También existen otros servicios que pueden ser de utilidad cuando no se cuenta con la posibilidad de probar en nuestros equipos los documentos web:

* [13 Essential Tools to Check Cross-Browser Compatibility](http://mashable.com/2014/02/26/browser-testing-tools/#5MZ42Eo4dGqw)

# 9. Si quieres seguir aprendiendo…

* _Screencast_: [Aprende HTML y CSS esencial, por Juan Andrés Núñez](https://www.youtube.com/playlist?list=PLM-Y_YQmMEqCae2LNXpk7S6zCjiZQ3252)
* [Intro to HTML and CSS, en Udacity](https://www.udacity.com/courses/ud304)
* _Vídeo-tutorial_: [30 Days to Learn HTML & CSS](https://www.youtube.com/playlist?list=PLgGbWId6zgaWZkPFI4Sc9QXDmmOWa1v5F)
* [Code School](https://www.codeschool.com/) 
* [Web Design Tutorials by Envato Tuts+](http://webdesign.tutsplus.com/)
* [Learn to Code Advanced HTML & CSS](http://learn.shayhowe.com/advanced-html-css/)
* [Codecademy: HTML & CSS](https://www.codecademy.com/learn/web)
* [SitePoint Premium: HTML & CSS Library](https://www.sitepoint.com/premium/topics/all?q=&limit=12&offset=0&page=1&slugs[]=htmlcss&states[]=available)
* [Teamtreehouse](https://teamtreehouse.com/) 
* [Lynda.com](http://www.lynda.com/)  
* [TheCodePlayer](http://thecodeplayer.com/)
* [Udemy](https://www.udemy.com/)

***
© MMXVI José R. Quevedo y Carlos Hernández

![Licencia Creative Commons](https://i.creativecommons.org/l/by-nc-nd/3.0/88x31.png)

Esta obra está bajo una [licencia Creative Commons](http://creativecommons.org/licenses/by-nc-nd/3.0/) (Reconocimiento-NoComercial-SinObraDerivada 3.0 Unported). No está permitido publicar total o parcialmente este documento sin el consentimiento previo y por escrito de los autores, excepto en citas de pequeños fragmentos entrecomillados indicando la fuente y autoría.

***

![Sellos de calidad del curso](http://qweos.net/docs/cursos/frontend_2016/calidad.png)
