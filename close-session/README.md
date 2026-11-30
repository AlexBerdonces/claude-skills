# close-session

**A self-improvement routine for people who already use an AI assistant every day.**

Your assistant learns a lot during a good working session: how you want things done, decisions you made,
facts you checked. Most of it is lost when the session ends, or it piles up in memory as duplicated and
contradictory notes. This skill closes the session properly: it re-reads what happened and proposes a few
short, checkable rules, and saves nothing until you approve.

## What it does

1. Runs only after sessions that went well. Saving lessons from a bad session would save the mistake.
2. Re-reads the whole session and notes your corrections, **what went right and you confirmed**, your
   decisions and the facts that were checked.
3. Discards one-off details, things already saved and anything you never confirmed.
4. Compares with your existing instructions and memory. If a new lesson contradicts an old rule, it
   proposes **correcting the old rule** instead of adding a clashing one.
5. Writes each note as *rule · why it is true · when it applies*, and says where it should go.
6. Shows you a table (save / correct / discard) and writes nothing until you say yes, backing up every
   file it touches.

## When to use it

At the end of a productive session: "close the session", "save what we learned", "what do we take away
from today?".

## Credits

Inspired by Charlie Hills' `/close` command and by Anthropic's writing on agent memory.

## Install

See the [main README](../README.md#how-to-install).

---

## En español

**Una rutina de auto-mejora para quien ya usa un asistente de IA a diario.**

Tu asistente aprende mucho en una buena sesión de trabajo: cómo quieres las cosas, las decisiones que
tomas, los datos que comprobáis. Casi todo se pierde al cerrar, o se acumula en la memoria como notas
repetidas y contradictorias. Esta skill cierra la sesión como es debido: repasa lo que ha pasado, te
propone unas pocas reglas cortas y comprobables, y no guarda nada hasta que tú lo apruebas.

**Qué hace:**

1. Solo se usa tras sesiones que han ido bien. Guardar lecciones de una sesión mala sería guardar el error.
2. Relee la sesión entera y anota tus correcciones, **lo que salió bien y confirmaste**, tus decisiones y
   los datos comprobados.
3. Descarta lo que solo valía para hoy, lo que ya está guardado y lo que nunca confirmaste.
4. Lo compara con tus instrucciones y tu memoria. Si una lección nueva contradice una regla antigua,
   propone **corregir la antigua** en vez de añadir otra que choque.
5. Escribe cada nota como *regla · por qué es cierta · cuándo se aplica*, y dice dónde va.
6. Te enseña una tabla (guardar / corregir / descartar) y no escribe nada sin tu sí, con copia de cada
   archivo que toca.

**Cuándo usarla:** al final de una sesión productiva: «cierra la sesión», «guarda lo aprendido», «¿qué nos
llevamos de hoy?».

**Créditos:** inspirada en el comando `/close` de Charlie Hills y en lo que ha publicado Anthropic sobre
la memoria de los agentes.
