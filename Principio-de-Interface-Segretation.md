El Principio de Segregación de Interfaces, también conocido como Principio de Separación de Interfaces, Interface Segregation Principle o ISP, es el cuarto de los principios SOLID de la programación orientada a objetos. Éste dice que:
«Los objetos no deberían verse forzados a depender de interfaces que no utilizan»
Esto viene a decir que cuando creamos interfaces (protocolos) para definir comportamientos, los objetos que se conforman a ellos no deberían verse forzados a implementar métodos que no va a utilizar. 

Veamos un ejemplo que esté violando este principio.
Supongamos que estamos creando un videojuego con Animales para la cual se usara interfaces en lugar de herencia para esto empezamos creando la interfaz con los metodos correr() y hablar().
![SOLID](https://raw.githubusercontent.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-XavierChavez916/main/solid1.png)

Y se crea los animales que tendria dicho juego:

![GATO](https://raw.githubusercontent.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-XavierChavez916/main/solid2.png)

![PERRO](https://raw.githubusercontent.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-XavierChavez916/main/solid3.png)

Ahora se añadira mas animales como por ejemplo un pez, por lo cual se agregaria un nuevo metodo llamado nadar() a la interfaz animal.

![SOLID](https://raw.githubusercontent.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-XavierChavez916/main/solid4.png)

Después de implementar el método nadar() en las clases perro y gato (todos ellos pueden nadar) es momento de crear las primeras clases de peces:

![SOLID](https://raw.githubusercontent.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-XavierChavez916/main/solid5.png)

Aqui nos damos cuenta que los otros metodos quedarian vacios para esta clase Pez ya que no puede hablar ni correr.

Cuando te encuentras con una interfaz que define muchos comportamientos, es mejor separarlo (segregarlo), en interfaces o protocolos más pequeños que definen un único comportamiento.
Así, con el ejemplo anterior, podríamos romper la clase Animal, que actualmente describe los comportamientos de correr, hablar o nadar, en protocolos específicos para cada comportamiento: correr(), hablar() y nadar().

![SOLID](https://raw.githubusercontent.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-XavierChavez916/main/solid1_.png)

![SOLID](https://raw.githubusercontent.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-XavierChavez916/main/solid2_.png)

![SOLID](https://raw.githubusercontent.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-XavierChavez916/main/solid3_.png)

Despues de segregar los comportamientos podemos hacer que los objetos se conformen a los protocolos que necesita siendo asi:

![SOLID](https://raw.githubusercontent.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-XavierChavez916/main/solid_4.png)

![SOLID](https://raw.githubusercontent.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-XavierChavez916/main/solid_5.png)

![SOLID](https://raw.githubusercontent.com/ProgOrientadaObjetos-P-AA2021/consulta-2bim-XavierChavez916/main/solid6_.png)


El Principio de Segregación de Interfaces ayuda a poder crear nuestra arquitectura utilizando la composición de protocolos o interfaces, evitando así los Fat Interfaces que en la mayoría de los casos obligan a dejar métodos vacíos o lanzar errores en aquellos métodos que no tiene sentido implementar. 
Cuando «contaminas» una interfaz o protocolo con muchos métodos, que hacen diferentes cosas, acabas teniendo los siguientes problemas:
Fat interfaces (interfaces gordas): interfaces o protocolos enormes, con gran cantidad de métodos y/o variables que dificultan la legibilidad y mantenibilidad de tu código. Es como estar violando el Single Responsibility Principle, pero con las interfaces.
Fuerzas a los objetos que se conforman al protocolo a implementar métodos que no tienen sentido para ellos, como por ejemplo, el método correr() y hablar() para los peces

