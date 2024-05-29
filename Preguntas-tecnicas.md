# ¿Cómo instalo y configuro el proyecto?
Para instalar o clonar el repositorio lo tendrás que hacer mediante la herramienta de git(bash, karken, descktop ...), he importarlo a tu ide, recomendamos utilizar Eclipse debido a su extensión de windows builder, ya que esto ayudara a entender y ver de manera visual las interfaces graficas del proyecto, con lo que se recomienda utilizar el import.

# ¿Qué versiones de las herramientas y librerías se requieren?
Para este proyecto necesitaras por lo menos en eclipse la librería JDK-21, con lo que si se dispone menor a este no se puede asegurar la funcionalidad del proyecto

# ¿Cómo puedo agregar nuevas funcionalidades?
Para agregar nuevas vistas debes de crearlas en el main de este modo `vistas["tuNumero"] = new _10_Publicar();` y a partir de ahí tu pestaña construirla y enlazarla.
El modelo es el componente de la aplicación que maneja la lógica de datos en este habrá que meter todos los métodos para manipular los datos, este clase se encargara de gestionar la base de datos, tanto como meter datos como sacarlo o implementar la lógica del proyecto.
El controlador actúa como intermediario entre el modelo y la vista. El controlador recibe las acciones del usuario desde la vista, las procesa , y luego actualiza la vista para reflejar los cambios en el modelo. En palabras resumidas es el que coge la información delos dos partes y las reparte.

# ¿Dónde se encuentra la documentación del código?
La documentación del código se trata de un javadoc que se encontrara en la ultima versión de proyecto.