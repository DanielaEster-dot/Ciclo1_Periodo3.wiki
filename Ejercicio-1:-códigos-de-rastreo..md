Welcome to the Ciclo1_Periodo3 wiki!

codigo = input("Ingrese la etiqueta de rastreo: ")

if codigo == "" or codigo is None:
    print("Error: La etiqueta de rastreo no puede estar vacía.")
else:
    categoria = codigo[5:-3] **Esta línea del código indica que al inicio del texto se eliminarán 5 caracteres del texto y eliminará 3 caracteres al final del texto. El negativo indica que recortará desde el final hacía atrás.**
    print("La categoría de la etiqueta de rastreo es:", categoria)

    ruta = "Ruta Local" if categoria.endswith("SV") else "Ruta Internacional" **Acá se revisa si la categoría termina en "SV". Si es así colocá "Ruta Local" y si no es así y termina en otras letras está inmediatamente coloca "Ruta Internacional"**
    print("La ruta de la etiqueta de rastreo es:", ruta)