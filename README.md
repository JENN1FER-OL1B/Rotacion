import numpy as np


def rot_x(x, y, z, angulo):
    '''
    Rota un vector 3D alrededor del eje x.

    Parameters:
        x: coordenada en el eje X del vector.
        y: coordenada en el eje Y del vector.
        z: coordenada en el eje Z del vector.
        angulo: ángulo de rotación en grados.

        Theta = Convertir grados a radianes usando np.radians. Lo mismo que angulo * np.pi / 180

    Returns:
        R @ p: vector rotado como array de 3 elementos.
    '''
    theta = np.radians(angulo)
    R = np.array([
        [1, 0, 0],
        [0, np.cos(theta), -np.sin(theta)],
        [0, np.sin(theta),  np.cos(theta)]
    ])
    p = np.array([x, y, z])
    return R @ p

def rot_y(x, y, z, angulo):
    '''
    Rota un vector 3D alrededor del eje y.

    Parameters:
        x: coordenada en el eje X del vector.
        y: coordenada en el eje Y del vector.
        z: coordenada en el eje Z del vector.
        angulo: ángulo de rotación en grados.

        Theta = Convertir grados a radianes usando np.radians. Lo mismo que angulo * np.pi / 180

    Returns:
        R @ p: vector rotado como array de 3 elementos.

    '''
    theta = np.radians(angulo)
    R = np.array([
        [np.cos(theta), 0, np.sin(theta)],
        [0, 1, 0],
        [-np.sin(theta), 0, np.cos(theta)]
    ])
    p = np.array([x, y, z])
    return R @ p

def rot_z(x, y, z, angulo):
    '''
   Rota un vector 3D alrededor del eje z.

   Parameters:
        x: coordenada en el eje X del vector.
        y: coordenada en el eje Y del vector.
        z: coordenada en el eje Z del vector.
        angulo: ángulo de rotación en grados.
        
        Theta = Convertir grados a radianes usando np.radians. Lo mismo que angulo * np.pi / 180

    Returns:
        R @ p: vector rotado como array de 3 elementos.

         
    '''
    theta = np.radians(angulo)
    R = np.array([
        [np.cos(theta), -np.sin(theta), 0],
        [np.sin(theta),  np.cos(theta), 0],
        [0, 0, 1]
    ])
    p = np.array([x, y, z])
    return R @ p


def rotar(x, y, z, angulo, eje):
    '''
    Descripcion

    Parameters:
        x: coordenada en el eje X del vector.
        y: coordenada en el eje Y del vector.
        z: coordenada en el eje Z del vector.
        angulo: ángulo de rotación en grados.
        eje (string): eje de rotacion; puede tomar valor 'x', 'y' o 'z'.

    Returns:
        data_type: brief description
    '''
    eje = str(eje).lower()
    if eje == 'x':
        return rot_x(x, y, z, angulo)
    elif eje == 'y':
        return rot_y(x, y, z, angulo)
    elif eje == 'z':
        return rot_z(x, y, z, angulo)
    
    def main():
        '''
    Descripcion

    El usuario ingresa las coordenadas del vector, el ángulo de rotación y el eje de rotación.
    rotacion llama a la función rotar y muestra el vector rotado.
    '''
    try:
        x = float(input("Ingrese la cordinada x: "))
        y = float(input("Ingrese la cordinada y: "))
        z = float(input("Ingrese la cordinada z: "))
        angulo = float(input("Ingresa el ángulo de rotación en grados: "))
        eje = input("engrese el eje de la rotacion (x, y, o z): ")

        rotatado = rotar(x, y, z, angulo, eje)

        print("\nVector rotado:", rotatado)

    except ValueError as e:
        print("Error:", e)
main()
