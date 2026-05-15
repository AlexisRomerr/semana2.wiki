for numero in range(1, 51):
    if numero == 42:
        print("Amenaza detectada en registro 42. Proceso detenido.")
        break

    elif numero % 3 == 0:
        continue

    else:
        print(f"Procesando registro ID: {numero}")

Se usa el "for numero in range(1,51)", para que el programa recorra los numeros del 1 al 50, en caso de que el numero sea 42, se cierra el bucle utilizando el break, en caso que sea multiplo de 3 (se sabe si ese numero al dividirlo entre 3 da 0), entonces se da la indicacion de seguir el bucle con el continue
y ya en cualquier otro caso, se imprime el mensaje "Procesando registro ID: {numero}" usando un f-string para mostrar el valor actual. 