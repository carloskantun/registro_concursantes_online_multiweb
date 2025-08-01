# Documentación interna: Agentes y Administradores

## 👤 Roles del sistema

### Participante
- Accede vía registro con código físico
- Tiene un panel con barra de progreso
- Sube evidencias y consulta su horario
- Recibe correos automáticos

### Administrador
- Accede a `/admin`
- Crea concursos
- Genera códigos y exporta
- Administra avisos (puede enviar correo)
- Ve avance por participante
- Edita contenido visual del sitio
- Configura parámetros globales (logo, SMTP, colores)

## 🛠️ Consideraciones técnicas

- El sistema es modular y multiconcurso
- PHP 8 recomendado
- PHPMailer para emails si no se usa API externa
- Exportar CSV está optimizado para abrirse en Excel

## 📦 Reutilización del sistema

Para adaptarlo a otro evento o institución:
- Crear nuevo concurso desde `/admin/concursos`
- Cambiar el logo y textos desde el panel visual
- Cambiar dominio o importar base de datos en nuevo hosting
