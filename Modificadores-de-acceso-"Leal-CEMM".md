El lenguaje de programanción "LEAL-CEMM" Uitiliza los siguientes modificadores de acceso que se utilizan para controlar el acceso a las propiedades y métodos de una clase:

## 1. publica:

Las propiedades y métodos declarados como "publica" son accesibles desde cualquier parte del código, ya sea dentro o fuera de la clase.

### Ejemplo de Método publica

```shell
clase Ejemplo {
  publ #propiedad_publico = "Esta propiedad es pública";
  
  funcion publ metodo_publico() {
    regrese "Este método es público";
  }
}

#ejemplo = nuevo Ejemplo();
mostrar #ejemplo->propiedad_publica; // salida: Esta propiedad es pública
mostrar #ejemplo->metodo_publico(); // salida: Este método es público
```



## 2. protegido:

Las propiedades y métodos declarados como protegidos solo son accesibles dentro de la clase y por las clases que heredan de ella.

### Ejemplo de método Protegido

```shell
clase Ejemplo {
  prot #propiedad_protegida = "Esta propiedad es protegida";
  
  funcion prot metodo_protegido() {
    regrese "Este método es protegido";
  }
}

clase EjemploHijo extiende Ejemplo {
  funcion publ obtenerPropiedadProtegida() {
    regrese #esta->propiedad_protegida;
  }
  
  funcion publ llamarMetodoProtegido() {
    regrese #esta->metodo_protegido();
  }
}

#ejemploHijo = nuevo EjemploHijo();
mostrar #ejemploHijo->obtenerPropiedadProtegida(); // salida: Esta propiedad es protegida
mostrar #ejemploHijo->llamarMetodoProtegido(); // salida: Este método es protegido
```



## 3. privada:

Las propiedades y métodos declarados como privados solo son accesibles dentro de la clase que los define.

### Ejemplo de método privada

```shell
clase Ejemplo {
  priv #propiedad_privado = "Esta propiedad es privada";
  
  funcion priv metodo_privado() {
    regrese "Este método es privado";
  }
  
  funcion priv obtenerPropiedadPrivada() {
    regrese #esta->propiedad_privada;
  }
  
  funcion publ llamarMetodoPrivado() {
    regrese #esta->metodo_privado();
  }
}

#ejemplo = nuevo Ejemplo();
mostrar #ejemplo->obtenerPropiedadPrivada(); // error: Acceso no válido a propiedad privada
mostrar #ejemplo->llamarMetodoPrivado(); // error: Acceso no válido a método privado



