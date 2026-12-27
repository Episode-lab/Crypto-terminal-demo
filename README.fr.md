# Crypto Terminal Demo

[![Live demo](https://img.shields.io/badge/live-demo-E8761F)](https://episode-lab.github.io/Crypto-terminal-demo/)
![Platform: Telegram Mini App](https://img.shields.io/badge/Platform-Telegram_Mini_App-26A5E4)
![Markets: futures | spot](https://img.shields.io/badge/Markets-futures_%7C_spot-lightgrey)
![Languages: EN | RU](https://img.shields.io/badge/languages-EN_%7C_RU-blue)

**Crypto Terminal est un outil SaaS pour les traders de crypto-monnaies.** Vous saisissez un ticker, choisissez un horizon temporel et appuyez sur **SCAN**. Le terminal calcule un setup de trade prêt à l'emploi avec une zone d'entrée, des objectifs, un stop et un second scénario, et l'affiche sur un graphique. Il fonctionne dans Telegram. Vous n'installez rien.

**Des setups prêts à l'emploi pour les communautés.** Crypto Terminal fournit des setups de trade prêts à l'emploi. Il peut être intégré dans n'importe quelle communauté sous forme de bot quotidien ou de bot qui publie selon un calendrier. L'intégration se fait sur accord.

**Plateforme :** Telegram Mini App + backend serveur (Python, FastAPI, PostgreSQL, Docker) + code client (JavaScript, HTML, CSS). Les détails se trouvent dans [Technologies utilisées](#technologies-utilisées). La version complète n'est disponible que sur accord. Contact : **epiai.lab [at] gmail.com**.

**[▶ Ouvrir le terminal : aller au graphique](https://episode-lab.github.io/Crypto-terminal-demo/)**

[English](README.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Deutsch](README.de.md) · **Français** · [Türkçe](README.tr.md) · [Español](README.es.md)

Fait partie de [Episode Lab](https://episode-lab.github.io)

> **Avertissement.** Crypto Terminal est un outil d'analyse. Son résultat n'est ni un conseil financier ni une promesse de profit. Le trading de crypto-monnaies comporte un risque élevé, y compris la perte de capital. La démo en ligne de cette page utilise des **données aléatoires**, et non de vrais signaux. Vous utilisez le produit à vos propres risques.

[![Crypto Terminal : carte de résultat et graphique. Cliquez pour ouvrir le terminal.](docs/img/terminal-results.png)](https://episode-lab.github.io/Crypto-terminal-demo/)

## Captures d'écran

Captures d'écran du terminal en fonctionnement (mode test, taille téléphone) : formulaire de saisie, graphique, analyse et résumé algorithmique.

<p><img src="docs/img/real-1-form.png" width="24%" alt="Formulaire du terminal"> <img src="docs/img/real-2-chart.png" width="24%" alt="Graphique"> <img src="docs/img/real-3-analysis.png" width="24%" alt="Analyse"> <img src="docs/img/real-4-summary.png" width="24%" alt="Résumé algorithmique"> </p>

La page de démo en ligne utilise des données aléatoires. Ces captures d'écran montrent la vraie interface du terminal.

## Quel type de produit c'est

Crypto Terminal est un **produit SaaS autonome**. Il vit entièrement dans Telegram en tant qu'application Telegram (Mini App). Il se vend tout seul :

- Il accepte les paiements automatiquement, en **crypto-monnaie** et en **Telegram Stars**.
- Il gère ses propres comptes utilisateurs : solde, recharges et historique des scans.
- Il ne demande aucun travail manuel au propriétaire pour vendre l'accès et servir les utilisateurs.

## Objectif

Lire à la main les graphiques, les carnets d'ordres et les indicateurs prend des heures. Crypto Terminal réunit cette routine en un seul scan. L'objectif est de faire gagner du temps au trader et de lui donner un plan de trade clair et structuré, avec le risque affiché, afin que le trader puisse prendre la décision.

## Comment l'utiliser

1. Ouvrez le terminal dans Telegram.
2. Saisissez un ticker, par exemple BTC.
3. Choisissez Quick analysis ou Deep analytics.
4. Choisissez Scalp, Intraday, Swing ou long terme.
5. Appuyez sur **SCAN** et lisez le setup sur le graphique : zone d'entrée, objectifs, stop, scénario alternatif.
6. Basculez entre les vues **Lines** et **Box** si nécessaire.

## Ce qu'il fait

| Étape | Ce que vous faites | Ce que vous obtenez |
|---|---|---|
| 1. Actif | Saisissez un ticker, par exemple BTC, XRP, SUN. Le terminal ajoute USDT lui-même. | Un marché à terme ou spot pour l'actif. Tous les modes à terme et spot sont disponibles. |
| 2. Mode | Quick analysis (0.5 crédit, environ 50 cents) ou Deep analytics (1.0 crédit, environ 1 dollar). | Quick : un bref résumé pour la crypto-monnaie. Deep : le résumé complet avec graphique, setup et explication écrite. |
| 3. Horizon | Scalp (1–5 min), Intraday (15 min–1 h), Swing (4 h–1 jour) ou long terme. | Un setup adapté à votre style. |
| 4. Scan | Appuyez sur **SCAN**. | Zone d'entrée, trois objectifs, stop, probabilité, scénario alternatif. |

## Principaux éléments

| Élément | Détails |
|---|---|
| Noyau quantitatif | Analyse multi-timeframe, volume et flux, divergences d'oscillateurs, zones de liquidité, volatilité (ATR), exposant de Hurst, indice de peur et de cupidité. |
| Filtre macro | Le résultat tient compte du contexte de Bitcoin et d'Ethereum. |
| Deux vues | **Lines** pour les ordres à cours limité. **Box** montre le ratio risque/rendement d'un coup d'œil. |
| Vérification du ticker | Le terminal vérifie le ticker par rapport aux marchés USDT des grandes bourses. Un ticker erroné ne coûte aucun crédit. |
| Crédits | Vous ne payez que les scans terminés. Le solde et la recharge se trouvent dans le profil. |
| Paiement | Automatique. Telegram Stars ou crypto-monnaie. |
| Comptes utilisateurs | Le terminal conserve le solde et l'historique de chaque utilisateur. |
| Assistance | Assistant IA dans l'application. |
| Langues | Anglais et russe. |

## Démo en ligne

La [page de démo](https://episode-lab.github.io/Crypto-terminal-demo/) montre comment le terminal fonctionne et à quoi ressemble son résultat : le formulaire, le graphique, l'analyse et le résumé. Le **backend n'est pas connecté**. La démo ne contient aucune logique de stratégie, aucun développement de stratégie unique et aucune évaluation de la probabilité des mouvements des actifs. Toutes les données sont **aléatoires** et construites autour du prix actuel du BTC. La page a été créée pour un stream YouTube. Le sélecteur EN et RU se trouve dans le coin supérieur droit.

## Technologies utilisées

| Couche | Technologie |
|---|---|
| Client | Telegram Mini App (HTML, CSS, JavaScript), graphiques TradingView |
| Backend | Python, FastAPI |
| Données | PostgreSQL |
| Déploiement | Docker, nginx |
| Paiements | Telegram Stars et paiements en crypto-monnaie (automatiques) |
| IA | Modèle de langage via OpenRouter pour l'explication écrite et l'assistant |
| Données de marché | API publiques de bourses |

## Statut : ouvert à la discussion

Le code est **prêt et en cours de travail actif**. Il n'est **pas encore publié**. Nous invitons les spécialistes à en discuter avec nous. Ensemble, nous pouvons améliorer le produit et le lancer.

Nous recherchons :

- des développeurs (Python, Telegram Mini Apps) ;
- des spécialistes en quantitatif et en trading ;
- des partenaires qui souhaitent acheter, concéder sous licence ou co-développer le produit.

## Contact

Cette page est un bref aperçu. Les détails complets **ne sont pas publiés ici** : le bot Telegram, le serveur, le code source, l'accès et les prix. Pour en discuter, écrivez à **epiai.lab [at] gmail.com**.

## Licence

Tous droits réservés. La page de démo est publiée pour consultation.

> **À propos de la traduction.** Cette page a été traduite par un modèle d'IA et peut contenir des erreurs. Si vous remarquez une erreur, écrivez à epiai.lab [at] gmail.com ou [ouvrez un ticket sur GitHub](https://github.com/Episode-lab/Crypto-terminal-demo/issues) en indiquant l'endroit concerné.
