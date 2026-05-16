lecturas = []

for i in range(5):
    temperatura = int (input(f"Ingrese la temperatura #{i+1}: "))
    lecturas.append(temperatura)

for temperatura in lecturas:
   match temperatura:**Es un emparejador de casos y depende de cada caso que se de nos dará una alerta para cada uno.**
       
       case 0:
              print("ALERTA:  PUNTO DE CONGELACIÓN")
       case 100:
              print("ALERTA:  PUNTO DE EBULLICIÓN")
       case _:
              estado = "Estado: Estable" if 0 <= temperatura <= 50 else "Estado: Crítico" **Esto índica que la temperatura entre 1 y 50 la temperatura será "estable" y si es mayor de 50 el estado es "crítico" de una manera más rápida.**
              print(estado)