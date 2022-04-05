# **Descripción** 

La acción llevará el nombre acción que se ingrese en el inspector. Esta acción instancia varios objetos de acuerdo con la necesidad del desarrollador, primero se instancia el objeto destino que llevará el nombre del objeto que toca a otro y será una copia del modelo del objeto que toca a otro. Luego se podrán crear los objetos tocables, los cuales tendrán el nombre del objeto tocable y cada objeto será una instancia del modelo objeto tocable que será marcado como correcto o no según corresponda. Cuando la persona que interactúa coge (con la mano) el objeto tocable y lo lleva hasta el objeto que toca a otro, si el objeto tocable es correcto, entonces se ejecutarán los eventos caso correcto configurados en el momento de crear objeto que toca a otro, si el objeto tocable no es correcto, entonces se ejecutarán los eventos caso incorrecto. Al finalizar la actividad el sistema validará el porcentaje de objetos correctos que fueron arrastrados, si el porcentaje es mayor o igual al porcentaje de aprobado de la acción entonces se tomará la acción como aprobada. 

# **Atributos** 

1. Nombre Acción: Es el nombre que tendrá el GameObject de la acción y el nombre que se mostrará al final en el panel de resultados junto al porcentaje de aciertos y desaciertos 

1. Porcentaje de Aprobado: Es el porcentaje con el cual se asume que se aprueba la acción, por defecto se establece en 80% lo cual indica que si colisionan el 80% de los objetos marcados como correctos se aprobará la acción 

1. Objeto Destino 

* Nombre del objeto que toca a otro: Es el nombre que se le asignará al GameObject destino 

* Modelo del objeto que toca a otro: Puede ser un Prefab o un objeto de la escena, se instanciará un nuevo objeto, por defecto no se puede coger con las manos virtuales, no obstante, es posible agregar el componente “OVRGrabbable” desde el inspector para que pueda ser cogido por las manos virtuales 

* Eventos Caso Correcto: Estos eventos se ejecutan cada vez que un objeto arrastrable marcado como correcto colisione con el objeto destino 

* Eventos Caso Incorrecto: Estos eventos se ejecutan cada vez que un objeto arrastrable no correcto colisiona con el objeto destino 

4. Objeto Tocable 

* Nombre del objeto tocable: Es el nombre que se le asignará al GameObject  

* Modelo del objeto tocable: Puede ser un Prefab o un objeto de la escena, se instanciará un nuevo objeto que podrá ser cogido con las manos virtuales 

* ¿Arrastrable Correcto?: Indica si el objeto es correcto o no 

# **Evaluación** 

Se evalúa al finalizar la actividad. El sistema calcula el porcentaje de aciertos teniendo en cuenta la cantidad de objetos correctos que fueron arrastrados hasta el objeto destino, si el porcentaje es mayor al porcentaje de aprobación entonces la acción será aprobada.