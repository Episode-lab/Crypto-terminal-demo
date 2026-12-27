# Crypto Terminal Demo

[![Live demo](https://img.shields.io/badge/live-demo-E8761F)](https://episode-lab.github.io/Crypto-terminal-demo/)
![Platform: Telegram Mini App](https://img.shields.io/badge/Platform-Telegram_Mini_App-26A5E4)
![Markets: futures | spot](https://img.shields.io/badge/Markets-futures_%7C_spot-lightgrey)
![Languages: EN | RU](https://img.shields.io/badge/languages-EN_%7C_RU-blue)

**Crypto Terminal es una herramienta SaaS para traders de criptomonedas.** Usted introduce un ticker, elige un horizonte temporal y pulsa **SCAN**. El terminal calcula un setup de trading listo, con zona de entrada, objetivos, stop y un segundo escenario, y lo muestra en un gráfico. Funciona dentro de Telegram. No se instala nada.

**Setups listos para comunidades.** Crypto Terminal ofrece setups de trading listos. Se puede integrar en cualquier comunidad como un bot diario o como un bot que publica según un horario. La integración se hace por acuerdo.

**Plataforma:** Telegram Mini App + backend de servidor (Python, FastAPI, PostgreSQL, Docker) + código de cliente (JavaScript, HTML, CSS). Los detalles están en [Tecnologías utilizadas](#tecnologías-utilizadas). La versión completa solo está disponible por acuerdo. Contacto: **epiai.lab [at] gmail.com**.

**[▶ Abrir el terminal: ir al gráfico](https://episode-lab.github.io/Crypto-terminal-demo/)**

[English](README.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Türkçe](README.tr.md) · **Español**

Parte de [Episode Lab](https://episode-lab.github.io)

> **Aviso legal.** Crypto Terminal es una herramienta de análisis. Su resultado no es asesoramiento financiero ni una promesa de beneficio. Operar con criptomonedas conlleva un riesgo alto, incluida la pérdida de capital. La demo en vivo de esta página usa **datos aleatorios**, no señales reales. Usted usa el producto bajo su propio riesgo.

[![Crypto Terminal: tarjeta de resultado y gráfico. Haga clic para abrir el terminal.](docs/img/terminal-results.png)](https://episode-lab.github.io/Crypto-terminal-demo/)

## Capturas de pantalla

Capturas de pantalla del terminal en funcionamiento (modo de prueba, tamaño de teléfono): formulario de entrada, gráfico, análisis y resumen algorítmico.

<p><img src="docs/img/real-1-form.png" width="24%" alt="Formulario del terminal"> <img src="docs/img/real-2-chart.png" width="24%" alt="Gráfico"> <img src="docs/img/real-3-analysis.png" width="24%" alt="Análisis"> <img src="docs/img/real-4-summary.png" width="24%" alt="Resumen algorítmico"> </p>

La página de la demo en vivo usa datos aleatorios. Estas capturas de pantalla muestran la interfaz real del terminal.

## Qué tipo de producto es

Crypto Terminal es un **producto SaaS autosuficiente**. Vive por completo dentro de Telegram como una aplicación de Telegram (Mini App). Se vende solo:

- Acepta pagos automáticamente, en **criptomoneda** y en **Telegram Stars**.
- Mantiene sus propias cuentas de usuario: saldo, recargas e historial de escaneos.
- No requiere trabajo manual del propietario para vender el acceso y atender a los usuarios.

## Objetivo

Leer gráficos, libros de órdenes e indicadores a mano lleva horas. Crypto Terminal reduce esta rutina a un solo escaneo. El objetivo es ahorrar tiempo al trader y dar un plan de trading claro y estructurado, con el riesgo a la vista, para que el trader pueda tomar la decisión.

## Cómo usarlo

1. Abra el terminal en Telegram.
2. Escriba un ticker, por ejemplo BTC.
3. Elija Quick analysis o Deep analytics.
4. Elija Scalp, Intraday, Swing o largo plazo.
5. Pulse **SCAN** y lea el setup en el gráfico: zona de entrada, objetivos, stop, escenario alternativo.
6. Cambie entre las vistas **Lines** y **Box** si lo necesita.

## Qué hace

| Paso | Qué hace usted | Qué obtiene |
|---|---|---|
| 1. Activo | Escriba un ticker, por ejemplo BTC, XRP, SUN. El terminal añade USDT por sí mismo. | Un mercado de futuros o spot para el activo. Todos los modos de futuros y spot están disponibles. |
| 2. Modo | Quick analysis (0.5 crédito, unos 50 centavos) o Deep analytics (1.0 crédito, unos 1 dólar). | Quick: un resumen breve para la criptomoneda. Deep: el resumen completo con gráfico, setup y explicación escrita. |
| 3. Horizonte | Scalp (1–5 min), Intraday (15 min–1 h), Swing (4 h–1 día) o largo plazo. | Un setup que se ajusta a su estilo. |
| 4. Escaneo | Pulse **SCAN**. | Zona de entrada, tres objetivos, stop, probabilidad, escenario alternativo. |

## Partes principales

| Parte | Detalles |
|---|---|
| Núcleo cuantitativo | Análisis multitemporal, volumen y flujo, divergencias de osciladores, zonas de liquidez, volatilidad (ATR), exponente de Hurst, índice de miedo y codicia. |
| Filtro macro | El resultado tiene en cuenta el contexto de Bitcoin y Ethereum. |
| Dos vistas | **Lines** para órdenes limitadas. **Box** muestra la relación riesgo/beneficio de un vistazo. |
| Comprobación del ticker | El terminal comprueba el ticker con los mercados USDT de grandes exchanges. Un ticker incorrecto no cuesta créditos. |
| Créditos | Usted paga solo los escaneos terminados. El saldo y la recarga están en el perfil. |
| Pago | Automático. Telegram Stars o criptomoneda. |
| Cuentas de usuario | El terminal guarda el saldo y el historial de cada usuario. |
| Soporte | Asistente de IA dentro de la aplicación. |
| Idiomas | Inglés y ruso. |

## Demo en vivo

La [página de demostración](https://episode-lab.github.io/Crypto-terminal-demo/) muestra cómo funciona el terminal y qué aspecto tiene su resultado: el formulario, el gráfico, el análisis y el resumen. El **backend no está conectado**. La demo no tiene lógica de estrategia, ni desarrollo de estrategia único, ni evaluación de la probabilidad de los movimientos de los activos. Todos los datos son **aleatorios** y se construyen en torno al precio actual de BTC. La página se hizo para una transmisión de YouTube. El selector EN y RU está en la esquina superior derecha.

## Tecnologías utilizadas

| Capa | Tecnología |
|---|---|
| Cliente | Telegram Mini App (HTML, CSS, JavaScript), gráficos de TradingView |
| Backend | Python, FastAPI |
| Datos | PostgreSQL |
| Despliegue | Docker, nginx |
| Pagos | Telegram Stars y pagos con criptomonedas (automáticos) |
| IA | Modelo de lenguaje mediante OpenRouter para la explicación escrita y el asistente |
| Datos de mercado | API públicas de exchanges |

## Estado: abierto a la conversación

El código está **listo y en trabajo activo**. **Todavía no está publicado**. Invitamos a especialistas a hablar de él con nosotros. Juntos podemos mejorar el producto y lanzarlo.

Buscamos:

- desarrolladores (Python, Telegram Mini Apps);
- especialistas en cuantitativo y trading;
- socios que quieran comprar, licenciar o codesarrollar el producto.

## Contacto

Esta página es un resumen breve. Los detalles completos **no se publican aquí**: el bot de Telegram, el servidor, el código fuente, el acceso y los precios. Para conversar, escriba a **epiai.lab [at] gmail.com**.

## Licencia

Todos los derechos reservados. La página de demostración se publica para su consulta.

> **Sobre la traducción.** Esta página fue traducida por un modelo de IA y puede contener errores. Si encuentra un error, escriba a epiai.lab [at] gmail.com o [abra una incidencia en GitHub](https://github.com/Episode-lab/Crypto-terminal-demo/issues) e indique dónde está.
