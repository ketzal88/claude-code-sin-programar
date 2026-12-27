# 3 pedidos para arrancar (muestra)

Estos son 3 de los 10 pedidos que trae el [Kit Construí con IA](https://www.gabiuccello.com/framework/). Cada uno está listo para copiar y pegar en una sesión de Claude Code, desde la app de escritorio o desde el celular. Cambiá lo que está entre corchetes `[ ]` por tus datos. Si no tenés un dato, dejalo así: Claude te lo va a preguntar.

Tres consejos que sirven para todos:

- **Pedí de a una cosa.** Primero que funcione lo básico; después sumás detalles con pedidos cortos ("cambiá el color del botón", "agregá una sección de preguntas").
- **Pedí ver el resultado.** "Mostrame qué hace con un ejemplo" o "decime cómo la veo" te deja comprobar que anda antes de seguir.
- **Usá copias, nunca el original**, cuando le pasás archivos a Claude (fotos, planillas, textos).

---

## 1. Landing de una página

```
Quiero una landing de una sola página para [mi negocio / mi producto]. Es para [a quién le vendés]. Tiene que tener: título, qué ofrezco, tres beneficios, testimonios de ejemplo, preguntas frecuentes y un botón de contacto por WhatsApp al [tu número con código de país]. Estilo [sobrio / colorido / elegante]. Hacela en HTML y CSS, que se vea bien en el celular, y decime cómo la puedo ver.
```

**Qué esperar.** Claude crea los archivos de la página, la prueba y te dice cómo verla. Los textos son de ejemplo hasta que le pases los tuyos.

**Cómo seguir.** Pasale tus textos reales y tus fotos (subilas a tu repositorio con **Add file**, **Upload files**). Después pedí: "¿Cómo la publico gratis en internet? Explicame paso a paso".

## 2. Formulario que te manda un mail

```
Quiero un formulario de contacto para mi web con nombre, mail, teléfono y mensaje. Cuando alguien lo completa, me tiene que llegar un mail a [tu mail] con los datos, y la persona tiene que ver un mensaje de "gracias". Explicame qué servicio de envío de mails conviene usar, qué cuenta tengo que crear y dónde va la clave, sin pegarla en el código.
```

**Qué esperar.** El formulario y la conexión con un servicio de envío de mails. Vas a tener que crear una cuenta en ese servicio y copiar una clave: Claude te dice dónde ponerla (en el archivo `.env`, que nunca se sube a internet).

**Cómo seguir.** Mandá un mensaje de prueba y fijate que llegue (revisá también la carpeta de spam). Después podés pedir que se guarde una copia de cada mensaje en una planilla.

## 3. Ordenar y renombrar archivos

```
Tengo una carpeta con [fotos / facturas / documentos] desordenados y subí una copia de algunos al repositorio, en la carpeta [nombre de la carpeta]. Quiero un script que los ordene en carpetas por [fecha / cliente / tipo] y les ponga nombres con este formato: [ejemplo de nombre]. Primero hacé una prueba sobre esa copia y mostrame qué cambiaría antes de mover nada.
```

**Qué esperar.** Claude primero te muestra la lista de cambios que haría, sin tocar nada. Recién con tu "sí" los aplica, y siempre sobre la copia.

**Cómo seguir.** Revisá la copia ordenada. Si está bien, pedí que te explique cómo usarlo con la carpeta completa.

---

## Cuando algo no sale

- **"No anda" no alcanza.** Copiá el mensaje de error completo o describí qué esperabas y qué pasó.
- **Si Claude dice "listo", pedí la prueba.** "Mostrame que funciona" es un pedido válido siempre.
- **Si te perdiste**, preguntá: "Resumime en 5 líneas qué hicimos hasta ahora y qué falta".
- **Si querés volver atrás**, pedí: "Volvé a la última versión que funcionaba". Cada avance queda guardado en GitHub.

Los otros 7 pedidos (web de servicios, app de turnos, planilla, bot de preguntas frecuentes, agente para tareas repetitivas, tablero y catálogo) vienen en la [versión completa](https://www.gabiuccello.com/framework/).
