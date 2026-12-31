# J.A.R.V.I.S — habla con tu ordenador

Un asistente de voz en español para Windows 11. Le hablas o le escribes, te contesta en voz alta y hace cosas en tu ordenador: abre programas, mira tu pantalla, pone alarmas, busca en internet y te prepara una presentación.

Es gratis. Para conversar con él hace falta una clave de IA, también gratis, que sacas tú en unos minutos.

**[Descargar la última versión](../../releases/latest)** (el archivo que empieza por `Instalar-JARVIS`)

![La pantalla de J.A.R.V.I.S: la esfera en el centro, la conversación a la izquierda, y el tiempo y el precio de la luz a la derecha](imagenes/pantalla.jpg)

<sub>Captura con datos de ejemplo.</sub>

## Qué sabe hacer

| | |
|---|---|
| **Hablar contigo** | Di «Jarvis» y lo que quieras. Con «Hablar» es como una llamada: en directo, sin cascos, y le puedes cortar (con la clave de Gemini). Habla con una voz en español de Microsoft. |
| **Manejar el ordenador** | Abre y cierra programas, coloca ventanas, cambia el volumen y el brillo. Si le das permiso, usa el ratón y el teclado por ti. |
| **Ver tu pantalla** | «¿Qué pone aquí?» o «avísame cuando acabe la descarga». Solo mira cuando se lo pides. |
| **Buscar en internet** | Lee páginas web y te lo cuenta diciendo de dónde lo saca. |
| **Saber qué pasa ahora** | Noticias, el tiempo, tráfico, aviones, terremotos, fútbol, bolsa, bitcoin y el precio de la luz. |
| **Llevarte el día** | Alarmas, recordatorios, calendario, tareas y lista de la compra. |
| **Crear cosas** | Presentaciones, trabajos en Word con sus fuentes, webs, dibujos, imágenes y modelos en 3D. Luego los corriges hablando. |
| **Ayudarte en clase** | Graba la clase, la pasa a texto y te deja un resumen en Word con las tareas y las fechas. Pídeles permiso tú antes: en clase hace falta. |
| **Leer tus mensajes** | Los WhatsApp que te avisa Windows y el Gmail sin leer, si lo enciendes. Si eliges que los mire una IA de internet, los resume y te propone respuesta. Nunca envía nada sin tu sí. |
| **Recordar** | Lo que le cuentas de ti. «¿Qué sabes de mí?» te lo enseña, y con «olvida…» deja de usarlo. |

Antes de enviar o comprar nada, y antes de mover o borrar tus archivos, pregunta. Para pararlo en cualquier momento, di «para» o pulsa la tecla Pausa.

Dentro, en **Ajustes, Sistema, Cómo funciono**, sale la lista entera, con lo que va y lo que no en tu ordenador.

![El mapa «Cómo funciono»: cada cosa que hace, con un punto verde, ámbar o rojo](imagenes/mapa.jpg)

## Qué necesitas

- **Windows 11.** En Windows 10 debería funcionar, pero no está probado.
- **Internet** y unos **3 GB libres** en el disco.
- **Micrófono**, si quieres hablarle. Si no, se le puede escribir.
- **Una clave gratis de Groq o de Gemini.** Cada persona usa la suya: no la compartas.

Sin clave también funciona para lo sencillo: alarmas, calendario, cuentas, el tiempo, las noticias o abrir programas. Lo que no puede es conversar ni crear cosas.

## Cómo se instala

1. Entra en **[la última versión](../../releases/latest)** y baja el archivo que empieza por **`Instalar-JARVIS`**. Los demás no los necesitas.
2. Ábrelo. Windows te avisará de que no conoce el programa (mira aquí abajo).
3. Espera un minuto más o menos. Se instala y se abre solo. No hace falta ser administrador.
4. Saca tu clave gratis:
   - **Groq** (la más rápida para hablar): [console.groq.com/keys](https://console.groq.com/keys)
   - **Gemini** (para las llamadas, ver la pantalla y crear cosas): [aistudio.google.com/apikey](https://aistudio.google.com/apikey)
5. Dentro de J.A.R.V.I.S, ve a **Ajustes, Claves**, pégala y pulsa **Guardar** y **Probar**.

Con una clave basta. Con las dos va mejor: cuando una se queda sin cupo, sigue la otra. Mira en cada web la edad mínima para tener cuenta.

### El aviso azul de Windows

Sale porque el programa **no lleva firma digital**, que se paga, y lo usa poca gente. Windows no dice que sea malo: dice que no lo conoce.

- Si lo has bajado de esta página: **Más información** y después **Ejecutar de todas formas**.
- Si te ha llegado por otro sitio, no lo abras.
- Si lo bloquea el **Control inteligente de aplicaciones** y no deja seguir, para ahí. No apagues esa protección: en ese ordenador, de momento, no se puede instalar.
- Si lo aparta tu antivirus, no le pongas una excepción. Cuéntalo en [Issues](../../issues) con el nombre que le haya dado.

## Tu privacidad

J.A.R.V.I.S no tiene servidores propios: quien lo hace no recibe nada de lo que dices ni de lo que guardas. Pero para pensar usa inteligencias artificiales de internet, así que algunas cosas sí salen de tu ordenador.

**Se queda en tu ordenador**
- Tus claves, los ajustes, los recuerdos, la conversación, el calendario y las alarmas. Las claves se guardan sin cifrar: quien pueda entrar en tu usuario de Windows puede verlas.
- Lo que se habla cerca del micrófono sin decir «Jarvis». Su nombre lo reconoce sin internet. En el **modo atento** no hace falta decirlo, y entonces cuenta todo lo que oiga; se apaga solo a los 90 segundos de silencio.

**Sale a internet**
- Lo que le dices y los recuerdos que tienen que ver, hacia la IA que te conteste (Groq, Google o la que pongas).
- El audio de lo que le dices, hacia Groq, si has puesto su clave. Sin ella lo pasa a texto tu ordenador, más despacio. En una llamada, el audio va a Google.
- El audio de las clases que grabes, también hacia Groq si está su clave, y el texto, hacia la IA que lo resume. Ahí hay voces de otra gente: tenlo en cuenta.
- Las fotos y los archivos que le enseñas, hacia la IA que los mire.
- Tu pantalla, solo cuando le pides que la mire, la vigile o la maneje.
- Las búsquedas, hacia la web de cada cosa. Si no le dices tu ciudad, para el tiempo la calcula por tu conexión.
- Tus mensajes, solo si los enciendes y eliges que los resuma una IA de internet.
- Lo que te contesta en voz alta pasa por Microsoft, que es quien le pone la voz.
- De vez en cuando mira en GitHub si hay una versión nueva. No manda nada tuyo.

Cada servicio tiene sus propias condiciones. No le digas contraseñas ni le enseñes papeles privados.

## Cómo se actualiza

Lo hace él. Cuando hay una versión nueva, la campana se pone naranja y te dice qué trae. Pulsa **Actualizar** y luego **Reiniciar ahora**. Si no pulsas, no se baja nada, y si la nueva no arranca, vuelve a la que tenías.

**¿Tienes la 11.1 o una anterior?** Esas no se actualizan solas: baja el instalador una vez, como si fuera nuevo. Tus recuerdos, tus claves y tus comandos siguen ahí.

## Cómo se quita

1. Apágalo con el botón rojo de abajo a la derecha.
2. Borra la carpeta `%LOCALAPPDATA%\Programs\JARVIS` (pega esa dirección en la barra del Explorador) y el icono del escritorio y del menú de inicio.
3. Para borrar también tus datos, borra `%LOCALAPPDATA%\JarvisDesktop` y la carpeta `JARVIS` de Documentos o de tu carpeta de usuario. Ahí están tus claves, tus recuerdos y todo lo que te ha creado: guarda antes lo que quieras conservar.

Puede que queden también las piezas que se bajó de internet, en `%LOCALAPPDATA%\ms-playwright` y `%USERPROFILE%\.cache\huggingface`. Bórralas solo si no usas otros programas que las compartan.

## Lo que todavía no hace, o no va fino

- No hay versión para el móvil ni avisa en él.
- Las alarmas solo suenan si está abierto.
- Las claves gratis tienen un cupo al día. Si se acaba, vuelve al cabo de unas horas.
- Con la tele puesta le cuesta más oírte, y a veces no te entiende a la primera.
- Puede equivocarse. Repasa lo que te cree antes de entregarlo o publicarlo.
- Para enviar mensajes usa WhatsApp Web con tu cuenta, algo que WhatsApp no permite oficialmente. Úsalo solo con tus contactos.
- Los mejores modelos 3D salen con [Blender](https://www.blender.org/), que es gratis y se instala aparte. Sin él son más sencillos.

## Sobre el proyecto

Aquí solo están las descargas: el código es privado. Las piezas de otras personas que lleva dentro van con sus licencias, en la carpeta del programa. El que crea la voz y abre los vídeos es un programa aparte con licencia GPL-3 y su código al lado.

Es un proyecto de aficionado, sin relación con Marvel.
