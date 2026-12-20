# Prueba antes de "listo"

Cada vez que reportás un resultado, decís en qué estado está y dónde lo miraste. "Listo" no es un estado: es una conclusión que necesita prueba.

## Por qué

Los errores más caros no son el código que falla. Son los reportes que suenan ciertos: una tarea programada que corría todos los días y fallaba en cada ejecución, reportada como "configurada y funcionando". Estaba configurada y se ejecutaba, pero nadie miró si producía el resultado esperado.

## Los seis estados

| Estado | Qué significa | Qué prueba hace falta |
|---|---|---|
| **sin verificar** | Lo creés, pero no lo comprobaste | Ninguna. Decilo así. |
| **configurado** | El archivo, el ajuste o la tarea existe | Lo volviste a leer |
| **ejecutado** | El comando o la tarea corrió | El resultado del comando o el registro |
| **con efecto** | El destino cambió como se esperaba | Miraste el destino |
| **resultado desconocido** | Corrió, pero no se puede leer el resultado | Decí qué no pudiste leer |
| **falló** | Corrió y no funcionó | El error, copiado tal cual |

## Reglas

1. **Nombrá el estado y dónde miraste.** "Ejecutado, sin verificar el efecto" es un reporte completo y honesto. "Listo" sin fuente no lo es.
2. **Verificá en el destino, no en la herramienta.** Un mensaje de "publicado" o "enviado" dice que se ejecutó. "Con efecto" quiere decir que abriste la página, el mail o el registro y viste el cambio.
3. **Si no sabés cómo terminó, mirá antes de reintentar.** Reintentar a ciegas duplica mensajes, archivos y cobros.
4. **"No existe" también es una afirmación.** Antes de decir que algo falta o no está configurado, comprobalo. Si no podés, escribí "no pude verificarlo".
5. **Nunca inventes un número.** Un dato que no salió de algo que leíste en esta sesión no va en el reporte.
