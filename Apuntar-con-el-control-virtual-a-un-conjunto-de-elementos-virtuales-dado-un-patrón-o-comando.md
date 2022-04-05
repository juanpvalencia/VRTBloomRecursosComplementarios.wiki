# **Descripción** 

Esta acción tendrá el nombre acción establecido por el desarrollador. En esta acción podrá instanciar varios objetos seleccionables con puntero, los cuales tendrán el nombre del objeto seleccionable con puntero, su descripción, su asignación en caso que el objeto sea correcto o no y será una instancia del objeto 3D ingresado por el desarrollador. Los objetos instanciados podrán ser seleccionados haciendo uso del puntero virtual que se mostrará al cerrar la mano virtual, una vez apuntado el objeto para seleccionarlo deberá presionar el dedo índice. Cuando el estudiante considere necesario podrá interactuar con el objeto “Validar Acción” para hacer la evaluación. El sistema calcula el porcentaje de objetos correctos que fueron seleccionados con el puntero, si este porcentaje es mayor al porcentaje de aprobado, entonces se mostrará el mensaje de éxito y se reproducirá el sonido de acción aprobada, en caso que no sea aprobada se mostrara el porcentaje de aciertos y desaciertos. 

 
# **Atributos** 

1. Nombre Acción: Es el nombre que tendrá el GameObject de la acción y el nombre que se mostrará al validar la acción y al final en el panel de resultados junto al porcentaje de aciertos y desaciertos 

1. Porcentaje de Aprobado: Es el porcentaje con el cual se asume que se aprueba la acción, por defecto se establece en 80% lo cual indica que si selecciona (con el puntero virtual) el 80% de los objetos marcados como correctos se aprobará la acción 

1. Mensaje éxito: Este mensaje se muestra al momento de validar la acción, en caso que la acción sea aprobada en el mismo panel se mostrará el mensaje ingresado 

1. Sonido Acción Aprobada: Este sonido se reproduce al momento de validar la acción, en caso de que la acción sea aprobada se reproduce el sonido mientras se ve el panel de validación 

1. Objeto Seleccionable con Puntero: 

* Nombre del objeto seleccionable con Puntero: Es el nombre que se le asignará al GameObject que se podrá seleccionar con el puntero virtual 

* Descripción del objeto: Es la descripción del objeto que se está creando 

* ¿Objeto Correcto?: Marca el objeto seleccionable con puntero como correcto o no, para que el estudiante pueda seleccionar el correcto entre varios objetos incorrectos 

* Objeto 3D: Es el objeto que se va a instanciar como objeto seleccionable con puntero, este puede ser un Prefab o un GameObject de la escena (se creará un duplicado), al momento de seleccionarlo con el puntero virtual el objeto se marcará como seleccionado para luego validar si seleccionó los correctos. 

 

# **Evaluación** 

Cuando el estudiante considere necesario podrá interactuar con el objeto “ValidarAcción” para verificar si aprobó o no la acción. Esta validación verifica que haya seleccionado con el puntero virtual el porcentaje configurado en la acción de objetos correctos. Si el porcentaje es mayor al porcentaje de aprobado entonces se aprueba la acción, se mostrará el mensaje de éxito y se reproducirá el sonido de acción aprobada. Hay que tener en cuenta que esta misma validación se hace cuando termine la actividad de aprendizaje e interactúe con el objeto “Terminar”. 