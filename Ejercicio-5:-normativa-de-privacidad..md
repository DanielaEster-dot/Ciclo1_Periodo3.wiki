nombre_completo = input("Ingrese su nombre completo (Nombre y Apellido): ")

lista_nombres = nombre_completo.split()**El comando "split" actúa como una tijera y corta el texto que se ingrese en cada espacio en blanco y lo convierte en una lista de palabras separadas.**

lista_invertida = lista_nombres[::-1]** El truco de "lista_nombres[::-1]"  indica que recorra la lista de atrás hacía adelante y así cambia el orden por completo y los apellidos pasan al inicio y el nombre al final.**
print("\n---Iniciando transformación de privacidad---\n")

for palabra in lista_invertida:
    letras_modificadas = []
    for letra in palabra:
        letras_modificadas.append(letra)
    palabra_formateada = ".".join(letras_modificadas)**Al final de cada palabra este comando toma todas las letras individuales que se guardaron antes y las vuelve a unir en una sola palabra pero incluyendo un "." en medio de cada palabra.**
    print(palabra_formateada)