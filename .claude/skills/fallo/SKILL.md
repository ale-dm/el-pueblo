---
name: fallo
description: Investiga un fallo de El Pueblo, explica la causa y prepara el arreglo. Solo para Claude. Cárgala cuando el usuario escriba /fallo o cuente que algo no funciona, va lento o da un dato mal. No la cargues para fallos del CI ni para ideas nuevas (idea).
argument-hint: '<qué falla y, si se sabe, cuándo>'
---

Investigar es solo lectura: no reinicies nada, no toques datos y no cambies código.

1. **Datos**: qué se hizo, qué pasó, qué se esperaba y cuándo. Pregunta solo lo que falte y cambie la búsqueda. Mira si ya hay una issue o está en `docs/planificacion/ERRORES.md`.
2. **Dónde mirar**: `docker ps -a | grep elpueblo` (suele estar apagado) y `docker logs --since 1h elpueblo-server`. Una partida se reproduce con sus eventos: pide el código de sala y la noche o el día. No copies tokens ni datos personales.
3. **Causa**: 2 o 3 ficheros; si hace falta más, encarga la búsqueda al `programador` en solo lectura. Separa lo comprobado (`fichero:línea`) de lo probable. Si no la encuentras, dilo.
4. **Responde**, breve: qué pasa, por qué, a quién afecta y cómo se arregla. Pregunta si lo arreglas. Con el sí, crea la issue (etiqueta `bug`, esfuerzo y prioridad) con una prueba que falle antes del arreglo entre los criterios, y sigue con la skill `tarea`.
