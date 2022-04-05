# **Descripción** 

La acción “Recoger un objeto de una posición determinada en un EV” permite crear un objeto en la escena que se puede configurar. Esta acción instancia un objeto “Objeto Recogible” y posee un comportamiento programado necesario para que cuando el usuario lo recoge se ejecuten unos eventos. 
 

# **Ejemplo:** 

Esta acción se puede usar en el caso en que una actividad requiera que el estudiante recoja una fruta para ejecutar un determinado evento. 

# **Atributos** 

  
1. Nombre Acción: Es el nombre que tendrá el GameObject de la acción y el nombre que se mostrará al validar la acción y al final en el panel de resultados junto al porcentaje de aciertos y desaciertos 

1. Porcentaje de aprobación: Es el porcentaje con el cual se asume que se aprueba la acción, por defecto se establece en 100% lo cual indica que al recoger el objeto se aprobará la acción 

1. Mensaje éxito: Este mensaje se muestra al momento de validar la acción, en caso de que la acción sea aprobada en el mismo panel se mostrará el mensaje ingresado  

1. Objetos ‘Recoger un objeto’ 

* Nombre del objeto: Es el nombre que se le asignará al GameObject que se creará 

* Descripción: Es la descripción del objeto que se está creando 

* Modelo 3D: Es el objeto que se va a instanciar como objeto recogible, este puede ser un Prefab o un GameObject de la escena (se creará un duplicado), al momento de cogerlo con la mano virtual el objeto se marcará como recogido. 

# **Evaluación** 

Cuando el estudiante considere necesario podrá interactuar con el objeto “ValidarAcción” para verificar si aprobó o no la acción. Esta validación verifica que haya cogido con la mano virtual el porcentaje configurado en la acción de objetos correctos (0% representa que no recogió el objeto mientras que el 100% indica que lo recogió). Si aprueba la acción entonces se mostrará el mensaje de éxito. Hay que tener en cuenta que esta misma validación se hace cuando termine la actividad de aprendizaje e interactúe con el objeto “Terminar”  