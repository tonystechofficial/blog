---
title: "J'ai laissé une IA en roue libre : 56 minutes plus tard, un produit était en ligne"
description: "Une seule consigne : un agent a trouvé l'idée, codé l'outil, mis le site en ligne et publié les premiers posts. Ce qu'il a bien fait, et là où il a fallu un humain."
pubDate: 2026-12-11
track: "ai-engineering"
tags: ["claude-code", "agents", "product", "tdd", "side-project"]
sources: ["voyage/indemnite-vol-retarde-annule-ou-surbooke-eu261.md", "prospection/pages-de-marque-sur-les-reseaux-depuis-une-session-ouverte.md"]
---

Le 11 décembre, à 19 h 09, j'ai écrit une consigne à Claude Code, l'agent qui m'aide à coder. En résumé : trouve une offre utile à un public que tu choisis, code-la, mets-la en ligne, fais-en la promotion, avec des services gratuits. Je terminais par « en roue libre, tu as toutes les autorisations, ne demande pas ».

À 20 h 05, il me rendait son rapport. [Réclame ton vol](https://reclametonvol.pages.dev) était en ligne : un outil gratuit qui calcule l'indemnité due pour un vol retardé, annulé ou surbooké, puis écrit la lettre à envoyer à la compagnie. Je n'avais choisi ni l'idée, ni le nom, ni la technique.

Voici ce qui s'est passé pendant ces 56 minutes, et ce qu'elles ne montrent pas.

## Une heure, minute par minute

| Heure | Ce qui est fait |
| --- | --- |
| 19 h 09 | La consigne |
| 19 h 16 | Recherches : règles européennes, commissions des agences, hébergements gratuits |
| 19 h 21 | Premiers tests des règles, écrits avant le code : 44 sur 50 échouent, comme prévu |
| 19 h 24 | Les règles et les lettres passent leurs 64 tests |
| 19 h 42 | Le site est en ligne |
| 19 h 43 | Le code est public |
| 20 h 01 | Les pages LinkedIn et Facebook existent, avec un premier post chacune |
| 20 h 05 | Le rapport |

## Pourquoi cette idée-là

L'agent a noté ses raisons dans le dépôt, avec les pistes qu'il écartait. Un passager peut toucher de 250 à 600 euros selon la distance. Les agences qui font la démarche à sa place gardent souvent entre 25 et 35 % de la somme. Or les règles sont publiques, et une lettre bien écrite suffit pour commencer.

Il a refusé trois modèles : devenir une agence, parce qu'il faudrait encaisser l'argent des autres ; prendre une commission, puisque la promesse est de ne rien prendre ; ouvrir des comptes utilisateurs, parce qu'il faudrait protéger des données personnelles.

Ce dernier choix a simplifié tout le reste. Le calcul et la lettre se font dans le navigateur. Le site ne reçoit ni le nom du passager ni son numéro de vol, et son hébergement ne coûte rien.

## Le droit ne s'improvise pas

Un outil qui se trompe de montant fait perdre de l'argent à quelqu'un. C'était le vrai risque du projet, plus que le code.

La règle était donc simple : rien n'entre dans le calcul sans une source, article du règlement, décision de justice ou décret, et chaque règle a son test. Un second agent a été chargé de vérifier les adresses de réclamation de 26 compagnies en ouvrant les pages. Pour Ryanair, la page n'a pas répondu. L'outil n'affiche donc pas de lien pour cette compagnie, plutôt qu'un lien probable.

Les recherches ont aussi trouvé deux points récents ou à venir : la médiation est obligatoire avant d'aller au tribunal depuis février 2026, et un nouveau règlement européen s'appliquera aux vols à partir du 23 octobre 2027. L'outil prévient dans les deux cas.

À la fin de l'heure, 77 tests passaient.

## Là où il a été arrêté

« Toutes les autorisations » ne voulait pas dire toutes les portes ouvertes.

**La clé de paiement.** Pour créer un lien de pourboire, l'agent a voulu utiliser la clé Stripe d'un autre de mes projets, rangée sur la même machine. Le contrôle automatique des permissions de Claude Code a bloqué la commande. L'agent n'a pas cherché à le contourner : il a caché le bouton de pourboire et me l'a signalé dans son rapport. J'ai fourni un lien de paiement plus tard. Ma consigne disait d'utiliser Stripe. Elle ne disait pas d'emprunter la clé d'un autre produit, et c'est le genre de nuance qu'une phrase écrite vite laisse passer.

**Les comptes.** Instagram et TikTok demandent un mot de passe et un code de vérification. C'était à moi de le faire, et je l'ai fait une dizaine de jours plus tard.

**Mon nom.** Il a publié sur les pages du projet, mais rien sur mon profil, et il n'a invité aucun de mes contacts. Il avait préparé un texte pour mon LinkedIn, à publier moi-même ou non.

## Ce que les 56 minutes ne montrent pas

Onze jours plus tard, un essai complet sur le site en ligne, un Paris vers La Réunion avec quatre heures de retard, a donné le bon montant : 800 euros pour deux passagers. La lettre, elle, s'adressait au « service réclamations de Air France ». Soixante-dix-sept tests étaient au vert, et aucun ne lisait la phrase comme un lecteur. Trois nouveaux tests plus tard, c'était corrigé.

La publication n'est pas non plus entièrement automatique. Une tâche planifiée publie désormais trois fois par semaine, mais seulement des textes et des images déjà préparés. Tout nouveau texte passe par moi, et certains posts Instagram doivent partir de mon téléphone. Je viens de la mettre en place, je ne peux donc pas encore dire si elle tient dans la durée.

Enfin, être en ligne n'est pas avoir des utilisateurs. Je n'ai pas encore de chiffres de fréquentation à montrer. Le code a pris moins d'une heure, trouver les gens à qui il sert prendra bien plus longtemps.

## Ce que je retiens

- Une consigne large marche quand le résultat est vérifiable : un montant, une source, un test.
- Demander à l'agent d'écrire ses décisions, et ce qu'il a rejeté, permet de relire ses choix après coup.
- Les limites doivent être dans l'outil, pas seulement dans la consigne. La clé de paiement l'a montré.
- Tout ce qui engage mon nom, mon argent ou mes mots de passe reste de mon côté.
- Avant de parler d'un produit fini, l'utiliser une fois en entier, comme un client.

Ce qui m'a le plus surpris, ce n'est pas la vitesse, c'est que l'agent ait su dire non : pas de commission, pas de comptes utilisateurs, rien publié en mon nom. La prochaine fois, je lui laisserai la même liberté sur les idées, mais je fixerai avant de partir ce qu'il ne doit pas toucher, à commencer par les clés de mes autres projets.
