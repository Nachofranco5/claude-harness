---
name: cerrar-tarea
description: >-
  Checklist para dar por terminada una tarea (o cambio de código): pruebas con evidencia, CHANGELOG, pruebas pendientes, manual, CLAUDE.md/reglas de área, ✅ en el plan, commit+push y Consejos. Usar SIEMPRE al terminar una tarea.
---

# /cerrar-tarea

Config: `.claude/harness.json` del proyecto MANDA; si no existe o le falta una clave, vale lo que diga el
`CLAUDE.md`. Ir en orden; no saltear pasos en silencio: si uno no aplica, decir por qué.

1. **Pruebas** → subagente `verificador` (si no está disponible, correr vos el comando `pruebas`). Si algo
   falla: arreglar y volver a correr; NO se cierra con pruebas rojas. Lo que no se pudo probar (GPU, app
   real, red) se declara con cómo probarlo. Correr, LEER el resultado y recién ahí el commit, en otro comando
   (20/11: `pytest … | tail -2 && git commit` commiteó con un test rojo: el `&&` mira a `tail`).
1b. **Revisión de Codex** (permanente desde 24/11, Nacho) en todo lote de riesgo: Opus · alto que toque permisos, secretos,
   lo que sale de la PC o el cerebro. Con la suite verde y el lote COMMITEADO (con base `HEAD` y cambios sin commitear el
   diff sale vacío), ANTES del push, en segundo plano:
   `node <base de esta skill>/../../scripts/codex_revision.mjs "$(pwd -W)" <commit de antes del lote> "<foco: qué puede romper>"`
   (no `/codex:adversarial-review` solo: en Windows con > 2 archivos no ve el diff). Cada hallazgo se verifica (leer el
   código o un test que lo pruebe): real → se arregla con su test en un commit más; falso → una línea en el docstring de
   por qué no aplica. Al terminar, `procesos_colgados.py --cortar` su `app-server-broker` (node). Nunca `/codex:rescue`
   ni que Codex escriba código. Si no hay `codex` o su cupo no alcanza: decirlo y seguir (no frena el cierre).
   «Input exceeds the maximum length» (fixtures grandes en el diff, Jarvis L16 30/11) → revisar por commit, con base el
   anterior, los commits de riesgo que no traen fixtures; decir qué quedó sin revisar.
2. **Bug arreglado** → test que lo hubiera atrapado (si el proyecto tiene tests). **¿Se arregló la CLASE?** (regla
   «Arreglar la CLASE, no el caso»): regla general escrita, todos los lugares donde aplica revisados, test con el literal +
   ≥ 3 casos de otros temas. Si no, NO se cierra: completarlo o partir lo que falta en una tarea ⬜.
   **Errores de la app** (`errores.archivo` de harness.json, por defecto `errores/ERRORES.md`): cada uno que esta tarea
   arregló se saca con `errores.resolver` (con la nota de qué se arregló); nunca editando el archivo a mano.
3. **CHANGELOG.md**: entrada nueva arriba, 3–8 líneas: fecha, versión, qué cambió para el usuario y por qué.
   Versión: seguir la costumbre del proyecto (mirar las últimas entradas: por tarea o por plan); si no hay
   costumbre y existe `VERSION`, subir el último número (0.1.0 → 0.1.1) y actualizar `VERSION`.
4. **docs/PRUEBAS-PENDIENTES.md**: solo lo que Claude NO pudo probar solo (voz, celular, reinicio, hardware, gusto);
   lo demás se prueba acá con evidencia. **Las tandas se arman por LO QUE NACHO TIENE A MANO** (el celular, su navegador,
   solo la voz, un reinicio…), NUNCA una por tarea (Nacho, 2026-11-13: «no siento que se hayan agrupado»; el archivo
   tenía 9 pruebas, una por tarea, con pasos repetidos). Paso nuevo → a la tanda que pide lo mismo a mano, con `(Tn)` al
   final; tanda nueva solo si ninguna sirve. Si no hay nada que probar, no agregar.
   **Al sumar, releer TODAS las tandas**: un paso que esta tarea volvió viejo (ej. «te pregunta ¿Sí o no? → decí no»
   cuando ya no pregunta) se corrige o se saca; un paso viejo puede mandar algo de verdad. Lo que no es una prueba
   (una grabación que destraba una tarea, algo que «pasa solo») va al final, con su título diciendo qué es.
   **Cada paso, detallado para hacerlo sin pensar** (Nacho, 2026-12-01: «pedí un millón de veces que sean
   detalladas»; la 1.6 no decía si era por voz o escrito y la 2.10 no se entendió): (a) POR DÓNDE: «por voz», «escrito
   en la ventana de Argos» o «desde el celu (Telegram)»; si da igual, decirlo; (b) la frase EXACTA y NATURAL, como él la
   diría: nunca muletillas que la app necesita para entender («en tu navegador», nombres de herramientas): si la
   prueba solo pasa con la muletilla, la app está mal, no la prueba; (c) dónde tocar con nombres de lo que ve en
   pantalla (botón, menú, pestaña), un clic por línea; (d) qué tiene que ver/oír y qué NO. Si un paso necesita más
   de 3 líneas para entenderse, partirlo en pasos.
   Formato (Markdown prolijo; pasos que se entiendan solos, sin jerga: lo vago no le sirve):
   ```
   ## ⬜ Tanda <n> · <lo que necesitás a mano> — <qué se prueba> (~minutos)
   **Antes:** <lo que tiene que saber/preparar desde el principio (ej. «anotá la hora si no despierta»), o quitar la línea>
   1. Abrí <X> (T5)
   2. Tocá <Y> → debería pasar <Z>; si pasa <W>, avisame. (T7)
   **Avisame:** <qué datos devolver; si falla: la frase EXACTA que dijo/escribió y lo que respondió la app (→ test)>
   ```
   Ordenar las tandas como conviene hacerlas (lo que dura toda la tanda o hay que tener en cuenta desde el principio,
   primero; renumerar). Si Nacho ya devolvió resultados de alguna:
   sacarla de pendientes y resumirla arriba de `docs/PRUEBAS-REALIZADAS.md` (`## ✅ <fecha> · <Tn> — título`
   + 1–3 viñetas: qué salió y a qué tarea fue cada problema). En pendientes nunca quedan ✅.
5. **Manual** (`manual` de harness.json, o lo que diga el CLAUDE.md): si cambió algo que el usuario ve,
   actualizarlo y regenerarlo con su comando.
6. **Memoria del proyecto**: si cambió algo estructural (archivo nuevo, API nueva, cómo probar) → mapa del
   `CLAUDE.md` en 1 línea. El detalle de un área va a `.claude/rules/<área>.md` (con `paths:`), no al
   CLAUDE.md. Si el CLAUDE.md pasa de ~100 líneas o 12 KB → sugerir `/podar` en Consejos.
7. **Plan**: título → `✅ (fecha; resumen de 1 línea)` en el MISMO commit de la tarea. Borrar `> ⏸` si quedó. En `docs/RESUMEN-pendientes.md` (igual a la cola, una línea por lote): sacar la tarea de la línea de su lote (lote ✅ → borrar la línea); tarea nueva → dentro de la línea de su lote. Lo visto de paso → reglas
   «Lo que NO es de la misma clase» y «La lista no crece sola» (arreglarlo si es chico, sumarlo a la ⬜ del mismo código
   si Nacho lo vería, o nada; NUNCA un id nuevo por algo que no pidió ni vería). Si la tarea es parte de un lote, seguir
   con la próxima del lote en la misma ventana (una suite al final del lote, un commit por tarea). Si todas las tareas quedaron ✅ → `(cerrado)` en el título del plan.
7b. **Aprender** (regla «Aprender siempre»): correcciones de Nacho, fallas repetidas y datos nuevos de su PC/programas/forma
   de trabajar de ESTA sesión → al Perfil/Lecciones del harness (si vale para todo proyecto; commit + push del harness) o a la
   memoria/`CLAUDE.md` del proyecto. Si se puede volver test/hook/guardián, eso en vez de una línea.
8. **Git** (`git.commit` / `git.push`):
   - **Nada colgado** (Nacho, 2026-11-04 y 11-18: «otra vez quedó algo corriendo»): TODA tarea de fondo Y todo
     **Monitor** de esta sesión que ya no hace falta → `TaskStop` (los Monitor también: no esperar a que venzan); DESPUÉS
     `python <base de esta skill>/../../scripts/procesos_colgados.py .` (Windows; lista TODO lo vivo que lanzó Claude,
     también lo que `TaskStop` dejó: el `tail -f` de un Monitor sobrevive) → `--cortar PID…` y correrlo otra vez hasta
     «OK». Sin ese «OK» no hay commit, Consejos ni tarjeta. Lo del usuario (su app, su terminal) no aparece y no se toca.
   - `git status` primero. Frenar y avisar si aparece algo pesado o privado (modelos, binarios, `.venv`,
     zips, respaldos, datos de clientes, secretos) que no esté en `.gitignore`.
   - Commit en español `"<id>: qué se hizo"` + `git push` si corresponde. Nunca `--force`, `reset --hard`
     ni `--no-verify`.
9. **Respuesta a Nacho** (corta):
   - Qué cambió PARA ÉL (qué ve o hace distinto) en 1–3 líneas.
   - Evidencia: qué se corrió y qué dio (ej. "61 tests OK, 3 salteados").
   - Lo que no se pudo probar y cómo probarlo.
   - **Consejos** (1–4 líneas) + **Próximo paso**: la siguiente `⬜` del plan con el modelo y esfuerzo de su
     Nota (si a la Nota le falta algo, elegirlo con el criterio de `planificar`) como **TARJETA** (`start_session`
     `own_initiative`), después del commit + push. Campos: `context:"fresh"`, `use_worktree:false`,
     `title:"<lote> · <tareas>"`, `prompt:"Hacé el lote <Lx> de <plan>"`, `model`/`effort` de su Nota (bajo→low,
     medio→medium, alto→high, muy alto→xhigh, máximo→max) y `background` (≥ 80 caracteres: proyecto, qué lote de qué
     plan, que lo cierre con `cerrar-tarea`). En el texto una línea: «Te dejé la tarjeta de L2 (Opus · alto) — L2 · T5 ·
     T6: <qué gana, 1 frase breve>». Sin tarjeta si se sigue en esta ventana, si no queda tarea o si la próxima
     necesita algo de Nacho antes (decirlo). Lo recomendado: ventanas Opus alto, así nunca choca con el límite.
     **Límite de la app**: la tarjeta solo abre un modelo/esfuerzo IGUAL o MÁS BARATO que esta ventana (Haiku < Sonnet <
     Opus; uno más caro se ignora sin aviso). Si la Nota pide un modelo o esfuerzo MAYOR, en vez de tarjeta,
     prompt exacto ENTERO y seguido para copiar («Ventana nueva, Opus, esfuerzo alto: `Hacé el lote L3 de docs/PLAN-x.md`»;
     sin cola por lotes: `Hacé la tarea T3 de …`) y DESPUÉS, fuera del prompt, «— L3 · T5 · T6: <qué gana>».
     Antes de la tarjeta: si el próximo lote tiene UNA tarea y otro lote ⬜ toca su código (el tablero lo avisa), juntarlos. En modo automático no se hace esto (lo maneja `automatico`).
