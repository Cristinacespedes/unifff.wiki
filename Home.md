#**Estándar de Codificación**

Este estándar sera utilizado para los códigos que sean generados durante la realización de este proyecto .

Tabla de contenidos
-----------------
1. [Installation](#installation)
1. [Configuration](#configuration)
1. [Nombres de Variables](#nombres de variables)

Installation
------------

Just clone the repo and install the necessary node modules:

```shell
$ git clone https://github.com/quentinneyraud/mailing-starter-kit.git
$ cd mailing-starter-kit
$ npm install                   # Install Node modules
```

Configuration
-------------

All configuration files are in config folder

##### email

- Subjects and lists of emails indexed by languages

##### emailService

- Configuration used by Email API
- `debugEmail` to test email sending

*Nombres de Variables*
----------------------

Clases: PalabrasCapitalizadas, la primera letra debe ir en mayúscula.
```sh
MiClase 
```

Variables y funciones: deben ir en minúscula, pero si esta  conformada por dos palabras la primera letra de la segunda palabra ira en mayúscula.
```sh
var miVariable =;
miPrimeraFuncion(){}
```

Constantes: MAYUSCULAS_CON_GUIONES_BAJOS.
```sh
const MI_CONSTANTE =
```

## *Asignación De Variables*
No asignar múltiples variables en la misma linea.
Para nuestro proyecto, siempre debes asignar variables en una nueva línea, no separado por comas:

```sh
// Mal
var a = 1, b = 'fallo', c = 'fun';

var a = 1,
    b = 2,
    c = 3;
    
// Bien
var a = 1;
var b = 2;
var c = 3;
```

##*Condicionales y bucles*

```sh
// Mal
if (something) doStuff()

// Bueno
if (something) {
    doStuff();
}
```

## *Identación*

Se debe identar con 4 espacios.

##*Alineación*

No alinear los nombres de las variables.

Ejemplo:

```sh
//Mal
var aux     = true;
var inicial = false;

//Bien
var aux = true;
var inicial = false;
```



##*Espaciado*

Espacios después de una palabra clave y antes del corchete.
```sh
if (something) {

}
```

##*Comillas*

Siempre se usara comillas simples: ```'no dobles'```.

##*Comentarios* 

Se proveera de comentarios claros con el siguiente formato:

```sh
/* 
Explicación breve de lo que hace el codigo.
 */
```

```
// Comentarios cortos y terminaran con punto.
``` 


> 
> ###**Notas**

> - Los documentos y carpetas creadas en el repositorio serán nombrados de forma clara y con la siguiente estructura:

> <i class="icon-file"></i> Bandeja_Entrada
> <i class="icon-folder-open"></i> Codigos_Realizados

>-  Los mensajes entre los miembros del grupo iniciarán con una etiqueta que permitirá diferenciar mejor los intereses que se expresen en los mensajes, dichas etiquetas serán:
	* [Importante]
    * [Ayuda]
    * [Error]
    * [Pregunta]
    * [Tarea]
    * [Invalido]
    * [Duplicado]    
        


