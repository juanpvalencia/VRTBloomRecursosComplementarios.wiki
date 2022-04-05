# **Descripción** 

La acción “Escribir el nombre de un objeto en un EV” permite crear un objeto a nombrar en la escena que se puede configurar. Esta acción instancia un objeto “Objeto Nombrable” y un “Objeto teclado” que sierve para digitar el nombre. Estos objetos poseen un comportamiento programado necesario para que cuando el usuario digite correctamente el nombre del “Objeto Nombrable” se ejecuten unos eventos. 

# **Ejemplo** 

Esta acción se puede usar en el caso en que una actividad requiera que el estudiante escriba el nombre de un instrumento musical. 

# **Atributos** 

1. Nombre Acción: Es el nombre que tendrá el GameObject de la acción y el nombre que se mostrará al validar la acción. 

1. Porcentaje de aprobación: Es el porcentaje con el cual se asume que se aprueba la acción, por defecto se establece en 100% lo cual indica que si el aprendiz nombra el objeto aprobará la acción 

1. Objetos ‘Objeto a etiquetar” 

* Nombre del objeto correcto: Es el nombre que se le asignará al objeto a nombrar, el nombre correcto es aquel que se debe escribir. Compara el nombre que escribe el aprendiz con el nombre que se debe escribir definido por el programador. 

* Objetos 3D: Es el objeto 3D a nombrar que se va a instanciar como objeto a nombrar, este puede ser un Prefab o un GameObject de la escena (se creará un duplicado) 

# **Evaluación** 

Cuando el estudiante considere necesario podrá interactuar con el objeto “ValidarAcción” para verificar si aprobó o no la acción. Esta validación verifica que haya nombrado con el teclado virtual el objeto correcto. Si aprueba la acción entonces se mostrará el mensaje de éxito.  