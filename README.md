# Host para bot Discord gratis: ¿de verdad se mantiene 24/7, cuánto cuesta el primer año y cuándo el plan gratuito deja de servirte? (tabla de planes, límites reales y alternativas sin renovación)

El plan gratuito de Bot-Hosting.net da **256 MB de RAM, 25 % de CPU, 512 MB de disco y un solo despliegue**, sin tarjeta y sin suspensión por inactividad. Un bot de slash commands escrito con discord.js o discord.py cabe ahí y se mantiene conectado las 24 horas, con reinicio automático si el proceso se cae. A cambio, ese plan hay que renovarlo a mano cada 4 días desde el panel.

Cuando el bot crece (varios servidores, base de datos, o está escrito en Java) el gratuito se queda corto. El primer nivel de pago arranca en **2,29 US$/mes**; el que cubre un bot en producción sin apuros es Starter+, a **3,39 US$/mes** o **33,90 US$/año**.

> **Decisión en 20 segundos:** para probar o para un bot pequeño, empieza gratis y ponte un recordatorio cada 4 días. Si el bot ya está en servidores de otras personas, Starter+ (2 GB de RAM, 100 % de CPU, 4 despliegues, copia cada 15 minutos) sale a 33,90 US$ al año si pagas anual.
> 👉 [Crear la cuenta gratis y desplegar el bot](https://bot-hosting.net/es/login?aff=vipgo)

## Todos los planes, de un vistazo

La página de precios muestra seis niveles con nombre: uno gratuito, tres de pago con recursos fijos y dos que se configuran a medida. Los recursos de cada plan son una bolsa compartida entre todos sus despliegues, así que un plan de 8 GB con 12 despliegues no da 8 GB a cada uno.

| Plan | RAM / CPU | Disco | Despliegues | Copias de seguridad | Precio |
| --- | --- | --- | --- | --- | --- |
| Gratis | 256 MB / 25 % | 512 MB | 1 | cada hora, 24 h de historial | **0 US$**, sin tarjeta · [ empezar gratis](https://bot-hosting.net/es/login?aff=vipgo) |
| Starter | 1 GB / 50 % | — | 2 | — | desde **2,29 US$/mes** · [ ver Starter](https://bot-hosting.net/es/pricing?aff=vipgo) |
| Starter+ | 2 GB / 100 % | 8 GB | 4 | cada 15 min, 7 días | **3,39 US$/mes** o **33,90 US$/año** · [ activar Starter+](https://bot-hosting.net/start?tier=starter_plus&interval=month&aff=vipgo) |
| Pro | 8 GB / 250 % | 25 GB | 12 | cada minuto, 30 días | precio en la página de planes · [ ver Pro](https://bot-hosting.net/start?tier=pro&interval=month&aff=vipgo) |
| Enterprise | 20 GB / a medida | a medida | a medida | hasta 90 días | precio en la página de planes · [ ver Enterprise](https://bot-hosting.net/es/pricing?aff=vipgo) |
| Custom | 21 a 64 GB | a medida | a medida | hasta 90 días | se calcula por GB de memoria · [ configurar Custom](https://bot-hosting.net/es/pricing?aff=vipgo) |

Un guion significa que la página de precios no detalla ese dato para ese nivel. Los saltos que importan para un bot de Discord: Starter cuadruplica la RAM del plan gratuito y duplica el CPU por 2,29 US$/mes, y Starter+ añade un segundo par de despliegues y copias cada cuarto de hora.

## ¿El bot se duerme o se queda caído sin avisar?

No. Los contenedores son aislados, el plan gratuito no tiene suspensión por inactividad y el proceso se relanza solo cuando termina de forma inesperada. Ese es el punto que separa a un host de bots de una capa web gratuita: las capas web dormitan a los pocos minutos y, al hacerlo, cortan la conexión con el gateway de Discord.

La copia de seguridad del plan gratuito es cada hora con 24 horas de historial, algo poco habitual en un nivel de 0 US$. Sirve para deshacer un despliegue que rompió la base de datos; no sirve como archivo a largo plazo, porque a las 24 horas ese punto de restauración ya no está.

## La renovación cada 4 días: el detalle que decide si este host es para ti

Son unas 91 renovaciones al año. Si se pasa el plazo, el proyecto se suspende y, cuando el periodo de alojamiento expira sin renovar, el servidor se elimina. La propia empresa lo recuerda en sus términos: mantener una copia de los archivos es responsabilidad de quien aloja, el servicio no es un almacenamiento ni un respaldo.

> Si vas a pasar una semana sin abrir el panel, no elijas un plan que caduca cada 4 días. Es el único terreno donde el plan gratuito de este host se comporta peor que otras opciones gratuitas sin renovación.

Tres cosas quitan casi todo el riesgo: el código en un repositorio de Git (no solo en el contenedor), una exportación mensual de los archivos de datos, y un recordatorio recurrente en el calendario. Con eso, una renovación olvidada cuesta un despliegue, no el bot.

## Cuánto cuesta de verdad el primer año (y el segundo)

El plan gratuito cuesta 0 US$ y unas 91 renovaciones manuales. Starter, pagando mes a mes, son 27,48 US$ al año. Starter+ cuesta 40,68 US$ si pagas mes a mes, frente a **33,90 US$ con pago anual**: 6,78 US$ menos, el equivalente a los dos meses gratis que anuncia la página.

Los precios van sin impuestos y se muestran en dólares estadounidenses. Hay además precios por zona: el sistema decide tu zona según el país desde el que te registraste, desde el que te conectas y el de las tarjetas con las que has pagado, y aplica el más caro de ellos. Una VPN no baja el importe, solo puede subirlo.

El segundo año cuesta lo mismo que el primero mientras no cambies de plan, y ahí está la diferencia con los hosts que suben el precio tras el primer periodo: aquí no hay descuento de bienvenida que caduque, solo el ahorro de pagar anual.

## Cuánta RAM necesita tu bot (y dónde se rompe el plan gratuito)

Un bot de slash commands en discord.js o discord.py suele vivir cómodo en 256 MB; por eso el plan gratuito es suficiente para moderación, tickets, roles, avisos o niveles. Un bot en Java con JDA pide 512 MB o más desde el arranque, y los bots de música con varias reproducciones simultáneas suben rápido de consumo. Ahí el gratuito no llega: el primer nivel con 1 GB es Starter, y con 2 GB y el CPU completo, Starter+.

La página del bot muestra un gráfico de CPU y memoria de las últimas 24 horas. Míralo el primer día: si la memoria está pegada al límite, el bot empezará a reiniciarse en cuanto entre un servidor más.

## Herramientas que sí cambian el día a día

Más allá de RAM y disco, el plan gratuito incluye cosas que en otros hosts gratuitos son de pago o no existen: gestor de variables de entorno con los valores enmascarados, gestor de archivos y SFTP, despliegue desde GitHub en cada push, consola en vivo, métricas y servicio de puertos personalizados con IP estática.

En los planes de pago se suman las bases de datos con un clic (MySQL, PostgreSQL, MongoDB o Redis en el mismo proyecto), los comandos programados, Lavalink y Uptime Kuma como servicios de un clic, y un botón de «Ask AI» que lee la consola y explica en lenguaje llano por qué el bot no arranca. También hay CLI, API REST y servidor MCP para manejar la cuenta desde herramientas de código. Los entornos disponibles son Node, Python, Java, PHP, Go, Rust, C++, Lua y Bun, con plantillas de proyectos listos para desplegar sin escribir código.

## Cómo se compara con otros hosts gratuitos

Ninguno de estos servicios regala RAM infinita; la diferencia está en cuánto disco dan, si hay que renovar y qué se pierde al no pagar. Datos tomados de las páginas oficiales de cada uno.

| Servicio | RAM gratis | CPU gratis | Disco gratis | Renovación |
| --- | --- | --- | --- | --- |
| Bot-Hosting.net | 256 MB | 25 % | 512 MB | manual cada 4 días |
| FadeHost | 256 MB | 0,25 vCPU | 3 GB | ninguna |
| Nylix | 512 MB | 0,5 vCore | 5 GB NVMe | ninguna |
| Quaxly | 512 MB compartidos entre hasta 3 bots | no publicado | no publicado | ninguna |
| ACLClouds | 315 MB | 0,25 vCPU | 715 MB | manual cada 4 días |

Bot-Hosting.net gana en herramientas alrededor del bot (copias cada hora en el plan gratuito, despliegue desde repositorios privados, bases de datos y varias runtimes) y pierde en disco y en la molestia de renovar. Si lo que buscas es el máximo de RAM o disco sin tocar nada, FadeHost y Nylix ofrecen más espacio y cero renovaciones; si quieres varios bots pequeños gratis a la vez, Quaxly permite hasta tres compartiendo 512 MB.

## Cuándo este host no es la respuesta

- **No quieres renovar nunca.** Con 91 renovaciones anuales, el plan gratuito es incompatible con un bot que debe olvidarse. Pasa a un plan de pago o elige un host sin caducidad.
- **Tu bot está en Java.** Necesita 512 MB o más; el gratuito no llega.
- **Necesitas más de 512 MB de disco.** Un bot con muchas dependencias, recursos o una base de datos local se queda justo.
- **Quieres tres bots gratuitos a la vez.** Aquí el plan gratuito es un despliegue por cuenta; para varios bots hay que pagar.

## Cómo desplegar el bot, paso a paso

1. Crea la cuenta sin tarjeta y confirma el correo.
2. Crea un proyecto y elige runtime (Node, Python, Java…) o una plantilla ya hecha.
3. Conecta el repositorio de GitHub o sube los archivos por el gestor del panel.
4. Añade el token como variable de entorno, nunca en el código. Queda enmascarado y el bot lo lee como `process.env.DISCORD_TOKEN` o `os.environ["DISCORD_TOKEN"]`.
5. Pulsa desplegar y sigue el arranque en la consola en vivo. Si el bot entra en bucle de reinicio, el diagnóstico del panel suele señalar la causa: token inválido o un intent privilegiado sin activar en el portal de Discord.
6. Vuelve al panel cada 4 días y renueva.

## Preguntas frecuentes

**¿Hace falta tarjeta para el plan gratuito?** No. El plan gratuito se crea sin tarjeta y se renueva a mano cada 4 días.

**¿Puedo alojar un bot de música?** Sí, y en el plan gratuito hay espacio para probarlo. Para un bot que reproduce en varios servidores a la vez, la memoria del nivel gratuito se queda corta y conviene Starter o superior.

**¿Se puede desplegar desde un repositorio privado?** Sí, conectando GitHub desde el panel. El código se descarga en cada despliegue.

**¿Qué pasa si el bot se cae a las 3 de la mañana?** Se reinicia solo. Si el fallo se repite, el diagnóstico del panel y las copias cada hora permiten volver a un estado anterior.

**¿Hay descuento en el primer pago?** La documentación oficial describe un 30 % de descuento en el primer pago para quien se registra con un enlace o código de referido, y códigos de campaña que se aplican en el momento del pago. No se acumulan entre sí.

**¿Puedo cambiar de plan más adelante?** Sí, desde el panel, y el cambio de mensual a anual se aplica al momento; de anual a mensual, al terminar el año ya pagado.

## Qué plan te toca y qué comprobar antes de pagar

Si el bot es pequeño, atiende uno o dos servidores y no te importa renovar: plan gratuito, 0 US$, y ya está. Si el bot da servicio a otros o guarda datos que no puedes perder, Starter+ a 33,90 US$/año es el punto donde desaparece la renovación cada 4 días y aparecen 2 GB, el CPU completo y cuatro despliegues para separar producción de pruebas. Un bot en Java, o uno con música en varios servidores, empieza directamente en Starter. Solo con cuatro bots o más, o con 8 GB de necesidad real, tiene sentido mirar Pro.

Antes de pagar, comprueba tres cosas: el importe que te muestra el checkout en tu zona y moneda (los precios de la tabla van sin impuestos y en dólares), si te interesa anual frente a mensual, y si el plan que eliges incluye los despliegues que necesitas, porque la memoria del plan se reparte entre todos ellos.

👉 [Empezar gratis en Bot-Hosting.net y desplegar el primer bot](https://bot-hosting.net/?aff=vipgo)
