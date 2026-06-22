---
name: resumir-cambios-pr
description: >-
  Resume los cambios del repositorio y genera un archivos con el borrador de descripción de PR antes del push. Usar cuando el usuario pida resumir cambios o preparar un PR.
---

# Resumir cambios para PR

Genera un resumen de lo que cambió en la rama actual para que el usuario revise antes de `push`.

## 1. Recopila el status

Ejecutar en paralelo:

```bash
git status
git branch -vv
git diff
git diff --staged
```

Identificar la rama base (por defecto `dev` o `develop`; si el repo define otra, usarla).

Luego:

```bash
git log --oneline <base>...HEAD
git diff <base>...HEAD --stat
git diff <base>...HEAD
```

Si la rama ya tiene upstream:

```bash
git log --oneline @{u}..HEAD
git diff @{u}..HEAD --stat
```

## 2. Agrupa los cambios por funcionalidad y archivos modificados

Agrupar por intención, no solo por carpeta:

| Tipo | Buscar en el diff |
|------|-------------------|
| Feature | endpoints, servicios o UI nuevos |
| Fix | corrección de bug o regresión |
| Refactor | mismo comportamiento, distinta estructura |
| Config / CI | pipelines, Docker, appsettings |
| Docs / tests | solo si son parte relevante del cambio |

## 3. Generar un resumen de cada cambio

Usar esta estructura:

```markdown
## Resumen de cambios

**Rama:** `feature/...` → **Base:** `dev`
**Commits:** N | **Archivos:** M (+X / -Y líneas)

### Qué cambió (1-3 frases)
[Propósito del cambio en lenguaje de negocio o producto]

### Detalle por área
- **Área 1:** qué se hizo y por qué importa
- **Área 2:** ...

### Commits incluidos
1. `abc1234` — mensaje del commit
2. ...

### Riesgos
- [ ] Migración de BD / variable de entorno / permiso nuevo
- [ ] Cambio de contrato API

### Pendiente antes del push 
- [ ] Tests o validación manual sugerida
```

## Reglas
Preguntar si el resumen es correcto antes de push.
No hacer push ni abrir PR sin confirmación explícita.

## Ejemplo

**Entrada:** rama con 2 commits que agregan un endpoint y su validador.

**Salida (extracto):**

```markdown
## Resumen de cambios

**Rama:** `feat/consulta-vigencia` → **Base:** `main`
**Commits:** 2 | **Archivos:** 6 (+180 / -12 líneas)

### Qué cambió
Se expone consulta de vigencia de cobertura por número de socio, con validación de entrada y documentación Swagger.

### Detalle por área
- **Api:** nuevo `GET api/v1/cobertura/vigencia/{nroSocio}`
- **Application:** caso de uso y mapeo a DTO de respuesta
- **Dto / Validators:** contrato de salida y reglas FluentValidation

### Riesgos / atención del revisor
- [ ] Requiere permiso `Cobertura.Consulta` en el gateway
```
