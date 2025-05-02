5. Casos de Uso Funcionales del Sistema

Esta sección describe los principales casos de uso del sistema, detallando su propósito, actores involucrados, flujos básicos y alternativas.
Los casos de uso están organizados por tipo de usuario.

🧑‍⚕️ Casos de Uso - Paciente
Caso de uso: Registro de paciente

Actor: Paciente
Descripción: El paciente se registra en la plataforma ingresando sus datos personales y de contacto.
Flujo básico:
  1. El paciente accede al formulario de registro.
  2. Ingresa nombre, documento, contacto, fecha de nacimiento, etc.
  3. El sistema valida los datos y crea el usuario con rol "paciente".
  4. Se envía confirmación.

Caso de uso: Reservar cita médica

Actor: Paciente
Descripción: El paciente reserva una cita médica seleccionando sede, especialidad, modalidad y motivo.
Flujo básico:
  1. El paciente accede a la sección de citas.
  2. Selecciona modalidad (presencial/remota), especialidad y motivo.
  3. El sistema muestra disponibilidad por profesional y sede.
  4. El paciente elige horario y confirma.
  5. El sistema registra la cita.

Caso de uso: Ver historial médico

Actor: Paciente
Descripción: El paciente consulta el historial médico con diagnósticos y prescripciones pasadas.
Flujo básico:
  1. Accede a la sección "Mi Historial".
  2. El sistema muestra registros organizados por cita.

🩺 Casos de Uso - Profesional de la salud
Caso de uso: Atender paciente

Actor: Profesional de la salud
Descripción: El profesional accede a la información del paciente durante la cita y registra observaciones.
Flujo básico:
  1. Accede al calendario de citas.
  2. Selecciona una cita.
  3. Visualiza historial clínico del paciente.
  4. Registra observaciones, diagnósticos, exámenes.
  5. Opcionalmente genera una prescripción.

Caso de uso: Emitir prescripción

Actor: Profesional de la salud
Descripción: Al finalizar una cita, se emite una receta médica digital.
Flujo básico:
  1. Ingresa indicaciones.
  2. El sistema guarda la prescripción.
  3. Se asocia a la cita.

👩‍💼 Casos de Uso - Personal Administrativo
Caso de uso: Gestionar usuarios

Actor: Administrativo
Descripción: El personal administrativo puede crear, modificar o desactivar usuarios.
Flujo básico:
  1. Accede al panel de gestión.
  2. Lista usuarios y roles.
  3. Edita información o asigna permisos.

Caso de uso: Configurar horarios y sedes

Actor: Administrativo
Descripción: El administrador configura disponibilidad de consultorios y profesionales.
Flujo básico:
  1. Accede al módulo de configuración.
  2. Define horarios, consultorios y disponibilidad.
  3. El sistema actualiza la agenda global.

