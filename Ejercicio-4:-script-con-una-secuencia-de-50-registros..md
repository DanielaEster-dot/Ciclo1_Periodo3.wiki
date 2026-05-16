for registro in range(1, 51):

    if registro == 42: **El sistema se cierra de manera abrupta al llegar al 41 debido a la emergencia del 42 que se colocó.**
        print("Brecha de seguridad detectada.")
        break

    if registro % 3 == 0: **El símbolo % revisa si el número es divisible entre "3" la orden continúa ignorándolos y sin mostrarlos, para saltar al siguiente número.**
        continue
    print(f"Procesando registro ID: {registro}")