El luenguaje de programación de LEAL CEMM admite varios tipos de ciclos (bucles) para controlar la ejecución repetitiva de un conjunto de instrucciones y estos son:

## 1. Ciclo para

Este se utiliza para ejecuar una serie de instrucciones un número determinado de veces, controlando una varible que se incrementa o decrementa en cada iteración.

### Ejemplo de Ciclo For

```shell
para (#i = 0; #i < 10; #i++) {
    eco #i;
}
```



## 2. Ciclo mientras

Este ciclo se utiliza para ejecutar una serie de instrucciones mientras se cumpla una conidición

### Ejemplo de ciclo mientras

```shell
#i = 0;
mientras (#i < 10) {
    eco #i;
    #i++;
}
```



## 3. Ciclo hacer-mientras

Es similar al ciclo mientras, pero se ejecuta al menos una vez antes de verificar la condición.

### Ejemplo de ciclo hacer-mientras

```shell
#i = 0;
hacer {
    eco #i;
    #i++;
} mientras (#i < 10);
```



## 4. Ciclo ParaCada

Este ciclo se utiliza para recorrer un array o una colección de elementos y ejecutar una sarie de instrucciones para cada elemento.

### Ejemplo de ciclo ParaCada

```shell
#formacion = [1, 2, 3, 4, 5];
ParaCada (#formacion como #valor) {
    eco #valor;
}
```


