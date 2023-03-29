## 1. detenElCompilador
Detiene la ejecución del compilador. Esto puede ser útil para embeber información en scripts de LEAL CEMBM, como en archivos de instalación.

## 2. Romper
romper finaliza la ejecución de la estructura Para, ParaCada, mientras, hacer-mientras o Cambiar en curso.

## 3. Clon
Para crear una copia de un objeto se utiliza la palabra clave clon (que invoca, si fuera posible, al método __clon() del objeto). No se puede llamar al método __clon() de un objeto directamente.
**Ejemplo**
#copia_de_objeto = clon #objeto;

Cuando se clona un objeto, LEAL CEMBM llevará a cabo una copia superficial de las propiedades del objeto. Las propiedades que sean referencias a otras variables, mantendrán las referencias.

__clon(): evitar

Una vez que la clonación ha finalizado, se llamará al método __clon() del nuevo objeto (si el método __clon() estuviera definido), para permitirle realizar los cambios necesarios sobre sus propiedades.

## 4. Morir
morir — Equivalente a salida
Este constructor de lenguaje es equivalente a salida().

## 5. Vacia
vacia — Determina si una variable está vacía.
Determina si una variable es considerada vacía. Una variable se considera vacía si no existe o si su valor es igual a falso. vacia() no genera una advertencia si la variable no existe.


## 6.InterruptorFInal
LEAL CEMBM ofrece una sintaxis alternativa para algunas de sus estructuras de control, a saber: sí, mientras, Para, ParaCada, y Cambiar. En cada caso, la forma básica de la sintaxis alternativa es cambiar la llave de apertura por dos puntos (:) y la llave de cierre por FinalSí;, FinalMientras;, FinalPara;, FinalParaCada;, o FinalCambiar;, respectivamente.

## 7. Final
introduce la nueva palabra clave final, que impide que las clases hijas sobrescriban un método, antecediendo su definición con final. Si la propia clase se define como final, entonces no se podrá heredar de ella.

## 8. Funcion 
Cualquier código LEAL CEMBM válido puede aparecer dentro de una función, incluso otras funciones y definiciones de clases.
Los nombres de las funciones siguen las mismas reglas que las demás etiquetas de LEAL CEMBM. Un nombre de función válido comienza con una letra o guión bajo, seguido de cualquier número de letras, números o guiones bajos.

##9. 







