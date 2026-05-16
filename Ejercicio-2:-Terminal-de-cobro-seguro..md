from decimal import Decimal

total = Decimal("0")

while True:
    try: **Este comando evita que si el usuario ingresa algún dato fuera del rango numérico inmediatamente salta a "except ValueError"**
        precio = Decimal(input("Ingrese un número u oprime '0' para terminar: "))
        if precio == 0:
            break
        total += precio

    except ValueError: **Cuando el usuario ingresa mal un dato este simplemente presenta un mensaje para que vuelva a intentarlo sin que el programa se cierre**
        print("Error: Por favor, ingrese un número o '0' para terminar.")
    except:**Si el usuario desea cerrar el programa a la fuerza y presiona la clave o dato que se le indica para ello, simplemente cierra la sesión y tira un pequeño mensaje sin lanzar múltiples líneas de código**
        print("\nPrograma interrumpido por el usuario.")
print(f"El total acumulado es: ${total}")