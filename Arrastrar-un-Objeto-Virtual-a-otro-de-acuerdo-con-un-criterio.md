# **Descripción**

La acción llevará el nombre de acción que ingrese el desarrollador en el inspector. Esta acción instanciará dos objetos en la escena, un objeto arrastrable de acuerdo con el modelo del objeto arrastrable dado en el inspector, el cual podrá ser arrastrado con las manos virtuales, y un objeto destino, el cual tendrá el nombre del objeto destino y se crea el objeto de acuerdo con el modelo del objeto. Cuando la persona que interactúa atrapa con su mano el objeto arrastrable y lo lleva (hasta juntarlo, tocarlo) hacia el objeto destino, se ejecutarán los eventos configurados por el desarrollador. 

 

# **Atributos** 

1. **Nombre Acción:** Es el nombre que tendrá el GameObject de la acción y el nombre que se mostrará al final en el panel de resultados junto al porcentaje de aciertos y desaciertos 

1. **Porcentaje de Aprobado:** Es el porcentaje con el cual se asume que se aprueba la acción, para este caso se considera 100% si los objetos colisionan o 0% si no lo hacen 

1. **Objeto Arrastrable** 

1. * **Nombre del objeto arrastrable:** Es el nombre que se le asignará al GameObject  

1. * **Modelo del objeto arrastrable:** Puede ser un Prefab o un objeto de la escena, se instanciará un nuevo objeto que podrá ser cogido con las manos virtuales 

1. **Objeto Destino**

 * **Nombre del objeto destino:** Es el nombre que se le asignará al GameObject destino 

 * **Modelo del objeto destino:** Puede ser un Prefab o un objeto de la escena, se instanciará un nuevo objeto, por defecto no se puede coger con las manos virtuales, no obstante, es posible agregar el componente “OVRGrabbable” desde el inspector para que pueda ser cogido por las manos virtuales 

1. **Eventos** 

* Los eventos se ejecutan cuando el objeto arrastrable toca (colisiona) contra el objeto destino, no influye la forma en que choquen, se detecta que ambos objetos han colisionado entre si para ejecutar los eventos agregados en el inspector 

 
# **Evaluación** 

La acción internamente detecta el momento en que ambos objetos colisionan (se juntan), y se ejecutan los eventos agregados en el inspector, de tal forma se toma la acción como aprobada, de lo contrario la acción no será aprobada. 

 

 