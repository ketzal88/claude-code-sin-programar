<p align="center">
  <a href="https://www.gabiuccello.com/framework/"><img src=".github/assets/hero.svg" alt="Kit Construí con IA: alguien le pide a Claude una landing con botón de WhatsApp y Claude responde que la creó, la probó en pantalla de celular y la subió a GitHub sin claves en el código." width="100%"></a>
</p>

# Claude Code sin programar: muestra gratis del Kit Construí con IA

**El Kit Construí con IA es un conjunto de reglas y controles para que personas que no saben programar construyan webs, apps y automatizaciones pidiéndoselas a la IA en palabras. La versión completa funciona con Claude y con ChatGPT (Codex); esta muestra está armada para Claude Code, el asistente de Anthropic que escribe programas. Con el kit, Claude prueba lo que hace antes de decir "listo", no sube claves a GitHub, guarda cada avance y pregunta antes de pagar, publicar o borrar.** Este repositorio es una muestra gratuita y parcial: trae un `CLAUDE.md` de ejemplo, dos reglas y 3 de los 10 pedidos de la versión completa. Lo creó Gabi Uccello, fundador de la agencia Worker.

**[Conseguí la versión completa en gabiuccello.com/framework →](https://www.gabiuccello.com/framework/)**

---

## ¿Se puede usar Claude Code sin saber programar?

Sí. Claude Code se usa desde la sección **Code** de la app de Claude: escribís en palabras lo que querés ("una landing con botón de WhatsApp") y Claude crea los archivos. El problema para quien no programa es otro: saber si lo que hizo funciona, que no publique una contraseña por error y no perder el trabajo entre sesiones. Para eso están las reglas del kit.

## ¿Cómo funciona el Kit Construí con IA?

<p align="center"><img src=".github/assets/flujo.svg" alt="Tres pasos: lo pedís en palabras, Claude lo prueba y te dice qué comprobó, y queda guardado en tu GitHub después de pasar el control de claves." width="100%"></p>

1. **Lo pedís en palabras.** Abrís tu proyecto en la app de Claude y escribís qué querés.
2. **Claude lo prueba.** Las reglas le piden comprobar que funciona y decirte qué probó y qué no.
3. **Queda guardado en GitHub.** Antes de subir, se revisa que no haya claves ni contraseñas en el código. Cada avance queda con historial, así podés volver atrás o seguir desde el celular.

## ¿Qué controles trae?

<p align="center"><img src=".github/assets/controles.svg" alt="Cuatro controles: prueba antes de listo, frena tus claves, guarda cada avance y te pregunta antes de pagar, publicar o borrar." width="100%"></p>

- **Prueba antes de "listo".** Cada resultado dice qué se comprobó y qué quedó sin comprobar. Está en esta muestra: [muestra/reglas/prueba-antes-de-listo.md](muestra/reglas/prueba-antes-de-listo.md).
- **Frena tus claves.** En la muestra es una regla que Claude tiene que cumplir: [muestra/reglas/claves-fuera-del-codigo.md](muestra/reglas/claves-fuera-del-codigo.md). En la versión completa, además, un control automático revisa cada subida a GitHub y la rechaza si encuentra algo que parece una clave.
- **Guarda cada avance.** Claude hace un commit por cada cambio que funciona. En la versión completa también lo sube a GitHub al cerrar, para que una sesión en la nube no pierda trabajo.
- **Te pregunta antes.** Crear cuentas, pagar, publicar o borrar archivos, siempre con tu "sí". Está en el [CLAUDE.md de ejemplo](muestra/CLAUDE.md).

## ¿Qué trae esta muestra?

| Archivo | Qué es |
|---|---|
| [muestra/CLAUDE.md](muestra/CLAUDE.md) | Instrucciones que Claude Code lee al empezar cada sesión: cómo hablarte, cuándo preguntarte y cómo trabajar. |
| [muestra/reglas/prueba-antes-de-listo.md](muestra/reglas/prueba-antes-de-listo.md) | Los seis estados con los que Claude tiene que reportar un resultado, de "sin verificar" a "con efecto". |
| [muestra/reglas/claves-fuera-del-codigo.md](muestra/reglas/claves-fuera-del-codigo.md) | Dónde van las claves y qué hacer si una se filtra. |
| [muestra/PEDIDOS.md](muestra/PEDIDOS.md) | 3 pedidos para copiar y pegar: landing, formulario que te manda un mail y ordenar archivos. |

## ¿Cómo uso la muestra?

1. Creá un repositorio en GitHub para tu proyecto y conectalo en la app de Claude, sección **Code**.
2. Copiá `muestra/CLAUDE.md` a la raíz de tu proyecto y la carpeta `muestra/reglas/` como `reglas/`.
3. Abrí una sesión y pegá uno de los pedidos de [muestra/PEDIDOS.md](muestra/PEDIDOS.md), con tus datos entre los corchetes.
4. Cuando Claude diga "listo", fijate que te diga qué probó. Si no lo dice, pedile: "Mostrame que funciona".

## ¿Qué diferencia hay entre la muestra y la versión completa?

| | Muestra (este repositorio) | Versión completa |
|---|---|---|
| `CLAUDE.md` para no programadores | Ejemplo mínimo | Configurado en tu copia, con el proyecto listo |
| Reglas | 2, en español | Las 14 reglas del núcleo del kit |
| Control automático de claves antes de subir a GitHub | No (solo la regla) | Sí |
| Subida a GitHub al cerrar cada sesión | No | Sí |
| Pedidos para copiar y pegar | 3 | 10 |
| Copia privada en GitHub lista para la app de Claude | No | Sí |
| Guía paso a paso para instalar y arrancar solo (cuenta de GitHub, conexión, primer pedido, qué hacer si algo se traba) | No | Sí |
| Sesión 1:1 de 1 hora | No | Opcional: USD 50 si la sumás al comprar, USD 150 suelta |
| Funciona con ChatGPT (Codex) | No, está armada para Claude | Sí; algunos controles se activan a mano |
| Actualizaciones | No | 6 meses |

La versión completa cuesta USD 50 en un solo pago, o $82.500 por Mercado Pago. La instalación y el trabajo los hacés por tu cuenta, con la guía y con tu IA: no hace falta ninguna llamada. Si querés armar un plan con alguien, al comprar podés sumar una sesión 1:1 de 1 hora por USD 50 (suelta cuesta USD 150). La suscripción a Claude (plan Pro o superior) o a ChatGPT no está incluida.

**[Ver la versión completa →](https://www.gabiuccello.com/framework/)**

## Preguntas frecuentes

### ¿Qué es el Kit Construí con IA?

Es un conjunto de reglas y controles que vienen adentro de tu proyecto para que la IA trabaje con orden: que pruebe, que no publique claves, que guarde cada avance y que pregunte antes de lo importante. Está pensado para personas que no programan.

### ¿Tengo que saber programar?

No. Trabajás desde la app de Claude escribiendo en palabras lo que querés. Las reglas le indican a Claude que te hable sin jerga y que te explique cada paso que tengas que hacer vos.

### ¿Qué necesito para empezar?

Una cuenta de Claude con plan Pro o superior, una cuenta gratuita de GitHub y la app de Claude. Desde la sección **Code** de la app abrís tu proyecto; después podés seguir desde el celular.

### ¿Funciona con ChatGPT?

La versión completa sí, con Codex, la herramienta de ChatGPT para construir. Las reglas y los pedidos son los mismos que en Claude; algunos controles se activan a mano. Esta muestra está armada para Claude.

### ¿Alcanza con la muestra?

Alcanza para ver cómo trabaja Claude con estas reglas y para un primer proyecto chico. La versión completa suma el control automático de claves, las 14 reglas del núcleo, los 10 pedidos, la copia privada lista para usar y la guía para instalar y arrancar solo. La sesión 1:1 es opcional.

### ¿El Kit Construí con IA es un producto de Anthropic o de OpenAI?

No. Es un producto independiente. Claude Code es de Anthropic, ChatGPT y Codex son de OpenAI, y cada uno tiene sus propias condiciones de uso.

### ¿Lo que construyo es mío?

Sí. Lo que construís con la muestra o con la versión completa es tuyo y lo podés usar como quieras, incluso venderlo. Las condiciones de la muestra están en [LICENSE.md](LICENSE.md).

---

## In English

**This is a free, partial sample of Kit Construí con IA ("Build with AI Kit"), a set of rules and guards that lets people who cannot code build websites, apps and automations by asking an AI in plain words.** The full version works with Claude and ChatGPT (Codex); this sample is set up for Claude Code. It includes an example `CLAUDE.md`, two rules (test before saying "done", keep secrets out of the code) and 3 copy-paste prompts, all in Spanish. The full version (Spanish) adds an automatic secret scan before every push, the 14 core rules, 10 prompts, a private GitHub copy and a self-serve step-by-step guide (USD 50). An optional 1-hour 1:1 session is USD 50 when added at checkout, USD 150 on its own: [gabiuccello.com/framework](https://www.gabiuccello.com/framework/).

<p align="center"><a href="https://www.gabiuccello.com/framework/"><b>Conseguí el Kit Construí con IA →</b></a></p>
