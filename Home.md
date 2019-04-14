# En este lugar se explica el como funciona el sistema de filas y columnas css

# Explicacion del sistema
Este sistema se basa en filas y columnas que estan dentro de un contenedor, por lo tanto son 3 capas importantes
con las cuales se trabaja.
Primero que todo en el archivo html se debe agregar la etiqueta meta con estos atributos:
``
## Modificaciones globales "*"
En esta seccion del archivo css solamente se pusieron ciertas propiedades para que los valores predeterminados no nos estorbaran cuando trabajemos por ejemplo, se aplico un **margin 0px**, **padding 0px**, **list-style none**, **text-decoration none**, **font family "Roboto, Arial, Helvetica, sans-serif"** para tener una tipografia por defecto diferente o que sea mas o menos la misma en todos los dispositivos, y se aplico un **boz-sizing border-box**, esta ultima propiedad es muy imortante y la razon por la cual se utiliza es que gracias a ella se asegura que el borde y el relleno estan incluidos en el ancho y alto total del container, de esa manera los bordes que se agregan para delimitar las columnas no agregan espacio a las mismas permitiendo manipularlas sin ningun tipo de problema. De otra manera aunque los porcentajes sumados de las columnas dieran 100% habria en realidad un 101-105% porque se agregaria espacio por los pixeles del borde.
## Container
Esta capa se encarga de encapsular un conjunto de filas y columnas y es la primera capa del sistema, con ella se puede moficicar todo un conjunto de filas y columnas al mismo tiempo como su de una tabla se tratase.
### Propiedades
Esta clase consta de un **position relative**, **margin auto**, **width 100%**, **height auto**. Lo cual solo son configuraciones para
tratar de no "estorbar" cuando se trabaje con las filas y columnas.
## Row
Esta capa es la que maneja las filas, la cual a su vez encapsula dentro de si las columnas, de esta menera si se aplican por ejemplo un background red, pintaria toda la fila de rojo si importar el numero de columnas.
### Propiedades
Esta clase consta de **position relative**, **margin auto**, **width 100%**, **height auto**, y en las ultimas dos propiedades importantes estan **clear booth**, con la cual se respeta solo las cajas flotantes que esten dentro de la fila, asi no se enciman las filas con otras para marcar realmente una diferencia entre filas. Y la ultima propiedad es **display table**, gracias a esta propiedad se respeta el area de las filas cuando se utiliza otro tipo de etiquetas como por ejemplo h1, por fuera de la fila.
## col-*
Esta capa es la ultima y se encarga de las columnas solamente encapsulando dentro de si directamente imagenes, texto, etc.
### Propiedades
Toas las columnas tienen la propiedad de**float left**, **border 1px solid black** para delimitar las columnas mientras se asimila la idea de como funciona y **padding 20px** igualmente para imagen mientras se aprende a ultilizarlo. De ahi dependiento de la pantalla se puede ajustar las cajas.
El sistema se basa en 12 columnas por fila, lo cual significa que puedes crear una caja que mida desde 1 columna hasta 12 columnas lo cual este ultimo significa que cubre toda la fila, o hacer combinaciones como por ejemplo una caja que mide 6 columnas y otra que igualmente mide 6 columnas, lo cual haria que ambas compartieran el 50% de la fila, o incluso una de 3 columnas y otra de 9 columnas, de igual forma serian dos cajas en esa fila pero una cubre el 25% y la otra el 75%.
Puedes hacer tantas combinaciones como quieras simpre y cuando la suma total de la fila de 12, si se excede se salta a la siguiente fila, y si le falta solamente hay un espacio en blanco al final de la fila.

## Crear tu primer caja
Estos son algunos ejemplos para ver mejor esto.

    <div class="container">
        <div class="row">
            <div class="col-lg-2 col-md-4 col-sm-6 col-xs-12">Logo</div>
            <div class="col-lg-5 col-md-4 col-sm-3 col-xs-12">btn1</div>
            <div class="col-lg-5 col-md-4 col-sm-3 col-xs-12">btn2</div>
        </div>   
    </div>

Esto quiere decir que **container** tiene dentro de si 1 columna, y esta a su vez tiene 3 cajas, las cuales dependiendo la medida de la pantalla son de un numero de columnas u otro, para pantallas grandes de utiliza la clase **col-lg-*** donde en lugar del asterisco se ingresa el numero de entre las 12 columnas va a ocupar la caja en cuestion.

Para pantallas grandes se utiliza **col-lg-***

Para pantallas medianas se utiliza **col-md-***

Para pantallas chicas se utiliza **col-sm-***

Para pantallas extra chicas se utiliza **col-xs-***


