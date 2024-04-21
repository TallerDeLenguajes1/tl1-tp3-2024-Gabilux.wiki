**Memória estática:** Es el espacio en memoria que se crea al declarar variables de cualquier tipo de dato (primitivas [int,char...] o derivados [struct,matrices,punteros...]). La memoria que estas variables ocupan no puede cambiarse durante la ejecución y tampoco puede ser liberada manualmente.

Memória dinámica:Es memoria que se reserva en tiempo de ejecución. Su principal ventaja frente a la estática, es que su tamaño puede variar durante la ejecución del programa. (En C, el programador es encargado de liberar esta memoria cuando no la utilice más). El uso de memoria dinámica es necesario cuando no se sabe el numero exacto de datos/elementos a tratar.
La memoria dinámica puede afectar el rendimiento. Puesto que con la memoria estática el tamaño de las variables se conoce en tiempo de compilación, esta información está incluida en el código objeto generado, por lo cual el proceso es muy eficiente. Cuando se reserva memoria de manera dinámica, se tienen que llevar a cabo varias tareas, como buscar un bloque de memoria libre y almacenar la posición y tamaño de la memoria asignada, de manera que pueda ser liberada más adelante. Todo esto representa una carga adicional, aunque esto depende de la implementación y hay técnicas para reducir su impacto.


Cuadro Resumen:

**Memória Estática **                                               |**Memória Dinámica**
                                                                    |
-Tiene una duración fija, y se libera automáticamente.              | -Debe declararse de manera explicitra y continúa existiendo hasta ser liberada por 
                                                                    | el programador(en C, para la reserva y liberación utilizamos con las funciones 
                                                                    | malloc y free, respectivamente).

-Se aloja en el stack del proceso                                   |Se aloja en el heap del proceso

-Deventaja: El tamaño esta predeterminado                           |-Ventaja:el tamaño de la memoria dinámica puede variar durante la ejecución del 
                                                                    |programa.

-Ventaja: Más eficiente                                             |-Desventaja: Menos eficiente 


¿En qué casos se debe usar cada una?
Uso la memoria dinámica cuando no se de antemano cuánta memoria voy a utilizar
