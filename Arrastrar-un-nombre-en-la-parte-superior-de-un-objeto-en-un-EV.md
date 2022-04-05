# **Descripción** 

La acción “Arrastrar un nombre en la parte superior de un objeto en un EV” permite crear un objeto etiqueta y un objeto a etiquetar en la escena que se pueden configurar. Esta acción instancia un objeto “Objeto Etiqueta” y un “Objeto a Etiquetar” posee un comportamiento programado necesario para que cuando el usuario etiquete el “Objeto a Etiquetar” correctamente se ejecuten unos eventos. 

# **Ejemplo** 

Esta acción se puede usar en el caso en que una actividad requiera que el estudiante nombre al quijote de la mancha, arrastra el objeto etiqueta a la parte superior del Don Quijote. 

# **Atributos** 

1. Nombre Acción: Es el nombre que tendrá el GameObject de la acción y el nombre que se mostrará al validar la acción 

1. Porcentaje de aprobación: Es el porcentaje con el cual se asume que se aprueba la acción, por defecto se establece en 80% lo cual indica que si el aprendiz identifica el 80% de los objetos aprobará la acción 

1. Objetos ‘Etiquetar Objeto’ 

* Nombre del objeto Etiqueta: Es el nombre que se le asignará al GameObject(Etiqueta) que se creará 

* Modelo del objeto Etiqueta: Es el objeto etiqueta que se va a instanciar como objeto arrastable, este puede ser un Prefab o un GameObject de la escena (se creará un duplicado), al coger la etiqueta con la mano virtual el objeto se marcará como recogido 

* Texto del objeto etiqueta: Es el texto que se le asigna a la etiqueta para ser mostrado en la escena 

* Nombre del objeto a Etiquetar: Es el nombre que se le asignará al objeto a etiquetar 

* Modelo del objeto a Etiquetar: Es el objeto 3D a etiquetar que se va a instanciar como objeto a etiquetar, este puede ser un Prefab o un GameObject de la escena (se creará un duplicado), cuando la etiqueta colisiona con el objeto a etiquetar se asume fue asignada. Tiene un valor booleano para saber si la etiqueta fue asignada o no 

* Mensaje de éxito al etiquetar:  Mensaje de éxito que se muestra a la hora de etiquetar el objeto 

# **Evaluación** 

Cuando el estudiante considere necesario podrá interactuar con el objeto “ValidarAcción” para verificar si aprobó o no la acción. Esta validación verifica que haya etiquetado con la mano virtual el porcentaje configurado en la acción de objetos correctos (0% representa que no recogió el objeto mientras que el 100% indica que lo recogió). Si aprueba la acción entonces se mostrará el mensaje de éxito. Hay que tener en cuenta que esta misma validación se hace cuando termine la actividad de aprendizaje e interactúe con el objeto “Terminar”