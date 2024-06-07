### Wiki de GitHub

La Wiki del repositorio debe contener las siguientes secciones:

#### Acerca de

```markdown
## Acerca de

El Sistema de Administración de Citas Médicas es una aplicación diseñada para gestionar doctores, pacientes y citas en un consultorio médico. Solo los administradores autorizados pueden acceder y utilizar el sistema.

## Proyecto

### Diagrama de Flujo

![docs flow](https://github.com/omar201182/TecmiDoc/assets/77457751/8c691001-089d-45a2-86e1-b3642ff851e6)


### Descripción de Clases

#### Clase `Administrador`

- **Propósito**: Manejar la autenticación de administradores.
- **Métodos**:
  - `static boolean autenticar(String id, String password)`: Verifica las credenciales del administrador.

#### Clase `Doctor`

- **Propósito**: Representar a un doctor.
- **Atributos**:
  - `int id`: Identificador único del doctor.
  - `String nombreCompleto`: Nombre completo del doctor.
  - `String especialidad`: Especialidad del doctor.
- **Métodos**:
  - `Doctor(String nombreCompleto, String especialidad)`: Constructor de la clase.
  - `int getId()`: Retorna el identificador del doctor.
  - `String getNombreCompleto()`: Retorna el nombre completo del doctor.
  - `String getEspecialidad()`: Retorna la especialidad del doctor.

#### Clase `Paciente`

- **Propósito**: Representar a un paciente.
- **Atributos**:
  - `int id`: Identificador único del paciente.
  - `String nombreCompleto`: Nombre completo del paciente.
- **Métodos**:
  - `Paciente(String nombreCompleto)`: Constructor de la clase.
  - `int getId()`: Retorna el identificador del paciente.
  - `String getNombreCompleto()`: Retorna el nombre completo del paciente.

#### Clase `Cita`

- **Propósito**: Representar una cita médica.
- **Atributos**:
  - `int id`: Identificador único de la cita.
  - `Date fechaHora`: Fecha y hora de la cita.
  - `String motivo`: Motivo de la cita.
  - `Doctor doctor`: Doctor asignado a la cita.
  - `Paciente paciente`: Paciente asignado a la cita.
- **Métodos**:
  - `Cita(Date fechaHora, String motivo, Doctor doctor, Paciente paciente)`: Constructor de la clase.
  - `int getId()`: Retorna el identificador de la cita.
  - `Date getFechaHora()`: Retorna la fecha y hora de la cita.
  - `String getMotivo()`: Retorna el motivo de la cita.
  - `Doctor getDoctor()`: Retorna el doctor asignado a la cita.
  - `Paciente getPaciente()`: Retorna el paciente asignado a la cita.

#### Clase `SistemaCitas`

- **Propósito**: Manejar la lógica del sistema de citas.
- **Métodos**:
  - `void ejecutar()`: Ejecuta el programa.
  - `boolean autenticarAdministrador()`: Autentica al administrador.
  - `void mostrarMenu()`: Muestra el menú principal.
  - `void darAltaDoctor()`: Registra un nuevo doctor.
  - `void darAltaPaciente()`: Registra un nuevo paciente.
  - `void crearCita()`: Crea una nueva cita.
  - `Date convertirFecha(String fechaHoraStr)`: Convierte una cadena de texto a una fecha.
  - `void mostrarCitas()`: Muestra todas las citas registradas.

