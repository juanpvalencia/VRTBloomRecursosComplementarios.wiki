# **Descripción** 

Esta acción tendrá el nombre acción que ingrese el desarrollador en el inspector. En esta acción podrán instanciar varios objetos seleccionables con mano, los cuales tendrán el nombre del objeto seleccionable con mano, su descripción, su asignación en caso que el objeto sea correcto o no y será una instancia del objeto 3D ingresado por el desarrollador. Los objetos instanciados serán seleccionados al tocarlos con las manos virtuales (juntar la mano con el objeto). Cuando el estudiante considere necesario podrá interactuar con el objeto “Validar Acción” para hacer la evaluación. El sistema calcula el porcentaje de objetos correctos que fueron seleccionados con la mano, si este porcentaje es mayor al porcentaje de aprobado, entonces se mostrará el mensaje de éxito y se reproducirá el sonido de acción aprobada, en caso que no sea aprobada se mostrara el porcentaje de aciertos y desaciertos. 

 

**# Atributos** 

1. Nombre Acción: Es el nombre que tendrá el GameObject de la acción y el nombre que se mostrará al validar la acción y al final en el panel de resultados junto al porcentaje de aciertos y desaciertos 

1. Porcentaje de Aprobado: Es el porcentaje con el cual se asume que se aprueba la acción, por defecto se establece en 80% lo cual indica que si toca (con la mano virtual) el 80% de los objetos marcados como correctos se aprobará la acción 

1. Mensaje éxito: Este mensaje se muestra al momento de validar la acción, en caso que la acción sea aprobada en el mismo panel se mostrará el mensaje ingresado 

1. Sonido Acción Aprobada: Este sonido se reproduce al momento de validar la acción, en caso de que la acción sea aprobada se reproduce el sonido mientras se ve el panel de validación 

1. Objeto Seleccionable con Mano: 

* Nombre del objeto seleccionable con Mano: Es el nombre que se le asignará al GameObject que se podrá seleccionar al tocar con la mano virtual. 

* Descripción del objeto: Es la descripción del objeto que se está creando. 

* ¿Objeto Correcto?: Marca el objeto seleccionable con mano como correcto o no, para que el estudiante pueda seleccionar el correcto entre varios objetos incorrectos. 

* Objeto 3D: Es el objeto que se va a instanciar como objeto seleccionable con mano, este puede ser un Prefab o un GameObject de la escena (se creará un duplicado), al momento de seleccionarlo con la mano virtual el objeto se marcará como seleccionado para luego validar si seleccionó los correctos. 

 

# **Evaluación** 

Cuando el estudiante considere necesario podrá interactuar con el objeto “ValidarAcción” para verificar si aprobó o no la acción. Esta validación verifica el porcentaje de objetos correctos seleccionados con la mano virtual, si el porcentaje es mayor al porcentaje de aprobado entonces la acción será aprobada. Un objeto seleccionable con mano se marcará como “seleccionado” si el estudiante toca (con la mano virtual) el objeto virtual. Si aprueba la acción entonces se mostrará el mensaje de éxito y se reproducirá el sonido de acción aprobada. Hay que tener en cuenta que esta misma validación se hace cuando termine la actividad de aprendizaje e interactúe con el objeto “Terminar”  