![Logo Arguisanos](https://github.com/aigora/twQ103-arguisanos/blob/master/images/DiagramadeFlujo.Arguisanos.png)
# PROYECTO **ARGUISANOS**

_Arguisanos_ es un proyecto creado para hacer más fácil la labor de llevar una dieta saludable, equilibrada y variada en una dia a dia cada vez mas ajetreado. Este asesor de menús te ayudará a organizar tu dieta semanalmente, evitando que caigas en la tentación de alimentarte de platos precocinados y comida basura, que se han demostrado que pueden agravar la salud. 
Por ello, podrás olvidarte de pensar qué comer e incluso hasta cómo cocinarlo, pues **Arguisanos** no sólo te compondrá menus equilibrados, sino que también te muestra las recetas que tengas guardadas. A demás, si no te gusta el menú, puedes crear uno nuevo con solo introducir la opción.

### Los objetivos iniciales del proyecto **Arguisanos** son los siguientes:

- Proporcionar un calendario semanal con comidas equilibradas nutricionalmente.
- Promover una alimentación sana y equilibrada, evitando que los usuarios acaben comprando alimentos precocinados o poco saludables.
- Facilidad de uso, y ahorro tiempo al usuario en organizar su alimentación.
- Dar la posibilidad de modificar el menú, añadir otras recetas y proporcionar alternativas que amplíen la variedad de la dieta.
- Evitar la repetición y monotonía de platos, algo que haría más complicado llevar la dieta a cabo.
- Mostrar, si se dispone y el usuario así lo desea, la receta de los diferentes platos que la componen.

El resultado final del proyecto es satisfactorio, y desempeña los objetivos iniciales propuestos.

Dentro de las funcionalidades implementadas en el proyecto, se encuentra la de crear una cuenta con usuario y contraseña, para así poder iniciar sesión, y con ella ver tus menús. De esta manera, sólo quien disponga de la contraseña puede acceder a tu menú. Así, no sólo te aseguras de que el menú de la semana en curso no sea borrado por otro usuario o remplazado por su menú; sino que también facilita visualmente el programa si hay muchos usuarios registrados con diferentes menús. A demás, el programa tiene un máximo de intentos de inicio de sesión y comprueba mayúsculas en el usuario.

Una vez inicias sesión accedes al menú de usuario, donde se genera un menú automático si en la semana en curso no se había creado ninguno, y lo carga si ya existía. Este menú se crea a partir de un algoritmo donde en cada plato intervienen dos consideraciones de peso, una primera de 2/3 y la segunda de 1/3, de porcentajes cambiables en la definición de constantes globales. Estas consideraciones, que son por tipo de alimento, se añaden a las proporción de kcal de estos alimentos que deben tomarse a lo largo del día (contando con que el usuario también desayuna y merienda). No obstante, la cantidad promedio de kcal también puede cambiarse, así como la precisión de los cálculos, pues se estiman en un determinado rango de variabilidad. Los platos elegidos se realizan mediante las funciones:
`srand()`
`rand()`
Donde `srand()` es la semilla, es decir, la función que aplica un valor inicial para que la función rand() obtenga número pseudo aleatorio. Pseudoaleatorio porque es predecible y único, por lo que para que tenga más libertad se introduce en `srand()` un valor cambiante como es el tiempo del sistema, que controlamos con la librería `<time.h>`. Esta librería a demás se utiliza tanto para conocer el día en el que nos encontramos de semana y mes, como para generar los archivos de texto de los menús en formatos `Ddd_dd_usuario.txt` y `semana_dd_mmm_usuario.txt`.
El primero guarda los números de los platos para poder imprimir por pantalla el menú, si seguimos en la semana expresada en el nombre del archivo. De lo contrario crea un nuevo menú para la semana en curso y guarda el menú en el segundo archivo con un formato visual. Así el usuario podrá acceder a él y ver lo que ha comido cuando desee, puesto que como no coinciden los nombres no se borran.
A demás el programa intenta evitar que se repitan los platos a lo largo de la semana. Repite la acción de generar el menú de cada día a lo largo de los siete días intentando no repetir. Cuantos más platos haya guardados más difícil que se repitan, porque hay que tener en cuenta que al estar limitado por las kcal diarias recomendadas, no todos los platos pueden casar juntos.

Por otra parte, existe un recetario donde se muestran todos los platos que intervienen en la generación del menú. En éste, se muestra la lista de platos y se da la opción al usuario de crear nuevos platos o eliminarlos, verificando que introduce los datos necesarios para poder hacer los cálculos de kcal, y que el plato no exista. A demás, si desea consultar la receta de alguno de los platos puede introducir el numero del plato y se imprime por pantalla. Si la receta no existe se le avisa al usuario para que pueda crearla en ese mismo momento si lo desea. 

_Tutorial de utilización del programa_:

Una vez se accede al programa, *Arguisanos* te da la bienvenida y te muestra el menú principal donde aparecen las distintas funcionalidades.
Si nunca has entrado puedes crear una cuenta nueva, y si ya la tienes puedes iniciar sesión para acceder a tu menú de la semana en curso. La otra opción es entrar al recetario, donde se mostrarán los platos. Podrás añadir, o eliminar platos y acceder a las recetas que se tengan guardadas. Si no existe y quieres crear una lo puedes hacer directamente desde el programa. Si en algún momento quieres volver al menú principal o salir puedes hacerlo, estas opciones aparecerán cuando tengas que elegir una opción, para que sea más fluido el manejo del programa. A demás, en las decisiones importantes te avisará para que las tengas en cuenta a la hora de tomarlas, como por ejemplo al eliminar un plato.

**_Funciones_**:
Se han utilizado en el programa numerosas funciones que han contribuido a simplificar el programa. Un ejemplo son las funciones de cargar ficheros, pues `platos.csv` se utiliza constantemente para cálculos, introducción de platos, el menú...; y `cuentas.txt` igual. No obstante, a la hora de escribir se ha hecho dentro de cada función que lo necesitaba, puesto que en muchos casos se tenían que manejar muchos datos tanto para imprimir como los que se guardaban, que de haberse guardado en el main hubiese sido algo engorroso.
Otra funcion que vemos mucho es el banner_inicio(); que dependiendo de las especificaciones del momento imprime una cosa u otra. Por ejemplo, al entrar te da la bienvenida, y cuando te registras te saluda. A demás que el usuario vea la información que le interesa en ese momento se utiliza mucho `system("cls")`. La función `switch()` se utiliza mucho, y el juego de returns también es muy interesante para salir, volver, recibir datos de contabilización, etc.
También hay funciones de organización como `menu_nivel_1()` para organizar lo que se imprime por pantalla o `imprimirMenu()` para recibirlo por pantalla, o `impresionMenu()` para imprimir los ficheros de menus.
Funciones concetenadas como `impresionMenu()`, por ejemplo, que contiene `Menu()`, `imprimirMenu()` y `banner_inicio()`. Donde `Menu()` contiene `ficheroPlatos()` y `comprobador()` que comprueba que los cálculos de kcal son correctos.

En definitiva, lo que se ha intentado en este programa de relativa complejidad, es jerarquizar tanto el código como la parte visual del programa, para facilitar a los usuarios y programadores su uso y modificación. Agrupando datos en archivos para facilitar tanto su análisis, como poder modificarlos, razon por la que `platos.csv` está echo en dicho formato. A demás, para no perder la información de los menús los hemos guardado por días, y con un formato tanto de nombre como de contenido entendible para cualquier usuario.

### **Diagrama de flujo del proyecto:**

[Diagrama de flujo](https://github.com/aigora/twQ103-arguisanos/blob/master/images/DiagramadeFlujo.Arguisanos.png)

