# Visor 3D de escenarios — subcuenca del río Shullcas

Prototipo web interactivo para explorar lluvia y escenarios visuales de inundación.

## Abrir en VS Code

1. En VS Code, selecciona **Archivo → Abrir carpeta…**.
2. Abre la carpeta `visor-shullcas`.
3. Edita `index.html`.
4. Para verlo, abre `index.html` directamente en un navegador. También puedes usar la extensión **Live Server** de VS Code y elegir **Open with Live Server**.

No requiere instalación de dependencias ni compilación.

## Interacciones disponibles

- Arrastrar sobre el visor para rotar el relieve.
- Usar la rueda del ratón para acercar o alejar.
- Cambiar intensidad, duración y periodo de retorno conceptual.
- Activar o desactivar terreno, drenaje y mancha de agua.

## Alcance actual

El relieve, el cauce, la mancha de agua y las cifras son sintéticos y solo sirven para demostrar la interfaz. No son topografía, caudales ni resultados hidráulicos medidos del Shullcas. Para convertirlo en un gemelo digital con escenarios locales se deben incorporar datos verificados, por ejemplo un modelo digital de elevación, geometría del cauce, lluvia/caudal y parámetros/condiciones de borde de un modelo hidráulico; luego validar sus resultados con referencias independientes.
