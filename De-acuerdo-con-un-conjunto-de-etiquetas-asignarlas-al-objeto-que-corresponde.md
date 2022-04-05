# **Descripción** 

La acción “De acuerdo con un conjunto de etiquetas, asignarlas al objeto que corresponde” permite crear una lista de etiquetas y un objeto en la escena que se pueden configurar. Esta acción instancia una lista de “Objetos Etiquetas” y un “Objeto a Etiquetar”, posee un comportamiento programado necesario para que cuando el usuario asigne el listado de “Objetos Etiquetas” al “Objeto a Etiquetar” correctamente se ejecuten unos eventos. 

# **Ejemplo** 

Esta acción se puede usar en el caso en que una actividad requiera que el estudiante realice la descripción de un reloj y la hora que esté marcando en el momento. 

# **Atributos** 

1. Nombre Acción: Es el nombre que tendrá el GameObject de la acción y el nombre que se mostrará al validar la acción y al final en el panel de resultados junto al porcentaje de aciertos y desaciertos 

1. Porcentaje de aprobación: Es el porcentaje con el cual se asume que se aprueba la acción, por defecto se establece en 80% lo cual indica que si el aprendiz identifica el 80% de los objetos aprobará la acción 

1. Mensaje éxito: Este mensaje se muestra al momento de validar la acción, en caso de que la acción sea aprobada en el mismo panel se mostrará el mensaje ingresado 

1. Sonido Acción Aprobada: Este sonido se reproduce al momento de validar la acción, en caso de que la acción sea aprobada (se reproduce el sonido mientras se ve el panel de validación) 

1. Objetos ‘Objeto a etiquetar” 

* Nombre del objeto a Etiquetar: Es el nombre que se le asignará al objeto a etiquetar 

* Modelo del objeto a Etiquetar: Es el objeto 3D a etiquetar que se va a instanciar como objeto a etiquetar, este puede ser un Prefab o un GameObject de la escena (se creará un duplicado), cuando la etiqueta colisiona con el objeto a etiquetar se asume fue asignada. Tiene un valor booleano para saber si la etiqueta fue asignada o no 

* Mensaje de éxito al etiquetar:  Mensaje de éxito que se muestra a la hora de etiquetar el objeto 

* Al momento de crear el objeto a etiquetar se podrán agregar las etiquetas 

* Objeto ‘Etiquetas’ 

* Nombre del objeto Etiqueta: Es el nombre que se le asignará al GameObject(Etiqueta) que se creará 

* Modelo del objeto Etiqueta: Es el objeto etiqueta que se va a instanciar como objeto arrastable, este puede ser un Prefab o un GameObject de la escena (se creará un duplicado), al coger la etiqueta con la mano virtual el objeto se marcará como recogido 

* Texto del objeto etiqueta: Es el texto que se le asigna a la etiqueta para ser mostrado en la escena 

* ¿Etiqueta Correcta?: Marca el objeto virtual etiqueta como correcto o no. Si el objeto es correcto será marcado como acierto, de lo contrario el objeto será marcado como desacierto. 

# **Evaluación** 

Cuando el estudiante considere necesario podrá interactuar con el objeto “ValidarAcción” para verificar si aprobó o no la acción. Esta validación verifica que haya etiquetado con la mano virtual el porcentaje configurado en la acción de objetos correctos. Si aprueba la acción entonces se mostrará el mensaje de éxito y se reproducirá el sonido de acción aprobada. Hay que tener en cuenta que esta misma validación se hace cuando termine la actividad de aprendizaje e interactúe con el objeto “Terminar”