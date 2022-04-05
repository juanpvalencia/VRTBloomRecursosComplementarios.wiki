# **Descripción **

Esta acción tendrá el nombre acción y podrá instanciar la cantidad de objetos recogibles que el desarrollador requiera. Cada objeto recogible tendrá el nombre del objeto recogible con su respectiva descripción y será una instancia del objeto 3D que se haya ingresado en el inspector, además cada objeto debe ser configurado como correcto o no de acuerdo con el criterio del desarrollador. Cuando el estudiante lo crea necesario podrá acercarse al objeto “Validar Acción” para verificar si aprobó la acción o no, para ello el sistema identifica si el estudiante cogió (con la mano virtual) los objetos recogibles, de acuerdo a la cantidad de objetos correctos se sacará un porcentaje, el cual si es mayor que el porcentaje de aprobado entonces se dará por aprobada la acción, se mostrará el mensaje de éxito y se reproducirá el sonido acción aprobada, en caso de no ser aprobada se mostrará el porcentaje de aciertos y desaciertos. 

 
# **Atributos **

1. Nombre Acción: Es el nombre que tendrá el GameObject de la acción y el nombre que se mostrará al validar la acción y al final en el panel de resultados junto al porcentaje de aciertos y desaciertos 

1. Porcentaje de Aprobado: Es el porcentaje con el cual se asume que se aprueba la acción, por defecto se establece en 80% lo cual indica que si recoge (coge con la mano virtual) el 80% de los objetos marcados como correctos se aprobará la acción 

1. Mensaje éxito: Este mensaje se muestra al momento de validar la acción, en caso que la acción sea aprobada en el mismo panel se mostrará el mensaje ingresado 

1. Sonido Acción Aprobada: Este sonido se reproduce al momento de validar la acción, en caso de que la acción sea aprobada se reproduce el sonido mientras se ve el panel de validación 

1. Objeto Recogible: 

* Nombre del objeto recogible: Es el nombre que se le asignará al GameObject. 

* Descripción: Es la descripción del objeto que se está creando 

* ¿Objeto Correcto?: Marca el objeto recogible como correcto o no, para que el estudiante pueda recoger el correcto entre varios objetos incorrectos. 

* Objeto 3D: Es el objeto que se va a instanciar como objeto recogible, este puede ser un Prefab o un GameObject de la escena (se creará un duplicado), al momento de cogerlo con la mano virtual el objeto se marcará como recogido. 

# **Evaluación** 

Cuando el estudiante considere necesario podrá interactuar con el objeto “ValidarAcción” para verificar si aprobó o no la acción. Esta validación verifica que haya cogido con la mano virtual un porcentaje mayor de objetos correctos que el porcentaje configurado en la acción. Si aprueba la acción entonces se mostrará el mensaje de éxito y se reproducirá el sonido de acción aprobada. Hay que tener en cuenta que esta misma validación se hace cuando termine la actividad de aprendizaje al interactuar con el objeto “Terminar”. 

 