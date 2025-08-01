# Sistema de Concursos "Valores Musicales Yucatán"

Sistema web para la gestión de eventos de concurso escolar y artístico con funcionalidades completas para organizadores, participantes y administradores.

## 📁 Estructura de carpetas

```plaintext
concursos/
├── admin/                      # Panel de administración
│   ├── concursos.php
│   ├── codigos.php
│   ├── participantes.php
│   ├── avisos.php
│   ├── evidencias.php
│   └── login.php
├── assets/                    # Recursos (CSS, JS, imágenes)
│   ├── css/
│   ├── js/
│   └── img/
├── includes/                  # Archivos PHP reutilizables (DB, auth, etc.)
│   ├── db.php
│   ├── functions.php
│   ├── auth.php
│   └── config.php
├── panel/                     # Panel del participante
│   ├── index.php
│   ├── horario.php
│   ├── evidencias.php
│   └── avisos.php
├── registro.php               # Registro de participante
├── login.php                  # Inicio de sesión
├── activar.php                # Activación por código
├── contacto.php               # Página de contacto
├── faq.php                    # Preguntas frecuentes
├── index.php                  # Landing page
├── logout.php
├── README.md
├── README_DATABASE.md
└── AGENTES.md
```

## 💻 Tecnologías utilizadas

- PHP 8+
- MySQL
- Bootstrap 5 (AdminLTE opcional)
- PHPMailer / SendGrid API para correos
- Hosting compatible: HostGator Reseller u otros compartidos

## 🧩 Módulos principales

### Participantes:
- Registro con código físico
- Validación automática
- Confirmación por correo
- Panel con porcentaje de avance visual (barra de progreso)
- Subida de evidencias y consulta de horario
- Avisos desde admin

### Administrador:
- Generador de códigos (hexadecimal, exportar CSV)
- Envío de correos masivos con avisos
- Editor de horarios
- Control de avance por participante
- Activar/desactivar concursos (multiconcurso)

### Concursos:
- Soporte para múltiples concursos
- Cambio de concurso principal
- Creación y edición desde el panel

### Configuración del sistema (Admin):
- Carga de logo institucional
- Nombre del concurso activo
- Configuración de servidor de correos (SMTP)
- Colores y diseño del sitio
- Tamaño máximo de archivos
