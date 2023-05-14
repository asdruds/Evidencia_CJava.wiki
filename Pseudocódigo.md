# Pseudocódigo

### ( No se porque se ve así el pseudocódigo ) 

Inicio

usuarios = { } 
id_user_cont = 0
paciente_cont, doctor_cont, cita_cont = 0

Escribir “a) Registrarse o b) Iniciar sesión”
Leer opcion 

Si opcion != “a” && opcion != “b”

     Mientras opcion != “a” && opcion != “b”

        Escribir “Opción no válida, vuelva a ingresar”
        Leer opcion 

     Fin mientras

Fin si

Si opcion == “a”

    Escribir “Crea tu usuario”
    Leer user
    Escribir “Crea tu contraseña”
    Leer psswrd 
    Si Longitud de psswrd < 8
        Escribir "La contraseña debe ser de más de 8 caractéres"
        Leer psswrd
    Id_user_cont += 1
    info_usuario = (user, psswrd, Id_user_cont)
    usuarios[Id_user_cont] = info_usuario 
    Escribir “Registro exitoso”

Fin si

Si opcion == “b” 

    Escribir “Ingresa tu usuario”
    Leer usuario
    Escribir “Ingresa tu contraseña”
    Leer contraseña
    num_intentos = 0
    Mientras num_intentos < 3

        Si usuario not in usuarios or usuarios[usuario][1] != contraseña

            num_intentos += 1
            Si num_intentos < 3

                Escribir “Datos incorrectos. Inténtalo de nuevo”
                Escribir “Ingresa tu usuario”
                Leer usuario
                Escribir “Ingresa tu contraseña”
                Leer contraseña

            Sino

                Escribir “Intentos permitidos alcanzados. Inténtalo más tarde.”

            Fin si

        Sino

            Escribir “Bienvenido”

        Fin si
    Fin mientras
Fin si

Escribir “a) Dar de alta paciente
          b) Dar de alta doctor
          c) Crear cita 
          d) Generar Archivo
          e) Salir"

Leer respuesta

mientras respuesta != "a" y respuesta != "b" y respuesta != "c" y respuesta != "d"
    Escribir “a) Dar de alta paciente
              b) Dar de alta doctor
              c) Crear cita 
              d) Generar Archivo
              e) Salir"

    Leer respuesta

    Si respuesta != "a" y respuesta != "b" y respuesta != "c" y respuesta != "d" entonces
        Escribir "Opción no válida"

    fin si

fin mientras != "e"

    Mientras respuesta 

    Si respuesta == “a”
        Escribir “Ingresa nombre de paciente”
        Leer nombre
        Escribir “Ingresa apellido de paciente”
        Leer apellido
        Escribir “Ingresa la edad de paciente”
        Leer edad
        Escribir “Ingresa número de contacto de paciente”
        Leer num_telefónico
        paciente_cont += 1
        Escribir “Se registró al paciente con éxito”
    Fin Si

    Si respuesta == “b”
        Escribir “Ingresa nombre del doctor”
        Leer nombre
        Escribir “Ingresa apellido del doctor”
        Leer apellido
        Escribir “Ingresa la especialidad del doctor”
        Leer especilidad
        Escribir “Ingresa número telefónico del doctor”
        Leer num_telefónico
        Doctor_cont += 1
        Escribir “Se registró el doctor con éxito”
    Fin Si

    Si respuesta == “c”
       
        Mostrar lista de pacientes
        Escribir "Seleccione el Paciente"
        Mostrar lista de doctores
        Escribir "Seleccione el Doctor"
        Escribir "Ingrese el dia DD:"
        Leer dia
        Escribir "Ingrese el mes MM:"
        Leer mes
        Escribir "Ingrese el Año AAAA:"
        Leer Año
        Escribir "Ingrese la hora de la cita (HH:MM):"
        Leer hora
        Escribir "Ingrese el motivo de la cita:"
        Leer motivo
        
        Si la cita con El doctor y la fecha y la hora no están ya en la lista de citas entonces 
            cita_cont += 1
            Escribir “Cita creada con éxito”
        Fin Si
    Fin Si

    Si respuesta == “e”
       
        Acceder a lista de Pacientes
        Escribir en documento linea por linea
        Escribir "El archivo de pacientes ha sido generado"

        Acceder a lista de Doctores
        Escribir en documento linea por linea
        Escribir "El archivo de doctores ha sido generado"
    
    Fin Si

Fin mientras

Si respuesta == “e”

    Escribir “Hasta luego :)”

Fin Si

Terminar
