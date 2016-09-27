## Bienvenidos a la wiki del proyecto IWVG.SwC.EmilioCastellano
Arquitecto - Emilio Castellano <ecastel6@gmail.com>

En la actualidad, el proyecto consta de cuatro clases:

* **Point**, maneja coordenadas de dos dimensiones, ofreciendo diversas funcionalidades

* **User**, almacena un identificador, el nombre y apellido, controlando el formato del mismo y mostrando diferentes representaciones

* **DecimalCollection**, maneja una colección de valores decimales de tipo double

* **Fraction**, maneja fracciones matemáticas

### Importante
***
#### Modificar los  métodos existentes, constructor, getters y setters según proceda. Recordar borrar los métodos main que hayáis creado antes de subir la clase con las mejoras.

#### Para la creación de las "Features" debéis crearos una rama denominada FeatureX donde X será el número asignado a la misma desde la rama _develop_. Una vez subida la Feature yo me encargo de fusionar con _develop_ y con _main_ conforme estén terminadas las mejoras.

#### Están creados los stub de los métodos en cada una de las clases, modificar los tipos según proceda. A excepción de los test para la clase Point, están creados los test para los nuevos métodos de forma que los probéis una vez implementados antes de cerrar el ticket.

## Mejoras (Features)
* **Point** (Feature#04)
Modificar la clase de forma que limite los valores posibles de las coordenadas, para que sólo admita de 0  a 100. Dado que hay varias posibles soluciones el test se desarrollará en base a la ampliación.

* **User** (Feature#01)
Crear la función _getNametoUpper_ que devuelve un String con el usuario en mayúsculas

* **DecimalCollection** (Feature#02)
Incluir un método _average_ que calcule la media de los valores de la colección.

* **Fraction**
Incluir métodos

> > _isProper_ (Feature#03)
> > Devuelve true si el numerador es menor que el denominador.

> > _isImproper_(Feature#05)
> > Devuelve true si el  denominador es menor que el numerador.

> > _multiplyFractions_ (Feature#06)
> > método para multiplicar fracciones. La multiplicación de dos fracciones es otra fracción que tiene: Por numerador el producto de los numeradores. Por denominador el producto de los denominadores.
 
**Cualquier duda decirme y la resolvemos.**