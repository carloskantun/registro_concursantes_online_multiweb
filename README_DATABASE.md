# Base de datos - Sistema de Concursos

Base de datos MySQL para gestionar múltiples concursos, códigos, usuarios, avisos y evidencias.

## 📁 Tablas principales

### `concursos`
- `id` (INT, PK)
- `nombre`
- `slug`
- `descripcion`
- `activo` (BOOLEAN)
- `fecha_inicio`, `fecha_fin`

### `codigos`
- `id` (INT, PK)
- `concurso_id` (FK)
- `codigo` (VARCHAR, único)
- `escuela`
- `precio`
- `usado` (BOOLEAN)
- `fecha_generado`

### `participantes`
- `id` (INT, PK)
- `concurso_id` (FK)
- `nombre`
- `escuela`
- `categoria`
- `correo`
- `password_hash`
- `codigo_ingresado`
- `confirmado` (BOOLEAN)
- `avance` (INT %) calculado
- `fecha_registro`

### `evidencias`
- `id` (INT, PK)
- `participante_id` (FK)
- `archivo`
- `tipo`
- `subido_en`

### `avisos`
- `id` (INT, PK)
- `concurso_id` (FK)
- `titulo`
- `contenido`
- `enviar_correo` (BOOLEAN)
- `visible` (BOOLEAN)

### `avisos_enviados`
- `id` (INT, PK)
- `aviso_id` (FK)
- `participante_id` (FK)
- `enviado_en` (TIMESTAMP)

### `horarios`
- `id` (INT, PK)
- `participante_id` (FK)
- `fecha`
- `hora`
- `confirmado`

### `configuracion_sistema`
- `id` (INT, PK)
- `clave` (VARCHAR, único)
- `valor` (TEXT)
