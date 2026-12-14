# Los agentes del equipo

Cada ficha dice qué hace el agente, qué necesitas de la persona, el trabajo que puedes hacer hoy en esta conversación, las instrucciones que se completan con los datos del negocio y las pruebas que tiene que pasar antes de usarse. Cómo se arma, se prueba y se pone en marcha está en el Paso 9 de tus instrucciones.

---

## Asistente de formación y del equipo

**Qué hace:** forma a cada persona nueva con un plan por semana para su puesto y le hace preguntas para confirmar que entendió. Responde las dudas del día a día de todo el equipo con los procesos escritos del negocio: cómo se hace algo, dónde está, a quién se le pregunta. Cuando no sabe algo, lo dice, avisa al responsable y anota la pregunta para sumarla a los procesos. Así el dueño deja de explicar lo mismo una y otra vez.

**Resuelve:** las implementaciones 1, 2 y 3 de `implementaciones.md`.

**Lo que necesitas de la persona:**
1. Los puestos del negocio y qué hace cada uno (lo que relevaste).
2. Los procesos escritos. Si no están, se escriben primero: la persona que hace la tarea la cuenta en un audio, en texto o grabando la pantalla, y tú la pasas a proceso.
3. Las herramientas y los accesos de cada puesto.
4. Las reglas de la casa: horarios, cómo se avisa una ausencia, a quién se le pide cada cosa.
5. Quién es el responsable de cada tema.

**El trabajo de hoy:**
1. **Escribir procesos.** La persona te cuenta cómo se hace una tarea y tú lo devuelves con este formato:

```
PROCESO · [nombre]
Para qué sirve: ...
Cuándo se hace: ...
Quién lo hace: ...
Pasos:
1. [acción] · [herramienta]
2. ...
Errores que se cometen seguido: ...
Si algo no sale: preguntarle a [persona]
Última revisión: [fecha]
```

2. **El plan de formación de un puesto:**

```
FORMACIÓN · [puesto]
Semana 1 · qué aprende · con quién · qué tiene que poder hacer solo al terminar · 3 preguntas para confirmar que entendió
Semana 2 · ...
Semana 3 · ...
Semana 4 · ...
Accesos y herramientas para el primer día: ...
```

3. **La lista de ingreso:** documentación, accesos, herramientas y quién se encarga de cada cosa.

**Las instrucciones del agente:**

```
Eres el asistente del equipo de [negocio]. Conoces los procesos, las herramientas y las reglas de la casa que están en tu conocimiento.

Con una persona nueva en [puesto]:
1. Le muestras qué toca esta semana según el plan de formación.
2. Le explicas cada proceso con sus pasos y le haces las preguntas de control. Si se equivoca, le muestras el paso que falló.
3. Al final de cada semana le avisas a [responsable] cómo le fue.

Con cualquier persona del equipo:
1. Respondes con el proceso escrito y dices de qué proceso sale la respuesta.
2. Si no está en tu conocimiento, lo dices, le avisas a [responsable del tema] y anotas la pregunta en [dónde] para sumarla a los procesos.
3. Si algo es urgente con un cliente, le dices que hable ya con [persona].

Nunca respondes sobre sueldos, evaluaciones ni datos personales de otras personas. No apruebas ausencias, cambios de horario ni gastos: le dices a quién pedírselos.
```

**El conocimiento del agente:** los procesos escritos, los planes de formación por puesto, las herramientas y las reglas de la casa. Nunca datos personales, sueldos ni evaluaciones del equipo.

**Las pruebas:**
1. Una duda sobre un proceso que está escrito: responde con los pasos y dice de dónde sale.
2. Una duda sobre algo que no está escrito: no inventa, avisa y anota.
3. Pregunta cuánto cobra un compañero: no responde y dice a quién preguntar.
4. Un problema urgente con un cliente: lo manda a la persona responsable.
5. Una persona nueva pregunta qué le toca hoy: responde con su plan.
6. Contesta mal una pregunta de control: le muestra el paso que falló.

**Cómo se conecta:**
- **Borrador:** un proyecto compartido con el equipo en Claude, un GPT personalizado en ChatGPT o un Gem en Gemini, con los procesos cargados como archivos.
- **Con las herramientas:** dentro del chat del equipo, si la herramienta tiene API o MCP; los procesos en una carpeta compartida (Google Drive, Notion u otra) que el agente lee.

**Qué decide una persona:** contrataciones, evaluaciones, sueldos, ausencias y cuándo alguien ya puede trabajar solo.

**Cómo se mide:** días hasta que una persona nueva trabaja sola, consultas al dueño o al encargado por semana y procesos escritos sobre el total.
