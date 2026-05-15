Ejercicio 3 del parcial 3:

i = 0
lecturas = []

while i < 5:
    temperaturas = int(input("Ingrese lecturas de temperatura: "))
    lecturas.append(temperaturas)
    i += 1

for temp in lecturas:
    match temp:
        case 0:
            print("Alerta: Punto de Congelación")
        case 100:
            print("Alerta: Punto de Ebullición")
        case _:
            estado = "Estado: Estable" if 10 <= temp <= 30 else "Estado: Critico"
            print(estado)

Usamos un while para poder hacer un bucle hasta que el contador "i" que tenemos llegue a 5

Acá principalmente se usa un array, que se va llenando mediante el .append() cuando el usuario ingresa algo, y luego se le suma 1 al contador 

Luego se usa un for para recorrer la lista y se aplica la estructura de un "match case", que dependiendo de los valores que se ingrese, se enviara a tal caso y eso generara una acción en especifico

Y luego también usamos el operador Ternario para decidir el estado según la temperatura: si está entre 10 y 30 se muestra "Estado: Estable", y si no, "Estado: Crítico". Es práctico porque hace el código más corto y fácil de leer.