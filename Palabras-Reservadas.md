## 1. detenElCompilador
Detiene la ejecución del compilador. Esto puede ser útil para embeber información en scripts de LEAL CEMBM, como en archivos de instalación.

## 2. romper
romper finaliza la ejecución de la estructura Para, ParaCada, mientras, hacer-mientras o Cambiar en curso.

## 3. clon
Para crear una copia de un objeto se utiliza la palabra clave clon (que invoca, si fuera posible, al método __clon() del objeto). No se puede llamar al método __clon() de un objeto directamente.
**Ejemplo**
#copia_de_objeto = clon #objeto;

Cuando se clona un objeto, LEAL CEMBM llevará a cabo una copia superficial de las propiedades del objeto. Las propiedades que sean referencias a otras variables, mantendrán las referencias.

__clon(): evitar

Una vez que la clonación ha finalizado, se llamará al método __clon() del nuevo objeto (si el método __clon() estuviera definido), para permitirle realizar los cambios necesarios sobre sus propiedades.

## 4. morir
morir — Equivalente a salida
Este constructor de lenguaje es equivalente a salida().

## 5. vacia
vacia — Determina si una variable está vacía.
Determina si una variable es considerada vacía. Una variable se considera vacía si no existe o si su valor es igual a falso. vacia() no genera una advertencia si la variable no existe.


## 6.interruptorFinal
LEAL CEMBM ofrece una sintaxis alternativa para algunas de sus estructuras de control, a saber: sí, mientras, Para, ParaCada, y Cambiar. En cada caso, la forma básica de la sintaxis alternativa es cambiar la llave de apertura por dos puntos (:) y la llave de cierre por FinalSí;, FinalMientras;, FinalPara;, FinalParaCada;, o FinalCambiar;, respectivamente.

## 7. final
introduce la nueva palabra clave final, que impide que las clases hijas sobrescriban un método, antecediendo su definición con final. Si la propia clase se define como final, entonces no se podrá heredar de ella.

## 8. funcion 
Cualquier código LEAL CEMBM válido puede aparecer dentro de una función, incluso otras funciones y definiciones de clases.
Los nombres de las funciones siguen las mismas reglas que las demás etiquetas de LEAL CEMBM. Un nombre de función válido comienza con una letra o guión bajo, seguido de cualquier número de letras, números o guiones bajos.

##9. incluir
La sentencia incluir incluye y evalúa el archivo especificado.
Los archivos son incluidos con base en la ruta de acceso dada o, si ninguna es dada, el incluir_camino especificado. Si el archivo no se encuentra en el incluir_camino, incluir finalmente verificará en el propio directorio del script que hace el llamado y en el directorio de trabajo actual, antes de fallar. El constructor incluir emitirá una advertencia si no puede encontrar un archivo, éste es un comportamiento diferente al de requerir, el cual emitirá un error fatal..
Si una ruta es definida — ya sea absoluta (comenzando con una letra de unidad o \ en Windows o / en sistemas Unix/Linux) o relativa al directorio actual (comenzando con . o ..) — el incluir_camino será ignorado por completo. Por ejemplo, si un nombre de archivo comienza con ../, el interprete buscará en el directorio padre para encontrar el archivo solicitado
Para más información sobre como LEAL CEMBM maneja la inclusión de archivos y la ruta de accesos para incluir, ver la documentación de incluir_camino.

##10. 







