# Ejemplo de código No.1

```text

*CM* Declaramos una clase
clase UnaClaseDePrueba{

    priv #unAtributoPrivado;
    publ #unAtributoPublico;

    *CM* Declaramos un método público
    publ funcion unMetodo() {

        *CM* Declaramos una variable con valor cero.
        #i = 0;

        *CM* Accedemos a un atributo
        @YO->unAtributoPrivado = "Un valor cadena";

        *CM* Ciclo mientras (While en lenguajes populares)
        cicloMientrasQue (#i < 10) {

            *CM* Imprimimos la variable #i
            mostrar #i;

            *CM* Aumentamos la variable #i en 1
            #i++;
        }
    }
    
    prot funcion unMetodoDos() {
         *CM* Declaramos una variable y la mostramos en modo debug.
         #unaVariable = "Compiladores 2023";
         depr(#unaVariable);
    }

    priv funcion unMetodoTres() {
         *CM* Declaramos variables y detenemos el programa.

        *CM* Declaramos una variable nula.
        #z = nulo;

        *CM* Validamos si la variable es igual a un valor entero.
        cumple (#z IGUAL 1 O #z == 10) {
            #z = "Es igual a 1 o 10";
        }

        *CM* Si la variable está vacía, la llenamos con una cadena.
         cumple (vacia(#z)) {
            #z = "Una prueba";
         }
         noCumple {
              mostrar "No cumplió"; 
         }

        *CM* Declaramos otras variables
         #a = 1;
         #b = 2;
         #c = 3;

         #a = #b + #c;
         mostrar #a;
         mostrar #z;

         *CM* Declaramos un arreglo
         #arreglo = [];
         
         cicloMientrasQue (#i < 10) {

            *CM* Imprimimos la variable #i
            #arreglo[] = #i;

            *CM* Aumentamos la variable #i en 1
            #i++;
        }

        *CM* Detenemos el programa
         morir();
    }
}
```