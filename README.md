# programa-python-fase5
Codigo de programacion que resuelve el ejercicio 1 de la fase 5.

#GERMAN DAVID ESTUPIÑAN PINZON
#INGENIERIA ELECTRÓNICA
#213022B_965
#FASE 5

#MATRIZ DE DATOS: [ID Cliente, Duracion (segundos), Eventos CLics]

sesiones = [
    ["C001", 250, 12],
    ["C002", 45, 2],
    ["C003", 120, 5],
    ["C004", 300, 10],
    ["C005", 80, 1]
]

#FUNCION PARA CLASIFICAR EL COMPROMISO

def clasificar_compromiso(duracion, clics):
    if duracion > 180 and clics > 8:
        return "Alto"
    elif duracion < 60 or clics < 3:
        return "Bajo"
    else:
        return "Medio"

#GENERACION DEL INFORME
print("INFORME DE COMPROMISO DE SESIONES")
print("-" * 40)

for sesion in sesiones:
    id_cliente = sesion[0]
    duracion = sesion[1]
    clics = sesion[2]

    clasificacion = clasificar_compromiso(duracion, clics)

    print(f"Cliente: {id_cliente} - Compromiso: {clasificacion}")
