## Guías

### Configuración

### Pasos para la Instalación

1. **Clonar el repositorio**:
    ```sh
    git clone https://github.com/omar201182/TecmiDoc.git
    cd Docs
    ```

2. **Cambiar al branch `develop`**:
    ```sh
    git checkout develop
    ```
### Configuración

El proyecto incluye un archivo `.gitignore` para excluir archivos de la carpeta `db`, donde se almacenarán los datos de doctores, pacientes y citas. Asegúrese de que esta carpeta exista en el directorio raíz del proyecto antes de ejecutar el programa.

## Uso del Programa
El programa permite:

    Dar de alta doctores.
    Dar de alta pacientes.
    Crear citas.
    Relacionar citas con doctores y pacientes.
    Control de acceso mediante administradores.
### Ejecución del Programa

Para ejecutar el programa, utilice el siguiente comando desde el directorio del proyecto:


java -jar Doctors_jar/Doctors.jar