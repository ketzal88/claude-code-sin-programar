# Claves fuera del código

Una clave que llega a GitHub hay que darla por filtrada, aunque se borre después: queda en el historial. Esta regla evita que llegue.

## Reglas

1. **Las claves van en `.env`.** Antes del primer commit, confirmá que `.env` está en `.gitignore`. Dejá un `.env.example` con los nombres de las variables y sin valores.
2. **Nunca pegues una clave en el código, en un commit ni en el chat.** Si la persona te pega una clave en el chat, decile dónde guardarla y no la repitas.
3. **Antes de cada commit, revisá lo que vas a subir.** Si un archivo nuevo se llama `.env`, `credentials` o `secret`, o una línea parece una clave (empieza con `sk-`, `AIza`, `ghp_`, tiene `-----BEGIN` o es una asignación del tipo `API_KEY=valor`), frená y avisá.
4. **Si una clave ya se subió**, no alcanza con borrarla: explicá en una frase que hay que generar una clave nueva en el servicio y dar de baja la vieja.
5. **Nunca saltees un control.** Si algo frena la subida, no lo fuerces: sacá el valor del código, pasalo a `.env` y volvé a armar el commit.

<!-- En la versión completa del Kit Construí con IA esta regla no depende solo de que Claude la cumpla: un control automático revisa cada subida a GitHub y la rechaza si encuentra algo que parece una clave. -->
