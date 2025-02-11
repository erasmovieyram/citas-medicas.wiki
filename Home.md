Welcome to the citas-medicas wiki!

**Acerca de:**
Sistema para gestionar citas médicas
Este proyecto es un sistema de gestión de citas médicas desarrollado en Java. Permite registrar doctores, pacientes y citas médicas, así como asociar cada cita con un doctor y un paciente específico. Además, incluye un control de acceso mediante administradores para garantizar la seguridad del sistema.

El sistema está diseñado para ser portable y fácil de usar, con persistencia de datos en archivos de texto (doctores.txt, pacientes.txt, citas.txt) para almacenar la información de manera permanente. 

**Diagrama de flujo del sistema:**

+-------------------+       +-------------------+       +-------------------+
|                   |       |                   |       |                   |
|   Registrar       | ----> |   Crear Cita      | ----> |   Asociar Cita    |
|   Doctor/Paciente |       |                   |       |   con Doctor y    |
|                   |       |                   |       |   Paciente        |
+-------------------+       +-------------------+       +-------------------+
          ^                           ^                           ^
          |                           |                           |
          v                           v                           v
+---------------------------------------------------------------+
|                                                               |
|                      Base de Datos (Archivos)                 |
|  - doctores.txt                                                |
|  - pacientes.txt                                               |
|  - citas.txt                                                   |
+---------------------------------------------------------------+


**Descripción de las clases:**


**Doctor:**
Propósito: Maneja los datos de los doctores.
Atributos:
id: Identificador único del doctor.
nombreCompleto: Nombre completo del doctor.
especialidad: Especialidad médica del doctor.
Métodos:
Constructor: Inicializa los atributos del doctor.
toString(): Devuelve una representación legible del objeto.

**Paciente:**
Propósito: Maneja los datos de los pacientes.
Atributos:
id: Identificador único del paciente.
nombreCompleto: Nombre completo del paciente.
Métodos:
Constructor: Inicializa los atributos del paciente.
toString(): Devuelve una representación legible del objeto.

**Cita:**
Propósito: Maneja las citas médicas.
Atributos:
id: Identificador único de la cita.
fechaHora: Fecha y hora de la cita.
motivo: Motivo de la cita.
idDoctor: Identificador del doctor asociado.
idPaciente: Identificador del paciente asociado.
Métodos:
Constructor: Inicializa los atributos de la cita.
toString(): Devuelve una representación legible del objeto.

**Admin:**
Propósito: Controla el acceso al sistema mediante credenciales.
Atributos:
usuario: Nombre de usuario del administrador.
contrasena: Contraseña del administrador.
Métodos:
iniciarSesion(String usuario, String contrasena): Verifica si las credenciales son correctas.

**FileManager:**
Propósito: Maneja la lectura y escritura de archivos para persistir los datos.
Métodos:
guardarDatos(String archivo, List<?> datos): Guarda los datos en un archivo.
cargarDatos(String archivo): Carga los datos desde un archivo.
validarArchivos(): Verifica si los archivos existen y los crea si no.


