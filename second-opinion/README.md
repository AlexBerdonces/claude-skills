# second-opinion

**Get a second AI model to review important work, and check every disagreement against real evidence.**

AI models sound equally confident when they are right and when they are wrong. This skill asks a second
model of your choice (Gemini, ChatGPT, Grok, Perplexity, a local model...) to review the same problem
independently, then treats its answer as a set of claims to verify, not as truth. You get a short table of
what was confirmed, what was false and what changes.

## What it does

1. **First use:** asks which AI and model you want as the second opinion, the reasoning level, and how to
   reach it (browser, API or copy-paste). It can save your choice so it only asks once.
2. Writes a self-contained question and asks it **blind**, without revealing the first conclusion, so the
   second model does not just agree.
3. Never sends secrets, keys, personal data or confidential material.
4. Reads the full answer and checks each claim against the live site, the code, the documentation or the
   data source.
5. Reports: model used, confirmed vs. false findings, a table with the evidence for each one, and what
   changes in the original conclusion.

## When to use it

Before publishing a figure, making an architecture decision, sending an audit to a client, or any time a
mistake would be expensive. Just say "get a second opinion on this".

## Example

> You: Get a second opinion on this SEO audit.
>
> Assistant: Second opinion: Gemini, medium reasoning, via browser. 7 findings: 4 confirmed, 2 false,
> 1 not verifiable from here. [table] One change to the audit: the sitemap issue is real. Final
> recommendation unchanged.

## Install

See the [main README](../README.md#how-to-install).

---

## En español

**Pide a una segunda IA que revise un trabajo importante y comprueba cada discrepancia contra datos
reales.**

Los modelos de IA suenan igual de seguros cuando aciertan que cuando se equivocan. Esta skill le pide a una
segunda IA que tú eliges (Gemini, ChatGPT, Grok, Perplexity, un modelo local...) que revise el mismo
problema por su cuenta, y trata su respuesta como una lista de afirmaciones que hay que comprobar, no como
la verdad. Recibes una tabla corta con lo confirmado, lo falso y lo que cambia.

**Qué hace:**

1. **La primera vez** te pregunta con qué IA y qué modelo quieres contrastar, con qué nivel de
   razonamiento y cómo llegar a ella (navegador, API o copiar y pegar). Puede guardar tu elección para no
   volver a preguntarte.
2. Escribe una pregunta autosuficiente y la hace **a ciegas**, sin decir la primera conclusión, para que la
   segunda IA no se limite a darle la razón.
3. Nunca envía secretos, claves, datos personales ni material confidencial.
4. Lee la respuesta entera y comprueba cada afirmación contra la web en vivo, el código, la documentación
   o la fuente de datos.
5. Te entrega el modelo usado, cuántos hallazgos se confirman y cuántos son falsos, una tabla con la prueba
   de cada uno y qué cambia en la conclusión original.

**Cuándo usarla:** antes de publicar una cifra, tomar una decisión de arquitectura, enviar una auditoría a
un cliente o en cualquier caso en que un error salga caro. Basta con decir «dame una segunda opinión de
esto».
