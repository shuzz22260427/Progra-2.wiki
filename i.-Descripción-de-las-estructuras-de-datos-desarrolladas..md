Para este proyecto se utilizan listas simplemente enlazadas para manipular datos, por ejemplo los datos de los dragones, o la lista que va a ser serializada y mandada al servidor. Estas listas van a tener sus métodos necesarios para ejecutar sus respectivas funciones. Algunas de estas listas creadas para manejar la lógica del juego, son las siguientes:

- Lista de Dragones:

Esta lista simple es usada para crear los dragones enemigos con sus respectivas características para ser ordenadas por los métodos de ordenamiento, es necesaria para ver el funcionamiento correcto del juego a como se definen los requisitos de lógica en la guía de trabajo, y así marcar bien el progreso del juego. En ella se almacenan todas los dragones que siempre se van a ordenar una vez que el jugador asesine un dragón.

- Lista para enviar al server:

Esta lista simple es usada para almacenar los datos de los dragones y así mandarlos al server para que este pueda, por medio de su lógica, reacomodar los dragones.

- Árbol Binario:

Los árboles se visualizan en grupos de diez. Como el número total de dragones es 100 y cada fila es de 10. Cuando se ordenan, siguiendo las reglas de árboles binarios, se modifican las posiciones en X y en Y de los dragones por orden de categoría. Primero el Comandante, luego los Capitanes, y finalmente la Infantería. Cuando algún dragón muere (o sea, se reduce la lista total de dragones), otro dragón de la fila de atrás se convierte en parte del árbol y se organiza en el mismo árbol.

- Árbol AVL:

Funciona de manera muy parecida a los anteriores, pero utiliza la estructura de datos en una clase de árbol AVL para manejar las rotaciones. De la misma forma, se obtienen las edades de cada dragón de la fila, se introducen en un árbol AVL interno que luego es leído para que, de manera recursiva, se modifiquen las posiciones en X y Y de los dragones correspondientes a partir de la raíz del árbol AVL. Es un poco más complejo que los binarios, pero al igual que estos, si un dragón muere, igual es reemplazado con otro de la fila siguiente.

- Árbol B:

Este es bastante simple, es solo un texto que se muestra en una esquina de la pantalla con los nombres de los dragones en juego siguiendo las reglas de árboles B. Los datos se obtienen de manera iterativa y se actualiza cada vez que uno muere.