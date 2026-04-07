¿Qué cambia cuando un contenedor pasa a ser grid?
- Un contenedor padre empiza a trabajar con filas y columnas.
¿Quiénes se convierten en elementos grid?
- Los elementos hijos del contenedor padre al que se le indica el "display: grid;".

¿Qué diferencia existe entre grid-template-columns y grid-template-rows?
- La diferencia esta en el mismo nombre de los atributos; columns (Columnas) - rows (Filas). Uno se encarga define columnas (eje horizontal / ancho) y el otro define filas (eje vertical / alto) en la página web.
¿Qué valor aporta gap a la legibilidad del layout?
- "gap: 1rem;" es un atributo CSS que se aplica en "display: flex;", "display:grid", entre otros para agregar separación entre los elementos hijos del contenedor al que se aplica este display.

* CSS Aplicado:
- Definición alto minimo que debe ocupar la página
- Usado para definir el tamaño de las columnas
- Usado para definir el tamaño de las filas
- Separación entre elementos del contenedor padre
- Ajuste interno dentro del contenedor padre

.container{
  display: grid;
  min-height: 100vh;
  grid-template-columns: 220px 1fr 320px;
  grid-template-rows: 80px 1fr 60px;
  gap: 1rem;
  padding: 1rem;
}

.header {
  grid-area: header;
  background: var(--header);
  border-radius: 0.5rem;
  padding: 1rem;
  grid-column: 2 / 3;
}

.sidebar {
  grid-area: sidebar;
  background: var(--grid-color);
  border-radius: 0.5rem;
  padding: 1rem;
  grid-column: 1 / 2;
}

.main {
  grid-area: main;
  background: var(--main);
  border-radius: 0.5rem;
  padding: 1rem;
  grid-column: 2 / 3;
}

.footer {
  grid-area: footer;
  background: var(--footer);
  border-radius: 0.5rem;
  padding: 1rem;
  grid-column: 1 / 4;
}

¿Qué ventaja tiene nombrar zonas del layout?
- Puedes tener un control más simple de que área va ocupar cada elemento hijo en el contenedor. 
¿Qué error aparece si usamos grid-area sin definir grid-template-areas?
- grid-area sí funciona sin grid-template-areas, pero solo como shorthand de grid-row y grid-column. Lo que no funciona es usar nombres (header, main, etc.) sin definir grid-template-areas.

-- Antes de definir con el grid-area 
![alt text](image.png)
-- Después de definir con el grid-area
![alt text](image-1.png)

¿Qué evidencia confirma que el contenedor sí está funcionando como grid?
- Una forma de evidenciar que estamos haciendo uso de grid es con las herramientas de desarrollador con "F12" abrimos las devtools del navegador ahí visualizamos la estructura de nuestro HTML5; podemos ver la opción de visualizar grid al costado del contenedor padre al que se le aplico el "display: grid;".
![alt text](image-2.png)
¿Qué propiedad te resultó más útil para controlar la estructura?
- Las unicas veces que he trabajado con grid son para bento-grid, para tener un cuerpo estatico header-main-footer, o en algunas páginas donde se tenga que mostrar un listado grande ocupando la mayor cantidad de espacio de la pantalla y una forma de hacerlo es con grid.

* grid-template-areas → legibilidad
* grid-template-columns con fr → control flexible
* auto-fit/minmax → responsive sin media queries

* CSS aplicado usualmente para el caso de listas grandes con paginado.
.container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
}

¿Por qué es importante mantener orden en archivos y recursos?
- Mantener un orden y en el mejor de los casos usar metodologías para la organización y estructura de nuestros archivos y recursos nos permiten poder escalar proyectos pequeños o asentar las bases para futuros proyecto tomando como inicio algo realizado previamente. Manteniendo un orden y estructura, podemos identificar fácilmente que cambiar, donde cambiar y si es necesario y no es útil solo para nosotros sino para futuros programadores que busquen entender o mejorar el código realizado por nosotros. Por eso es bueno mantener una arquitectura limpia, patrones y comentarios necesarios para funciones complejas o en este caso estilos muy complejos.
¿Qué diferencia existe entre cambiar la apariencia y cambiar la funcionalidad?
- Si solo se busca cambiar la apariencia de un solución, aplicativo o software en general es meramente estetico, es decir, nuestra calculadora puede verese sin botones estilizados, sin fondo o contorno y la salida no esta encima de los números como usualmente lo estaría, pero sigue dando el mismo resultado sea suma, resta, multiplicar, dividir, entre otros. La funcionalidad es como la logica que trabaja por dentro de esta solución, tomando en cuenta las decisiones que toma el usuario en la vista.

¿Qué ventaja tiene trabajar Grid después de haber estudiado Flexbox?
- Podemos combinar ambos modelos de diseño para generar una página web con estilos responsive de manera lineal unidemensional y bidireccional.
¿Cómo se conecta esta práctica con el logro de la unidad?
- Nos permite mejorar las habilidades de creación de contenedores grid CSS e identificar como modificar a los elementos hijos para tener un mejor estilo UX/UI en nuestro frontend.