# Securesys

Sistema de gestión de personal y equipos de seguridad.

---

## 📋 Descripción

**Securesys** es una plataforma diseñada para administrar el personal de seguridad y los equipos de trabajo asociados. Permite registrar actividades del personal, gestionar la disponibilidad de equipos y coordinar el mantenimiento técnico.

---

## 👥 Actores del sistema

| Actor | Rol |
|-------|-----|
| **Personal 1** | Personal operativo con acceso a gestión de personal y equipos |
| **Personal 2** | Personal operativo con permisos extendidos sobre cobertura y evaluaciones |
| **Evaluador** | Responsable de evaluar el desempeño del personal |
| **Técnico** | Encargado del mantenimiento y gestión de equipos |

---

## 📦 Módulos

### 🗂️ Gestión de Personal

Funcionalidades relacionadas con la administración del recurso humano:

- **Asignar equipo de trabajo** – Vincula a cada empleado con su equipo de trabajo correspondiente.
- **Registrar Horas trabajadas** – Lleva el control de las horas laboradas por cada miembro del personal.
- **Asistencia y cobertura** – Gestiona la asistencia diaria y la cobertura de turnos.
- **Evaluador personal** – Permite realizar evaluaciones de desempeño al personal.

### ⚙️ Gestión de Equipos

Funcionalidades relacionadas con los equipos y dispositivos de seguridad:

- **Conductor habitual** – Registra y gestiona al conductor habitual asignado a cada equipo o vehículo.
- **Disponibilidad equipo de trabajo** – Consulta y actualiza el estado de disponibilidad de los equipos.
- **Dispositivos de seguridad** – Administra los dispositivos de seguridad asociados a cada equipo.
- **Mantenimiento general programado** – Programa y registra los mantenimientos preventivos y correctivos de los equipos.

---

## 🔗 Relaciones entre casos de uso

```
Personal 1  ──►  Asignar equipo de trabajo
            ──►  Registrar Horas trabajadas
            ──►  Conductor habitual
            ──►  Disponibilidad equipo de trabajo

Personal 2  ──►  Asistencia y cobertura
            ──►  Evaluador personal
            ──►  Dispositivos de seguridad

Evaluador   ──►  Evaluador personal

Técnico     ──►  Mantenimiento general programado
```

---

## 🚀 Instalación y uso

> ⚠️ Esta sección debe completarse con los detalles técnicos del proyecto (stack, dependencias, comandos de instalación).

```bash
# Clonar el repositorio
git clone https://github.com/tu-usuario/securesys.git

# Instalar dependencias
cd securesys
npm install

# Ejecutar en desarrollo
npm run dev
```

---

## 📁 Estructura del proyecto

```
securesys/
├── src/
│   ├── modules/
│   │   ├── personal/        # Gestión de Personal
│   │   └── equipos/         # Gestión de Equipos
│   ├── actors/              # Definición de roles y actores
│   └── main.js
├── docs/
│   └── diagrama-casos-uso.png
├── README.md
└── package.json
```

---

## 📄 Licencia

Este proyecto está bajo la licencia MIT. Consulta el archivo `LICENSE` para más información.

---

## ✍️ Autor

- Santiago Alzate Perez
