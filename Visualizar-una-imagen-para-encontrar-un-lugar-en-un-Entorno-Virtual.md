# **Descripción** 

Esta acción tendrá el nombre acción que el desarrollador ingrese en el inspector. Instancia objetos mostrar imagen, lo cual agrega un GameObject con un Canvas donde se tendrá el título ingresado, el texto que acompañará la imagen y por último la imagen que se desea mostrar. Estos objetos instanciados ya tienen la funcionalidad de activación, para lo cual el estudiante deberá presionar el botón ‘A’ y se mostrará la imagen con la información agregada. Al finalizar la actividad de aprendizaje el sistema calcula el porcentaje de objetos mostrar imagen con los que interactuó el estudiante (las imágenes que vió), si el porcentaje es mayor al porcentaje aprobado entonces la acción se tomará como aprobada. 

 
# **Atributos** 

1. Nombre Acción: Es el nombre que tendrá el GameObject de la acción y el nombre que se mostrará al validar la acción y al final en el panel de resultados junto al porcentaje de aciertos y desaciertos 

1. Porcentaje de Aprobado: Es el porcentaje con el cual se asume que se aprueba la acción, por defecto se establece en 80% lo cual indica que si abre el 80% de las imágenes se aprobará la acción 

1. Objeto Mostrar Imagen: 

* Nombre Objeto Mostrar Imagen: Es el nombre que tendrá el GameObject que mostrará la imagen  

* Título: Es el título que aparece arriba del panel donde se mostrará la imagen 

* Texto: Es el texto que se muestra arriba de la imagen que se va a mostrar 

* Imagen: Es la imagen (Sprite) que se desea mostrar y está ubicada en el centro del panel  

 

# **Evaluación** 

Al momento de “Terminar” la actividad de aprendizaje se valida el porcentaje de imágenes que fueron mostradas o no, en caso de que haya abierto más del porcentaje aprobado configurado en la acción entonces se dará por aprobada la acción.