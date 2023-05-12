Doctor:

Propósito: Representar a un doctor en el consultorio clínico. Descripción: Almacena la información del doctor, como su nombre, número, especialidad, horario y ubicación en el consultorio. También mantiene una lista de pacientes asignados al doctor. Variables:

id: Identificador único del doctor. nombre: Nombre del doctor. numero: Número de contacto del doctor. especialidad: Especialidad del doctor. horario: Horario de trabajo del doctor. ubicacion: Ubicación del consultorio del doctor en la torre médica. pacientes: Lista de pacientes asignados al doctor. Métodos:

getId(): Devuelve el ID del doctor. getNombre(): Devuelve el nombre del doctor. getNumero(): Devuelve el número de contacto del doctor. getEspecialidad(): Devuelve la especialidad del doctor. getHorario(): Devuelve el horario de trabajo del doctor. getUbicacion(): Devuelve la ubicación del consultorio del doctor. agregarPaciente(Paciente paciente): Agrega un paciente a la lista de pacientes asignados al doctor. Otros métodos de acceso y manipulación de las variables de instancia. Paciente:

Propósito: Representar a un paciente en el consultorio clínico. Descripción: Almacena la información del paciente, como su nombre, el doctor al que desea ir, número de contacto, fecha de nacimiento, peso, estatura y sexo. Cada paciente tiene un ID único generado automáticamente. Variables:

id: Identificador único del paciente. nombre: Nombre del paciente. doctorAsignado: Doctor al que el paciente desea ir. numero: Número de contacto del paciente. fechaNacimiento: Fecha de nacimiento del paciente. peso: Peso del paciente. estatura: Estatura del paciente. sexo: Sexo del paciente. Métodos:

getId(): Devuelve el ID del paciente. getNombre(): Devuelve el nombre del paciente. getDoctorAsignado(): Devuelve el doctor asignado al paciente. getNumero(): Devuelve el número de contacto del paciente. getFechaNacimiento(): Devuelve la fecha de nacimiento del paciente. getPeso(): Devuelve el peso del paciente. getEstatura(): Devuelve la estatura del paciente. getSexo(): Devuelve el sexo del paciente. Otros métodos de acceso y manipulación de las variables de instancia. Cita:

Propósito: Representar una cita médica en el consultorio clínico. Descripción: Almacena la información de la cita, como la fecha, hora, paciente, ubicación y doctor asociado. Variables:

fecha: Fecha de la cita. hora: Hora de la cita. paciente: Paciente asociado a la cita. ubicacion: Ubicación de la cita. doctor: Doctor asociado a la cita. Métodos:

getFecha(): Devuelve la fecha de la cita. getHora(): Devuelve la hora de la cita. getPaciente(): Devuelve el paciente asocido a la cita.

getUbicacion(): Devuelve la ubicación de la cita. getDoctor(): Devuelve el doctor asociado a la cita. Otros métodos de acceso y manipulación de las variables de instancia. Administrador:

Propósito: Representar un administrador del sistema de citas. Descripción: Almacena la información del administrador, como el nombre de usuario y la contraseña. Variables:

nombreUsuario: Nombre de usuario del administrador. contrasena: Contraseña del administrador. Métodos:

getNombreUsuario(): Devuelve el nombre de usuario del administrador. getContrasena(): Devuelve la contraseña del administrador. Consultorio:

Propósito: Gestiona el consultorio clínico y sus operaciones. Descripción: Contiene listas de doctores, pacientes y citas. Permite agregar doctores, pacientes y citas, y proporciona métodos para mostrar listas de doctores y pacientes. Variables:

doctores: Lista de doctores en el consultorio. pacientes: Lista de pacientes en el consultorio. citas: Lista de citas programadas en el consultorio. Métodos:

agregarDoctor(Doctor doctor): Agrega un doctor a la lista de doctores del consultorio. agregarPaciente(Paciente paciente): Agrega un paciente a la lista de pacientes del consultorio. agendarCita(Cita cita): Agrega una cita a la lista de citas del consultorio. mostrarListaDoctores(): Muestra la lista de doctores del consultorio. mostrarListaPacientes(): Muestra la lista de pacientes del consultorio. Otros métodos para realizar operaciones relacionadas con doctores, pacientes y citas. Main:

Propósito: Clase principal del programa. Descripción: Contiene el punto de entrada del programa. Gestiona la interacción con el usuario, incluyendo la autenticación del administrador y la presentación de las opciones del menú. Métodos:

main(String[] args): Punto de entrada del programa. Métodos para la interacción con el usuario, como la autenticación del administrador y la presentación de opciones del menú. Estas clases interactúan entre sí para proporcionar un sistema de administración de citas funcional para el consultorio clínico. Cada clase tiene su propósito específico y métodos para realizar operaciones relacionadas con ese propósito.


