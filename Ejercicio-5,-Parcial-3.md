nombre_user = input("Ingrese su nombre completo: ")

nombre_lista_invertido = nombre_user.split()[::-1]

for palabra in nombre_lista_invertido:
    salida = ""
    for letra in palabra:
        salida += letra + "."
    print(salida[:-1])


Se usa el .split() para dividir el texto en una linea de palabras y el [::-1] para invertir la lista y que salga primero el apellido, los dos puntos : indican que se toma toda la secuencia y el -1 indica que se recorre de atras para adelante

luego en el bucle for anidado, el primero recorre cada palabra de la lista invertida del nombre, y dentro de él hay otro for que recorre cada letra de esa palabra. El bucle interno va construyendo una cadena agregando cada letra seguida de un punto, mientras que el bucle externo se encarga de repetir ese proceso para todas las palabras. Luego el print(salida[:-1]) sirve para quitar el último punto y que la salida quede limpia.