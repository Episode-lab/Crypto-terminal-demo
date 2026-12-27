# Crypto Terminal Demo

[![Live demo](https://img.shields.io/badge/live-demo-E8761F)](https://episode-lab.github.io/Crypto-terminal-demo/)
![Platform: Telegram Mini App](https://img.shields.io/badge/Platform-Telegram_Mini_App-26A5E4)
![Markets: futures | spot](https://img.shields.io/badge/Markets-futures_%7C_spot-lightgrey)
![Languages: EN | RU](https://img.shields.io/badge/languages-EN_%7C_RU-blue)

**Crypto Terminal ist ein SaaS-Werkzeug für Krypto-Trader.** Sie geben einen Ticker ein, wählen einen Zeithorizont und drücken **SCAN**. Das Terminal berechnet ein fertiges Trade-Setup mit Einstiegszone, Zielen, Stop und einem zweiten Szenario und zeigt es in einem Chart. Es läuft innerhalb von Telegram. Sie installieren nichts.

**Fertige Setups für Communities.** Crypto Terminal liefert fertige Trade-Setups. Es kann in jede Community als täglicher Bot oder als Bot integriert werden, der nach Zeitplan postet. Die Integration erfolgt nach Vereinbarung.

**Plattform:** Telegram Mini App + Server-Backend (Python, FastAPI, PostgreSQL, Docker) + Client-Code (JavaScript, HTML, CSS). Einzelheiten stehen unter [Technischer Aufbau](#technischer-aufbau). Die Vollversion ist nur nach Vereinbarung erhältlich. Kontakt: **epiai.lab [at] gmail.com**.

**[▶ Das Terminal öffnen: zum Chart](https://episode-lab.github.io/Crypto-terminal-demo/)**

[English](README.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · **Deutsch** · [Français](README.fr.md) · [Türkçe](README.tr.md) · [Español](README.es.md)

Teil von [Episode Lab](https://episode-lab.github.io)

> **Haftungsausschluss.** Crypto Terminal ist ein Analysewerkzeug. Seine Ausgabe ist keine Finanzberatung und kein Gewinnversprechen. Der Handel mit Kryptowährungen birgt ein hohes Risiko, einschließlich des Verlusts von Kapital. Die Live-Demo auf dieser Seite verwendet **Zufallsdaten**, keine echten Signale. Sie nutzen das Produkt auf eigenes Risiko.

[![Crypto Terminal: Ergebniskarte und Chart. Klicken Sie, um das Terminal zu öffnen.](docs/img/terminal-results.png)](https://episode-lab.github.io/Crypto-terminal-demo/)

## Screenshots

Screenshots des funktionierenden Terminals (Testmodus, Smartphone-Größe): Eingabeformular, Chart, Analyse und algorithmische Zusammenfassung.

<p><img src="docs/img/real-1-form.png" width="24%" alt="Terminal-Formular"> <img src="docs/img/real-2-chart.png" width="24%" alt="Chart"> <img src="docs/img/real-3-analysis.png" width="24%" alt="Analyse"> <img src="docs/img/real-4-summary.png" width="24%" alt="Algorithmische Zusammenfassung"> </p>

Die Live-Demo-Seite verwendet Zufallsdaten. Diese Screenshots zeigen die echte Oberfläche des Terminals.

## Was für ein Produkt es ist

Crypto Terminal ist ein **eigenständiges SaaS-Produkt**. Es lebt vollständig innerhalb von Telegram als Telegram App (Mini App). Es verkauft sich selbst:

- Es nimmt Zahlungen automatisch an, in **Kryptowährung** und in **Telegram Stars**.
- Es führt eigene Benutzerkonten: Guthaben, Aufladungen und Scan-Verlauf.
- Es braucht keine manuelle Arbeit des Eigentümers, um Zugang zu verkaufen und Benutzer zu betreuen.

## Ziel

Charts, Orderbücher und Indikatoren von Hand zu lesen, dauert Stunden. Crypto Terminal fasst diese Routine in einem Scan zusammen. Das Ziel ist, die Zeit des Traders zu sparen und einen klaren, strukturierten Handelsplan mit angezeigtem Risiko zu liefern, damit der Trader die Entscheidung treffen kann.

## Verwendung

1. Öffnen Sie das Terminal in Telegram.
2. Geben Sie einen Ticker ein, zum Beispiel BTC.
3. Wählen Sie Quick analysis oder Deep analytics.
4. Wählen Sie Scalp, Intraday, Swing oder langfristig.
5. Drücken Sie **SCAN** und lesen Sie das Setup im Chart: Einstiegszone, Ziele, Stop, alternatives Szenario.
6. Wechseln Sie bei Bedarf zwischen der Ansicht **Lines** und **Box**.

## Was es tut

| Schritt | Was Sie tun | Was Sie erhalten |
|---|---|---|
| 1. Asset | Geben Sie einen Ticker ein, zum Beispiel BTC, XRP, SUN. Das Terminal ergänzt USDT selbst. | Ein Futures- oder Spot-Markt für das Asset. Alle Futures- und Spot-Modi sind verfügbar. |
| 2. Modus | Quick analysis (0.5 Credit, etwa 50 Cent) oder Deep analytics (1.0 Credit, etwa 1 Dollar). | Quick: eine kurze Zusammenfassung für die Kryptowährung. Deep: die vollständige Zusammenfassung mit Chart, Setup und schriftlicher Erklärung. |
| 3. Horizont | Scalp (1–5 Min.), Intraday (15 Min.–1 Std.), Swing (4 Std.–1 Tag) oder langfristig. | Ein Setup, das zu Ihrem Stil passt. |
| 4. Scan | Drücken Sie **SCAN**. | Einstiegszone, drei Ziele, Stop, Wahrscheinlichkeit, alternatives Szenario. |

## Hauptbestandteile

| Teil | Einzelheiten |
|---|---|
| Quant-Kern | Multi-Timeframe-Analyse, Volumen und Fluss, Oszillator-Divergenzen, Liquiditätszonen, Volatilität (ATR), Hurst-Exponent, Fear-and-Greed-Index. |
| Makrofilter | Das Ergebnis berücksichtigt den Kontext von Bitcoin und Ethereum. |
| Zwei Ansichten | **Lines** für Limit-Orders. **Box** zeigt das Verhältnis von Risiko und Ertrag auf einen Blick. |
| Ticker-Prüfung | Das Terminal prüft den Ticker anhand der USDT-Märkte großer Börsen. Ein falscher Ticker kostet keine Credits. |
| Credits | Sie zahlen nur für abgeschlossene Scans. Guthaben und Aufladung finden Sie im Profil. |
| Zahlung | Automatisch. Telegram Stars oder Kryptowährung. |
| Benutzerkonten | Das Terminal führt Guthaben und Verlauf für jeden Benutzer. |
| Support | KI-Assistent in der App. |
| Sprachen | Englisch und Russisch. |

## Live-Demo

Die [Demoseite](https://episode-lab.github.io/Crypto-terminal-demo/) zeigt, wie das Terminal funktioniert und wie seine Ausgabe aussieht: das Formular, den Chart, die Analyse und die Zusammenfassung. Das **Backend ist nicht verbunden**. Die Demo enthält keine Strategielogik, keine einzigartige Strategieentwicklung und keine Einschätzung der Wahrscheinlichkeit von Kursbewegungen. Alle Daten sind **zufällig** und um den aktuellen BTC-Preis herum aufgebaut. Die Seite wurde für einen YouTube-Stream erstellt. Der EN-/RU-Schalter befindet sich in der oberen rechten Ecke.

## Technischer Aufbau

| Schicht | Technologie |
|---|---|
| Client | Telegram Mini App (HTML, CSS, JavaScript), TradingView-Charts |
| Backend | Python, FastAPI |
| Daten | PostgreSQL |
| Bereitstellung | Docker, nginx |
| Zahlungen | Telegram Stars und Krypto-Zahlungen (automatisch) |
| KI | Sprachmodell über OpenRouter für die schriftliche Erklärung und den Assistenten |
| Marktdaten | Öffentliche Börsen-APIs |

## Status: offen für Gespräche

Der Code ist **fertig und in aktiver Arbeit**. Er ist **noch nicht veröffentlicht**. Wir laden Fachleute ein, ihn mit uns zu besprechen. Gemeinsam können wir das Produkt verbessern und starten.

Wir suchen:

- Entwickler (Python, Telegram Mini Apps);
- Quant- und Trading-Spezialisten;
- Partner, die das Produkt kaufen, lizenzieren oder gemeinsam entwickeln möchten.

## Kontakt

Diese Seite ist ein kurzer Überblick. Vollständige Einzelheiten sind hier **nicht veröffentlicht**: der Telegram-Bot, der Server, der Quellcode, der Zugang und die Preise. Für ein Gespräch schreiben Sie an **epiai.lab [at] gmail.com**.

## Lizenz

Alle Rechte vorbehalten. Die Demoseite wird zur Ansicht veröffentlicht.

> **Zur Übersetzung.** Diese Seite wurde von einem KI-Modell übersetzt und kann Fehler enthalten. Wenn Sie einen Fehler finden, schreiben Sie an epiai.lab [at] gmail.com oder [eröffnen Sie ein Issue auf GitHub](https://github.com/Episode-lab/Crypto-terminal-demo/issues) und geben Sie die Stelle an.
