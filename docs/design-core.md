# PRIMORDIAL — El núcleo de la idea

> Este documento describe el juego, no el programa.
> Si mañana se tira todo el código y se reescribe en otro motor,
> esto es lo que hay que conservar.

---

## La inversión

Todo juego de estrategia te da agentes que obedecen. Este no.

**No controlas moléculas. Controlas el mundo donde las moléculas viven.**

No juegas a ser una célula: juegas a crear las condiciones para que aparezca una.

---

## El sujeto

El origen de la vida. El momento en que la química deja de ser química
y empieza a ser biología.

---

## La tensión

Entropía contra organización.

El sistema se degrada solo. Nada lo sostiene. El trabajo del jugador es
sesgar las probabilidades para que la organización corra más rápido que la ruina.

---

## El motor

Esta cadena es el juego entero:

1. Las moléculas se mueven al azar y se degradan
2. Cuando dos se encuentran, una tabla decide qué **puede** pasar
3. El entorno (temperatura, pH, humedad, energía) sesga **cada** probabilidad
4. Los lípidos se agrupan solos → aparecen compartimentos
5. Los compartimentos son selectivamente permeables → concentran lo que entra
6. **La concentración interna dispara las reacciones**
7. Mejor química → polímeros → información
8. Información dentro de un compartimento → protocélula

### El paso 6 es la clave

El compartimento no es solo la meta: es un **amplificador**.

Encapsular no es un premio por ganar, es una herramienta para ganar. Eso crea
el bucle de retroalimentación que hace que la emergencia se sienta *conquistada*
y no *regalada*:

```
compartimento → concentración → mejor química → más material
      ↑                                              │
      └──────────────────────────────────────────────┘
```

Sin ese bucle, el juego sería una lotería con barra de progreso.
Con él, hay estrategia.

---

## Los verbos del jugador

- **Modular** — temperatura, pH, humedad *(estados continuos)*
- **Perturbar** — descargas, fumarolas, ciclos *(eventos puntuales)*
- **Esperar** — el sistema trabaja solo; el jugador solo inclina la mesa

No hay un cuarto verbo. No hay "construir", no hay "atacar",
no hay "seleccionar unidad".

---

## El dilema

Donde vive el juego. Cada palanca corta por los dos lados:

| Palanca | Da | Cobra |
|---|---|---|
| Calor | reacciones más rápidas | degradación acelerada |
| Radiación | habilita rutas imposibles | es ráfaga, no estado |
| Sequedad | concentra los compuestos | mata lo que no aguanta |
| Fumarola | materia prima y energía | pico térmico que quema lo logrado |

**No existe una configuración óptima permanente. Existen momentos correctos.**

Esa frase es la mecánica central. Si alguna vez el jugador encuentra unos
valores que puede dejar fijos y ganar, el diseño falló.

---

## La progresión

No son niveles. Son **umbrales**.

```
concentración → polímeros → compartimento → metabolismo → protocélula
```

Cada umbral cambia **de qué es capaz el sistema**, no cuánto poder tiene el jugador.
Cruzarlos abre química nueva, no números más grandes.

---

## La condición de victoria

Cuatro cosas convergiendo **a la vez**:

1. un adentro y un afuera — *compartimentalización*
2. un flujo de energía — *metabolismo*
3. algo que se copia — *información*
4. suficiente estabilidad para durar — *persistencia*

Cuando las cuatro coinciden, existe algo que antes no existía y que ahora
se sostiene solo. Eso es ganar.

No es matar al jefe final. Es que el sistema deje de necesitarte.

---

## Lo que el jugador debe entender siempre

Aunque haya profundidad química real, en todo momento el jugador tiene que
poder responder: **¿por qué pasó eso?**

Si el sistema es rico pero opaco, no es jugable ni depurable.
La legibilidad no es una capa de UI: es una restricción de diseño.

---

## El principio rector

> **Rigor suficiente para sentirse plausible.**
> **Claridad suficiente para ser jugable.**

Si hay que elegir, gana la claridad — pero nunca a costa de mentir
sobre cómo funciona el mundo.

---

## Prueba de fuego

Cualquier decisión futura (mecánica, contenido, interfaz) debería poder
justificarse contra estas tres preguntas:

1. ¿Refuerza la idea de que el jugador actúa **sobre el entorno**, nunca sobre seres?
2. ¿Mantiene el **doble filo** — algo que da también cobra?
3. ¿El jugador podrá **explicar** por qué ganó o perdió?

Si una idea falla alguna de las tres, no pertenece a PRIMORDIAL,
por buena que sea.
