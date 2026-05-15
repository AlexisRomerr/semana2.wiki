Ejercicio 1 del parcial 3 :)

etiqueta = input("Ingrese la etiqueta de rastreo: ")

if etiqueta == "" or etiqueta is None:
    print("Error. Programa finalizado")
else:
    categoria = etiqueta[5:-3]
    print("La categoria es:", categoria)

    ruta = "Ruta Local" if etiqueta.endswith("SV") else "Ruta Internacional"
    print("Ruta:", ruta)

usamos el Slicing para poder como partir la parte central del texto ingresado con el "etiqueta[5:-3]" significa que en el texto de etiqueta se partira desde el indice 5 hasta 3 caracteres del final 

en la penúltima línea se usa el operador Ternario que devuelve un valor en caso que sea falso o verdadero, ahorrando mas espacio asi en vez de hacer varias líneas de if, elif, etc.

pdt: Creo que lo hice mal porque ahi con el slicing solo funcionaria si la longitud es exacta :(