# Diagrama de clases
![Diagrama -CJava (1)](https://github.com/asdruds/Evidencia_CJava/assets/125107126/5257b7fa-659f-4257-9e55-2e3e2757ed95)

###  La clase Usuario 
tiene los siguientes atributos:

> * usuario: una variable de tipo String que representa el nombre de usuario.
> * contraseña: una variable de tipo String que almacena la contraseña del usuario.
> * RegistroUsuario: un HashMap que guarda los pares de usuario y contraseña.

tiene los siguientes métodos:

> * registrarUsuario(): un método para registrar un nuevo usuario.
> * verificar(String, password): boolean: verifica si un usuario y una contraseña coinciden con los registros.
> * iniciar_sesion(): un método para iniciar sesión con un usuario y una contraseña.

### La clase Doctor
tiene los siguientes atributos:

> * id_doctor (privado): un entero que representa el ID del doctor.
> * nombreDoctor (público): una cadena que representa el nombre del doctor.
> * especialidad (público): una cadena que representa la especialidad del doctor.
> * num_telefónico (privado): una cadena que representa el número telefónico del doctor.

métodos:
> * getID() que devuelve el ID del doctor
> * getNUm() que devuelve el numero telefónico

### La clase Paciente
tiene los siguientes atributos:

> * id_paciente (privado): un entero que representa el ID del doctor.
> * nombrePaciente (público): una cadena que representa el nombre del paciente.
> * edad(privado): una cadena que representa la edad del paciente.
> * num_telefónico (privado): una cadena que representa el número telefónico del paciente.

métodos:
> * getID() que devuelve el ID del paciente
> * getNUm() que devuelve el numero telefónico
> * getNUm() que devuelve la edad

### La clase RegistroDoctor y RegistroPaciente

Tienen de atributos

> * id (privado): un entero que representa el id de cada Doctor y cada paciente
> * List (privado): una lista que almacenara todos los objetos de las respectivas clases

Y de métodos

> * Registrar(): registra un Doctor/Paciente y los agrega a la lista
> * get(): Regresa una lista con las pacientes o doctores registrados
> * mostrarLista(): Muestra una lista de los pacientes/doctores junto a un número que sirve de posición

### La clase Cita

Tiene de atributos

> * paciente: una variable de tipo Paciente que representa al paciente de la cita.
> * doctor: una variable de tipo Doctor que representa al doctor de la cita.
> * citas: una lista de objetos Cita que almacena todas las citas creadas.
> * idC: un entero que representa el identificador único de la cita.
> * fecha: una cadena de texto que representa la fecha de la cita.
> * hora: una cadena de texto que representa la hora de la cita.
> * motivo: una cadena de texto que describe el motivo de la cita.

y de métodos

> * crearCita(doctor: Doctor, paciente: Paciente): Cita: un método para crear una nueva cita solicitando los datos al usuario y verificando si ya existe una cita.
> * verificarCitaExistente(doctor: Doctor, fecha: String, hora: String): boolean: un método para verificar si ya existe una cita para un doctor en una fecha y hora específica.

### La clase Menú

No tiene atributos y su unico método:

> * MostraMenu(): Se encarga de mostrar el menú con todas las opciones disponibles del sistema