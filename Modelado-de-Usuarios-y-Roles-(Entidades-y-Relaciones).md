3. Modelado de Usuarios y Roles (Entidades y Relaciones)

El sistema distingue tres tipos principales de usuarios: pacientes, profesionales de la salud y personal administrativo.
Cada uno tiene diferentes permisos, vistas y operaciones habilitadas. A continuación se describe el modelo de entidades
y las relaciones relevantes entre ellas.

👥 Entidades Principales
1. Usuario (base)

- id: string (UUID)
- nombre_completo: string
- documento_identidad: string
- fecha_nacimiento: Date
- correo_electronico: string
- telefono: string
- direccion: string
- rol: enum ('paciente', 'profesional', 'administrativo')
- contraseña: string (encriptada)
- fecha_registro: DateTime

2. Paciente (extiende Usuario)

- cobertura_salud: string
- historial_medico: Relación 1:N con Historial

3. Profesional (extiende Usuario)

- especialidad: string
- licencia_medica: string
- horario_atencion: string
- consultorios_asignados: Relación N:M con Consultorio
- citas: Relación 1:N con Cita

4. Administrativo (extiende Usuario)

- permisos: lista de acciones permitidas

🏥 Entidades Complementarias
5. Cita

- id: string
- paciente_id: FK -> Paciente
- profesional_id: FK -> Profesional
- sede_id: FK -> Sede
- modalidad: enum('presencial', 'remota')
- motivo: string
- fecha_hora: DateTime
- estado: enum('programada', 'completada', 'cancelada')
- prescripcion: FK -> Prescripcion (opcional)

6. Historial Clínico

- id: string
- paciente_id: FK -> Paciente
- citas: Relación 1:N con Cita
- diagnósticos, exámenes, observaciones, tratamientos: texto

7. Prescripción

- id: string
- profesional_id: FK -> Profesional
- cita_id: FK -> Cita
- fecha: DateTime
- indicaciones: texto
- validación_digital: boolean

8. Sede Médica

- id: string
- nombre: string
- dirección: string
- consultorios: Relación 1:N con Consultorio

9. Consultorio

- id: string
- nombre: string
- sede_id: FK -> Sede
- profesionales: Relación N:M con Profesional

🔗 Relaciones Destacadas

- Un Usuario puede ser Paciente, Profesional o Administrativo (herencia lógica).
- Un Profesional puede atender en múltiples consultorios y sedes.
- Un Paciente puede tener múltiples Citas y un Historial clínico asociado.
- Cada Cita se relaciona con una Prescripción emitida por el Profesional.
- Las Consultas remotas deben estar asociadas a registros de consentimiento e identidad.

