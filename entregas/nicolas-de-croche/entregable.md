# Entregable · Sesión 3 — Copilotos IA

- **Nombre / usuario: Nicolas De Croche/ndecroche** 
- **Fecha de entrega: 22/06/2026**
- **Repo auditado en la Parte A: Repositorio MVC en .net Framework 4.5 que tiene 5 años de desarrollo** 

---

## 1. Hallazgos de la auditoría (Parte A)

> 3-5 cosas que el agente **no pudo inferir** del código y que tendrías que decirle explícitamente.
> Redáctalas para que otra persona las entienda sin contexto adicional. **Sin código propietario ni secretos.**

1.El backendService es para apis internas - Tiene que tener una configuración específica con X-User-Name que siempre es NombreFront Default
Las respuestas mantienen siempre la misma estructura GetResponseList.

2.Convención de nombres. Verbo en ingles, más lo que sigue en español.

3.Conexión con estas apis internas, pasan siempre por un apiGateway, con lo cual todas las urls apuntan a la misma dirección url:puerto/v...

4.Evitar utilizar try-catch ya que hay un global handler que meneja la exceptions.

5.

---

## 2. SKILL.md de la skill creada (Parte B)

> Pega aquí el contenido completo de tu `.claude/skills/<nombre-skill>/SKILL.md`
> (o enlaza al archivo en tu repositorio sandbox).

```markdown
---
name: resumir-cambios-pr
description: Resume los cambios del repositorio antes del push. Usar cuando el usuario pida resumir cambios o preparar un PR.
---

<!-- cuerpo de tu skill -->
```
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
---

## 3. Diario de decisiones

*Skill creada:* [Resume los cambios recientes en el repositorio antes de hacer push y crear PR]

*Decisiones de diseño tomadas:*
- Decisión 1: decidí crear una skill para resumir los cambios generados antes de crear un PR
- Decisión 2: opté porque no generé directamente el PR sino que solo cree una plantilla
- Decisión 3: le pasé un ejemplo de cómo hacerlo

*Qué me resultó fácil:*
- Me pareció sensillo de ir planteando los pasos a seguir.

*Qué me resultó ambiguo o difícil de decidir:*
- El nivel de detalle de las instrucciones.
- Exactamente qué detalles le tengo que decir que no tenga en cuenta.

*Tiempo real invertido:*
- Lectura previa: 30 minutos.
  Diseño: 20 minutos.
  Escritura: 40 minutos.

*Qué probarías si tuvieras más tiempo:*
- Qué haga la revisión de un PR.

*¿Usaste IA para crear la skill?* (qué partes generaste con IA y qué partes decidiste tú)
- Primero generé la SKILL yo solo, sin casi ayuda. Solo me ayude para dar formato y puse los pasos que se deberían hacer y fui ayudandome a darle detalles con la IA.
Luego si generé la SKILL con IA con el comando de cursor para comparar qué hizo y cuál es el resultado de una SKILL real y completamente funcional.

### Resultado de la prueba (Paso 8)

- ¿Se activó cuando lo esperabas? si, pero usé la base de cursor para realizarla porque en otras ocaciones no se activó cuando trate de generar un SKILL sin este comando.
- ¿El resultado fue el que querías?
Si, el resultado fue lo esperado.
- Si no, ¿qué crees que falló? (no la "arregles" — documenta el primer intento)
