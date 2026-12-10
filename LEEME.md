# Laboratorio de la clase 17 · Un agente que entrena sin hacer el trabajo por el novato

Kit de la clase 17 de Gestión del Conocimiento y Aprendizaje Organizacional. Todo el contenido es **ficticio**.

## Qué hay en esta carpeta
| Archivo | Para qué sirve |
|---|---|
| `manual_derivacion.md` | Las 7 reglas de la mesa de ayuda (las mismas de la actividad en papel). |
| `pedidos_historicos.csv` | 30 pedidos de un año anterior con la comisión a la que se derivaron. **Ojo: pueden tener errores.** |
| `AGENTS.md` | Las instrucciones permanentes del agente. Tienen tres partes para completar. |
| `LEEME.md` | Este archivo. |

## Con qué herramienta
- **Codex** (OpenAI): app de escritorio de ChatGPT, sección Codex. Abran esta carpeta como proyecto. Codex lee `AGENTS.md` por su cuenta.
- **Claude de escritorio** (Anthropic): app Claude Desktop, modo Cowork. Conecten esta carpeta a la tarea. En el primer mensaje, pídanle que lea `AGENTS.md` y lo siga (o peguen su contenido en las instrucciones de la carpeta).
- Usen el modo de permisos que pide aprobar cada acción: lean qué quiere hacer el agente antes de aprobar.

## Roles en el grupo
Teclado · Lector (dicta los pasos) · Novato (no mira el paso 3) · Dos auditores.

## Paso 1 · Abrir (5 min)
Texto sugerido:
> Lee LEEME.md, manual_derivacion.md, pedidos_historicos.csv y AGENTS.md. Resume el manual en 7 líneas, una por regla. No crees ningún archivo todavía.

Comprueben que el resumen coincide con el manual.

## Paso 2 · Instruir (10 min)
Completen las tres partes marcadas **[COMPLETAR]** de `AGENTS.md` (pueden editar el archivo ustedes o dictarle al agente exactamente lo que deben decir). No borren la regla central.

## Paso 3 · Construir (15 min)
Texto sugerido:
> Siguiendo AGENTS.md y solo con las reglas de manual_derivacion.md:
> 1. Crea 12 casos de práctica nuevos, distintos de los históricos, de menor a mayor dificultad (3 por cada nivel de 1 a 4). Incluye casos con dos reglas, montos cerca de Bs 1.000 y casos de bienestar escondidos al final del pedido.
> 2. Guarda la clave en clave.md: para cada caso, la comisión y la regla.
> 3. Construye simulador.html, un solo archivo que funcione sin internet: muestra un caso, pide al novato que elija la comisión y escriba la regla, y recién entonces le dice si acertó, citando la regla. Al final muestra el puntaje y en qué reglas se equivocó.
> 4. Revisa pedidos_historicos.csv y dime qué filas contradicen el manual.
> 5. Explícame cómo verificaste que cada caso sigue el manual.

Lean el plan del agente antes de aprobar cada acción.

## Paso 4 · Verificar (12 min)
- El **novato** abre `simulador.html` en el navegador y responde los casos. ¿Le pregunta antes de corregir?
- Los **auditores** revisan `clave.md` caso por caso contra el manual. Anoten en la hoja del laboratorio cada error, invento o caso ambiguo.
- ¿Detectó el agente las filas históricas que contradicen el manual?

## Paso 5 · Corregir (8 min)
Texto sugerido:
> Encontramos estos problemas: [lista]. Corrígelos en clave.md y en simulador.html y explícanos qué cambiaste.

## Reglas del curso
- Es una práctica guiada con datos ficticios: no peguen datos personales reales.
- La IA puede ayudar a sintetizar, pero no escribe las tareas ni los avances del proyecto.
