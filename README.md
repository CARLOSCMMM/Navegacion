# Proyecto de Navegación

Este es un proyecto de Android de ejemplo que demuestra cómo usar Navigation Component con una `Toolbar` y un menú.

## Fragmentos

El proyecto tiene dos fragmentos:

*   **`MainFragment`**: Este es el fragmento principal que se muestra cuando se inicia la aplicación. Muestra un texto simple que dice "Main Fragment".

*   **`SaveFragment`**: Este fragmento se muestra cuando el usuario toca el icono de guardar en la barra de herramientas. Muestra un texto simple que dice "Save Fragment".

## Navegación

La navegación entre los fragmentos se gestiona mediante el Navigation Component de Android Jetpack. El gráfico de navegación (`nav_graph.xml`) define los destinos y las acciones.

La `MainActivity` configura la `Toolbar` y maneja los clics en los elementos del menú (home y guardar) para navegar a los fragmentos correspondientes.
