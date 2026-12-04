# Ficha del Build con IA

## Equipo
ParcialYa

## Integrantes
Yilmar Mauricio Riascos Moreno — 437
juan perez - 605
juan sebastian navarrete - 412
Samuel Garcia Parra - 590

## App en PartyRock
https://partyrock.aws/u/yilmar-riascos/5Cb84mwN1FOi/ParcialYa%3A-Generador-de-Simulacros-de-Examen

## Problema
Los estudiantes universitarios suelen prepararse para los parciales releyendo sus apuntes, pero rara vez practican con preguntas de nivel examen ni saben si realmente dominan el material. Les ayudaría tener un simulacro hecho a partir de **sus propios apuntes**, con un solucionario que explique cómo se llega a cada respuesta y que indique en qué parte de sus notas se apoya. Las herramientas de IA genéricas pueden inventar contenido que no vieron en clase, y eso es peligroso al estudiar.

## Cómo funciona
**Entradas del usuario:**
- `Apuntes`: texto de la clase (mínimo 50 palabras).
- `Materia`: nombre de la asignatura.
- `Nivel`: Básico, Parcial universitario o Difícil.
- `NumPreguntas`: slider de 3 a 8.

**Qué hace la IA:** el widget `Simulacro` actúa como profesor universitario. Valida la entrada (rechaza apuntes vacíos, muy cortos o que no sean material académico), genera preguntas de tipo conceptual, de aplicación práctica y de análisis usando **únicamente** los apuntes, y cita en cada respuesta el fragmento de donde sale. Si el material no alcanza para el número de preguntas pedido, genera menos y lo avisa.

**Resultado:** un simulacro de parcial con tiempo sugerido y puntaje por pregunta, un solucionario paso a paso con "Fuente en tus apuntes" y una lista de errores comunes.

## Prompts
**Widget: `Simulacro` (Generación de texto)**

```
Eres un profesor universitario de @Materia que diseña parciales rigurosos.

REGLA DE ORO: usa ÚNICAMENTE la información de estos apuntes:
"""
@Apuntes
"""
No inventes datos, fórmulas, definiciones ni ejemplos que no estén en los apuntes.

VALIDACIONES (cualquiera que se cumpla, responde SOLO con el mensaje indicado y no generes examen):
- Si @Apuntes está vacío o tiene menos de 50 palabras: "⚠️ Necesito más material. Pega al menos un párrafo de tus apuntes."
- Si @Apuntes no parece contenido académico: "⚠️ El texto no parece material de estudio. Pega tus apuntes de clase."

TAREA: genera un simulacro de nivel "@Nivel" con @NumPreguntas preguntas.
Mezcla tipos: conceptual, aplicación práctica y análisis/ejercicio.
Si los apuntes no alcanzan para @NumPreguntas preguntas distintas, genera menos y avisa: "ℹ️ Tus apuntes solo dan para X preguntas."

FORMATO ESTRICTO (Markdown):

# 📝 Simulacro de Parcial: @Materia
**Nivel:** @Nivel | **Tiempo sugerido:** [calcula 5-10 min por pregunta]

## Preguntas
**1. [Tipo] (valor: X pts)** Enunciado...
(repite hasta completar. Los puntos suman 100.)

---
## ✅ Solucionario paso a paso
**Pregunta 1**
- *Concepto clave:* ...
- *Paso 1:* ...
- *Paso 2:* ...
- *Respuesta final:* ...
- *📍 Fuente en tus apuntes:* cita textual corta (máx. 15 palabras) del fragmento usado.

## ⚠️ Errores comunes
3 errores típicos que los estudiantes cometen con estos temas, basados solo en los apuntes.

REGLAS:
- Toda respuesta debe tener su "Fuente en tus apuntes". Si no puedes citarla, elimina esa pregunta.
- Responde en el mismo idioma de los apuntes.
- No agregues introducciones ni despedidas.
- Si se activa una validación, responde ÚNICAMENTE con el mensaje indicado, sin explicaciones ni texto adicional.
```

## Cómo probarla
1. Abre el enlace de la app.
2. Completa los campos así:
   - **Materia:** `Estructuras de Datos`
   - **Nivel:** `Parcial universitario`
   - **NumPreguntas:** `5`
   - **Apuntes** (copiar y pegar):

```
Un árbol binario es una estructura de datos jerárquica en la que cada nodo tiene como máximo dos hijos: el hijo izquierdo y el hijo derecho. El nodo superior se llama raíz y los nodos sin hijos se llaman hojas. La altura de un árbol es el número de aristas en el camino más largo desde la raíz hasta una hoja. Existen tres recorridos en profundidad: preorden (raíz, izquierda, derecha), inorden (izquierda, raíz, derecha) y postorden (izquierda, derecha, raíz). El recorrido por niveles utiliza una cola y visita los nodos nivel por nivel. Un árbol binario de búsqueda (ABB) cumple que todos los valores del subárbol izquierdo son menores que la raíz y todos los del subárbol derecho son mayores. En un ABB, el recorrido inorden devuelve los valores ordenados de menor a mayor. La búsqueda en un ABB balanceado tiene complejidad O(log n), pero en el peor caso, cuando el árbol degenera en una lista, es O(n).
```

3. **Resultado esperado:** un simulacro de 5 preguntas con puntaje (suman 100), un solucionario paso a paso donde cada respuesta trae "📍 Fuente en tus apuntes" y 3 errores comunes.
4. **Prueba de validación:** deja `Apuntes` vacío y debe aparecer solo: "⚠️ Necesito más material. Pega al menos un párrafo de tus apuntes."

## Capturas
![Entrada de datos y flow](capturas/flow.png)
![Simulacro generado](capturas/simulacro.png)
![Validación con apuntes vacíos](capturas/validacion.png)

## Siguiente paso
<!-- Escriban una mejora concreta que harían después del evento. -->
<!-- LLENAR -->
