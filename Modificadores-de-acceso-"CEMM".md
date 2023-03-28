CEMM Uitiliza los siguientes modificadores de acceso que se utilizan para controlar el acceso a las propiedades y métodos de una clase:

## publica

Las propiedades y métodos declarados como "publica" son accesibles desde cualquier parte del código, ya sea dentro o fuera de la clase.

### Ejemplo de Método publica

```shell
clase Ejemplo {
  publica #propiedad_publica = "Esta propiedad es pública";
  
  publica funcion metodo_publico() {
    regrese "Este método es público";
  }
}

#ejemplo = nuevo Ejemplo();
eco #ejemplo->propiedad_publica; // salida: Esta propiedad es pública
eco #ejemplo->metodo_publico(); // salida: Este método es público
```



## protegido:

Las propiedades y métodos declarados como protegidos solo son accesibles dentro de la clase y por las clases que heredan de ella.

### Ejemplo de método Protegido

```shell
clase Ejemplo {
  protegido #propiedad_protegida = "Esta propiedad es protegida";
  
  funcion protegido metodo_protegido() {
    regrese "Este método es protegido";
  }
}

clase EjemploHijo extiende Ejemplo {
  funcion publica obtenerPropiedadProtegida() {
    regrese #esta->propiedad_protegida;
  }
  
  funcion publica llamarMetodoProtegido() {
    regrese #esta->metodo_protegido();
  }
}

#ejemploHijo = nuevo EjemploHijo();
eco #ejemploHijo->obtenerPropiedadProtegida(); // salida: Esta propiedad es protegida
eco #ejemploHijo->llamarMetodoProtegido(); // salida: Este método es protegido
```



## Privada

Las propiedades y métodos declarados como privados solo son accesibles dentro de la clase que los define.

### Ejemplo de método privada

```shell
clase Ejemplo {
  privada #propiedad_privada = "Esta propiedad es privada";
  
  funcion privada metodo_privado() {
    regrese "Este método es privado";
  }
  
  funcion privada obtenerPropiedadPrivada() {
    regrese #esta->propiedad_privada;
  }
  
  funcion publica llamarMetodoPrivado() {
    regrese #esta->metodo_privado();
  }
}

$ejemplo = new Ejemplo();
echo $ejemplo->obtenerPropiedadPrivada(); // error: Acceso no válido a propiedad privada
echo $ejemplo->llamarMetodoPrivado(); // error: Acceso no válido a método privado



