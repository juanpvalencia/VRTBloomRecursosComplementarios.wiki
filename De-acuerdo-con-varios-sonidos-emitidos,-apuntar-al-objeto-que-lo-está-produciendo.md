# **Descripción**

La acción “De acuerdo con varios sonidos emitidos, apuntar al objeto (conocido) que lo está produciendo” permite crear un conjunto de objetos en la escena que se pueden configurar. Esta acción instancia una “Lista de Objetos con sonido” que poseen comportamiento programado necesario para que cuando el usuario escoge un objeto correcto se ejecuten ciertos eventos. 

Ejemplo: 

Esta acción se puede usar en el caso en que una actividad requiera que el estudiante deba apuntar con el control que animal emite el sonido correcto dentro de un conjunto de animales. 

# **Atributos** 

1. Nombre Acción: Es el nombre que tendrá el GameObject de la acción y el nombre que se mostrará al validar la acción y al final en el panel de resultados junto al porcentaje de aciertos y desaciertos 

1. Porcentaje de Aprobado: Es el porcentaje con el cual se asume que se aprueba la acción, por defecto se establece en 80% lo cual indica que si selecciona el 80% de los objetos marcados como correctos se aprobará la acción 

1. Mensaje éxito: Este mensaje se muestra al momento de validar la acción, en caso que la acción sea aprobada en el mismo panel se mostrará el mensaje ingresado 

1. Sonido Acción Aprobada: Este sonido se reproduce al momento de validar la acción, en caso de que la acción sea aprobada se reproduce el sonido mientras se ve el panel de validación 

1. Sonidos del objeto que debe seleccionar: Debe agregar uno o varios sonidos para que el estudiante apunte al objeto que hace esos sonidos 


1. Objeto Seleccionable: 

 
* Nombre del objeto seleccionable: Es el nombre que se le asignará al GameObject  

* Descripción del objeto seleccionable: Es la descripción del objeto que se está creando 

* ¿Objeto Correcto?: Marca el objeto seleccionable como correcto o no, para que el estudiante pueda seleccionar el correcto deberá identificarlo entre varios objetos incorrectos 

* Sonido al seleccionar: Este sonido se reproduce cuando el estudiante selecciona un objeto (correcto o incorrecto) 

* Objeto 3D: Es el objeto que se va a instanciar como objeto seleccionable, este puede ser un Prefab o un GameObject de la escena (se creará un duplicado) 


# **Evaluación** 

Cuando el estudiante considere necesario podrá interactuar con el objeto “ValidarAcción” para verificar si aprobó o no la acción. Si aprueba la acción entonces se mostrará el mensaje de éxito y se reproducirá el sonido de acción aprobada. Hay que tener en cuenta que esta misma validación se hace cuando termine la actividad de aprendizaje e interactúe con el objeto “Terminar”