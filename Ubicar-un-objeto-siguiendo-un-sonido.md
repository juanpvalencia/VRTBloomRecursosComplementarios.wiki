# **Descripción** 

La acción “Ubicar un Objeto siguiendo un sonido” permite crear un objeto en la escena que se puede configurar. Esta acción instancia un objeto “Objeto con Sonido” y posee un comportamiento programado necesario para que cuando el usuario lo recoge se ejecuten unos eventos. 

# **Ejemplo** 

Esta acción se puede usar en el caso en que una actividad requiera que el estudiante encuentre el piano escuchando una melodía, de tal manera que si el estudiante se encuentra mas cerca del objeto más alto se escuchará la melodía. 

  
# **Atributos** 

1. Nombre Acción: Es el nombre que tendrá el GameObject de la acción y el nombre que se mostrará al validar la acción y al final en el panel de resultados junto al porcentaje de aciertos y desaciertos 

1. Porcentaje de Aprobado: Es el porcentaje con el cual se asume que se aprueba la acción, por defecto se establece en 80% lo cual indica que si selecciona (con el puntero virtual) el 80% de los objetos marcados como correctos se aprobará la acción 

1. Mensaje éxito: Este mensaje se muestra al momento de validar la acción, en caso que la acción sea aprobada en el mismo panel se mostrará el mensaje ingresado 

1. Sonido Acción Aprobada: Este sonido se reproduce al momento de validar la acción, en caso de que la acción sea aprobada se reproduce el sonido mientras se ve el panel de validación 

1. Objeto Virtual con Sonido: 

* Nombre del objeto virtual con sonido: Es el nombre que se le asignará al GameObject que se creará 

* ¿Describir?: En caso de que desee agregar una descripción y una imagen deberá habilitar esta opción 

* Imagen Objeto: Es un campo opcional donde podrá agregar una imagen relacionada al objeto que se está creando 

* Descripción Objeto: Es una descripción opcional del objeto que se está creando 

* Sonido Objeto: Este sonido siempre lo produce el objeto hasta que se encuentre, en el momento en que el estudiante encuentre el objeto (cuando esté cerca de él) dejará de reproducir el sonido 

* ¿Objeto Correcto?: Marca el objeto virtual con sonido como correcto o no, para que el estudiante pueda encontrar (estar muy cerca de él) el correcto entre varios objetos incorrectos 

* Objeto 3D: Es el objeto que se va a instanciar como objeto virtual con sonido, este puede ser un Prefab o un GameObject de la escena (se creará un duplicado), al momento de encontrarlo (estar cerca de él) el objeto se marcará como encontrado para luego validar si encontró los correctos. 

* Sprite Objeto: Es un campo opcional donde podrá agregar una imagen (Sprite) del objeto que se está creando 
* Nombre del objeto virtual con sonido: Es el nombre que se le asignará al GameObject que se creará

# **Evaluación** 

Cuando el estudiante considere necesario podrá interactuar con el objeto “ValidarAcción” para verificar si aprobó o no la acción. Esta validación verifica que haya ubicado con la mano virtual el objeto correcto (0% representa que no recogió el objeto mientras que el 100% indica que lo recogió). Si aprueba la acción entonces se mostrará el mensaje de éxito. Hay que tener en cuenta que esta misma validación se hace cuando termine la actividad de aprendizaje e interactúe con el objeto “Terminar”