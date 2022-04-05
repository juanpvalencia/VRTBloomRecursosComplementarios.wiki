# **Descripción** 

La acción “Distinguir (escoger) un objeto entre varios mostrados de acuerdo con el criterio” permite crear un conjunto de objetos en la escena que se pueden configurar. Esta acción instancia una “Lista de Objetos” que poseen comportamiento programado necesario para que cuando el usuario escoge un objeto correcto se ejecuten ciertos eventos. 

# **Ejemplo**

Esta acción se puede usar en el caso en que una actividad requiera que el estudiante deba distinguir cual es la llave indicada entre un conjunto de llaves para poder abrir una puerta. 

# **Atributos**
 

1. * Nombre Acción: Es el nombre que tendrá el GameObject de la acción y el nombre que se mostrará al validar la acción y al final en el panel de resultados junto al porcentaje de aciertos y desaciertos 

1. * Porcentaje de aprobación: Es el porcentaje con el cual se asume que se aprueba la acción, por defecto se establece en 100% lo cual indica que lo cual indica que al etiquetar el objeto se aprobará la acción 

1. * Mensaje éxito: Este mensaje se muestra al momento de validar la acción, en caso de que la acción sea aprobada en el mismo panel se mostrará el mensaje ingresado 

1. * Sonido Acción aprobada: Es el sonido que se reproduce en el momento que el aprendiz apruebe la acción 


1. Objetos ‘Recoger un objeto’ 


* Nombre del Obj Seleccionable: Es el nombre que se le asignará al GameObject que se creará 

* Descripción del objeto:  Es la descripción del objeto que se está creando 

* Modelo 3D: Es el objeto que se va a instanciar como objeto seleccionable, este puede ser un Prefab o un GameObject de la escena (se creará un duplicado), al momento de apuntar con el control al objeto correcto se marcará como seleccionado. 

* ¿Objeto Correcto?: Marca el objeto virtual seleccionable como correcto o no. Si el objeto es correcto será marcado como acierto, de lo contrario  el objeto será marcado como desacierto. 

 
# **Evaluación** 

Cuando el estudiante considere necesario podrá interactuar con el objeto “ValidarAcción” para verificar si aprobó o no la acción. Esta validación verifica que haya seleccionado con el control el porcentaje configurado en la acción de objetos correctos. Si aprueba la acción entonces se mostrará el mensaje de éxito y se reproducirá el sonido de acción aprobada. Hay que tener en cuenta que esta misma validación se hace cuando termine la actividad de aprendizaje e interactúe con el objeto “Terminar”  