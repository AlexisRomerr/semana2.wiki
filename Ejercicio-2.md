Ejercicio 2 del parcial 3:

from decimal import Decimal

total = Decimal("0")

while True:
    try:
        precios = Decimal(input("Ingrese el precio del producto. 0 para salir: "))
        if precios == 0:
            break
        total += precios

    except ValueError:
        print("Advertencia: Debe ingresar un numero válido")

    except:
        print("Entrada inválida")

print(f"Total acumulado: ${total}")


En la primera parte, e importa la clase Decimal del módulo decimal, esto permite manejar números con precisión exacta, evitando los errores de redondeo que ocurren con float.

Usamos el try para poner una parte del codigo en la cual podria haber una falla para prevenir, porque en vez de romperse se manda al apartado de except ValueError, que captura ese error específico y muestra un mensaje de advertencia, pero el programa sigue corriendo.
Y luego esta el otro except que atrapa cualquier otro error mas generico

Al final se usa el f-string, que es para mostrar variables dentro de un texto. Se escribe poniendo una f antes de las comillas y usando llaves {} para insertar el valor.

