# **Manejo de métodos en Java**
Un método en Java es un conjunto de instrucciones definidas dentro de una clase, que realizan una determinada tarea y a las que podemos invocar mediante un nombre.


Cuando se llama a un método, la ejecución del programa pasa al método y cuando éste acaba, la ejecución continúa a partir del punto donde se produjo la llamada.

Utilizando métodos:
-  Podemos construir programas modulares.
-  Se consigue la reutilización de código. En lugar de escribir el mismo código repetido cuando se necesite, por ejemplo para validar una fecha, se hace una llamada al método que lo realiza.


En Java un método siempre pertenece a una clase.
Todo programa java tiene un método llamado main. Este método es el punto de entrada al programa y también el punto de salida.


**1.ESTRUCTURA GENERAL DE UN MÉTODO JAVA** 


La estructura general de un método Java es la siguiente:


[especificadores] tipoDevuelto nombreMetodo([lista parámetros]) [throws listaExcepciones]
{
    // instrucciones
   [return valor;]
}
Los elementos que aparecen entre corchetes son opcionales.

especificadores (opcional): determinan el tipo de acceso al método. Se verán en detalle más adelante.

**tipoDevuelto**: indica el tipo del valor que devuelve el método. En Java es imprescindible que en la declaración de un método, se indique el tipo de dato que ha de devolver. El dato se devuelve mediante la instrucción return. Si el método no devuelve ningún valor este tipo será void.


**nombreMetodo**: es el nombre que se le da al método. Para crearlo hay que seguir las mismas normas que para crear nombres de variables.


**Lista de parámetros (opcional):** después del nombre del método y siempre entre paréntesis puede aparecer una lista de parámetros (también llamados argumentos) separados por comas. Estos parámetros son los datos de entrada que recibe el método para operar con ellos. Un método puede recibir cero o más argumentos. Se debe especificar para cada argumento su tipo. Los paréntesis son obligatorios aunque estén vacíos.


**throws listaExcepciones (opcional):** indica las excepciones que puede generar y manipular el método.


**return:** se utiliza para devolver un valor. La palabra clave return va seguida de una expresión que será evaluada para saber el valor de retorno. Esta expresión puede ser compleja o puede ser simplemente el nombre de un objeto, una variable de tipo primitivo o una constante.


El tipo del valor de retorno debe coincidir con el tipoDevuelto que se ha indicado en la declaración del método.
Si el método no devuelve nada (tipoDevuelto = void) la instrucción return es opcional.
Un método puede devolver un tipo primitivo, un array, un String o un objeto.
Un método tiene un único punto de inicio, representado por la llave de inicio {. La ejecución de un método termina cuando se llega a la llave final } o cuando se ejecuta la instrucción return.
La instrucción return puede aparecer en cualquier lugar dentro del método, no tiene que estar necesariamente al final.


2. IMPLEMENTACIÓN DE MÉTODOS EN JAVA


Pasos para implementar un método:
1.     Describir lo que el método debe hacer
2.     Determinar las entradas del método
3.     Determinar los tipos de las entradas
4.     Determinar el tipo del valor retornado
5.     Escribir las instrucciones que forman el cuerpo del método
6.     Prueba del método: diseñar distintos casos de prueba


Ejemplo de método: método que suma dos números enteros.


import java.util.*;


public class Metodos1 {


    public static void main(String[] args) {


        Scanner sc = new Scanner(System.in);


        int numero1, numero2, resultado;


        System.out.print("Introduce primer número: ");


        numero1 = sc.nextInt();


        System.out.print("Introduce segundo número: ");


        numero2 = sc.nextInt();


        resultado = sumar(numero1, numero2);


        System.out.println("Suma: " + resultado);


    }


    public static int sumar(int a, int b){


           int c;


           c = a + b;


           return c;


    }


}



# **Definición de funciones en Python**


Una función (o método) es la forma de definir una determinada acción que realiza un objeto.

**Definir Funciones**


Para definir una función, se escribe:

def nombre_de_la_funcion(parámetros):


    # aquí escribimos el código que realiza la acción que definimos


Los parámetros son datos contenidos en variables (una o más), que la función necesitará para realizar la acción. No siempre son necesarios. En nuestro caso, el parámetro self indica que la función requerirá de los atributos contenidos en la clase (los que ya vimos recientemente).


Por ejemplo: self.empresa está llamando al atributo “empresa” de la clase.
Mientras que mediante: self.empresa = 'Maestros del Web', le estoy asignando el valor “Maestros del Web” al atributo empresa de la clase (recuerda que un atributo es una variable).


**Referencia a propiedades**


Cuando necesito recurrir a un atributo de la clase, dentro de una función, escribo self.nombre_del_atributo


Todo el código contenido dentro de una función (es decir, el que esté debajo de la definición de la función, con tabulado), se llama algoritmo, y es el que indicará a la función, qué es lo que debe hacer.

**Interactuando con el usuario mediante raw_input**


    def set_cliente(self): 
        self.empresa = raw_input('\tEmpresa: ')
        self.cliente = raw_input('\tNombre del cliente: ')
raw_input() es una función. Pero no la definimos nosotros, sino que es una función nativa de Python.

La acción que realiza raw_input('Texto que le mostraré al usuario'), es:

Muestra al usuario el texto que se encuentra entre comillas, dentro de los parántesis (es decir, que este texto es un parámetro requerido por la función)
Espera que el usuario escriba algo
Luego, almacena lo que el usuario escribió. En nuestro caso, será almacenado en los atributos de la clase, empresa y cliente.


**Float() otra función nativa (propia) de Python**

 
		importe = raw_input('\tImporte bruto: $') 
		self.importe = float(importe)
Hemos almacenado en la variable “importe” un dato ingresado por el usuario:

importe = raw_input('\tImporte bruto: $')
Luego, asignamos esa variable (importe) como valor del atributo importe, pero esta vez, es el atributo importe de la clase:

self.importe = float(importe)

**Funciones nativas**


Float() al igual que raw_input() es una función nativa de Python. Su acción consiste en convertir en número flotante (es decir, con decimales), el número que le sea pasado como parámetro.