---
title: "Le GPS annonçait « vous êtes arrivé » 814 mètres trop tôt"
description: "Comment une petite télémétrie dans une app de navigation React Native a changé le message vague d'un testeur en trajet rejouable, en test qui échoue, puis en correctif."
pubDate: 2026-12-05
track: "infrastructure"
tags: ["react-native", "telemetry", "gps", "debugging", "mongodb"]
sources: ["react-native/une-telemetrie-de-test-pour-une-app-react-native.md", "react-native/asyncstorage-android-plafonne-a-6-mo.md", "android/android-15-coupe-le-reseau-d-une-app-en-arriere-plan.md"]
---

Je travaille sur une application Android de navigation guidée, virage par virage. Elle est écrite en React Native, sur le SDK de navigation de Mapbox, avec une API Express et MongoDB derrière. Sa particularité est la voix : les consignes sont jouées à partir d'enregistrements de vrais locuteurs, dans des langues que les synthèses vocales des téléphones couvrent mal.

Ses bugs sont d'un genre pénible. Rien ne plante. Un testeur roule, quelque chose de bizarre se produit, et je reçois un message : « il m'a dit que j'étais arrivé alors que le trajet n'était pas fini ». À ce moment-là le trajet est fini, le téléphone est loin, et il n'y a pas de trace d'erreur puisque, pour le code, tout s'est bien passé.

Un outil de rapport de plantage ne dit rien de tout cela. Il me fallait savoir ce que le téléphone avait fait, seconde après seconde. J'ai donc construit une petite télémétrie pour la phase de test.

## Collecter ce qui répond à la question d'un testeur

Je suis parti des messages, pas d'une liste de métriques. « Il a parlé dans la mauvaise langue » demande la voix choisie et la raison de ce choix. « Il s'est tu » demande les consignes sautées, pas seulement celles qui ont été jouées. Chaque événement a donc une heure, un numéro d'ordre dans la session, un type, un nom et quelques champs :

| Type | Ce qu'il m'apprend |
| --- | --- |
| `screen`, `tap` | Ce que le testeur a vu et touché |
| `http` | Chaque appel d'API : statut, durée, erreur, jamais le contenu envoyé |
| `voice` | Chaque consigne : enregistrement ou voix du téléphone, ou pourquoi elle a été sautée |
| `nav` | Toutes les 10 secondes pendant le guidage : distance et temps restants, prochaine manœuvre |
| `location` | Une position toutes les 10 secondes : précision, vitesse, âge de la mesure |
| `storage`, `error`, `log` | Écritures refusées, exceptions, lignes de console |

Le type `storage` vient d'un autre bug de la même semaine. Un téléphone ne passait plus l'écran de choix de la langue. Sous Android, AsyncStorage est une base SQLite plafonnée à 6 Mo par défaut, et l'app la remplissait depuis des semaines avec des réponses d'itinéraire d'environ 100 Ko chacune. La clé du cache contenait la position de la voiture : une entrée n'était presque jamais relue, et jamais effacée. Une fois pleine, la base refusait tout, y compris le choix de voix fait sur cet écran.

Le code a trois couches : des règles pures (quoi garder, quoi retirer, quoi réessayer), un moteur dont l'horloge, le réseau et les fichiers sont injectés, et une fine couche d'accroches React Native. Les deux premières se testent sans téléphone.

## La télémétrie avait ses propres bugs

Cinquante tests étaient au vert. L'émulateur a quand même trouvé quatre problèmes, et chacun m'aurait coûté les données que je cherchais.

**Une mauvaise clé bloquait tout.** Une ligne de console commençant par « 1. » devenait un nom de champ contenant un point. Le pilote MongoDB que j'utilise refuse une telle clé, et tout le lot avec elle. L'API répondait 500, le téléphone renvoyait le même lot, sans fin. Deux corrections : les noms de champs n'acceptent plus que des lettres, des chiffres, `_`, `:` et `-`, et le téléphone suit la règle d'OTLP pour les nouveaux essais.

```ts
const RETRYABLE = [429, 502, 503, 504];

// null : le serveur n'a jamais répondu
const outcome = (status: number | null) => {
  if (status === null || RETRYABLE.includes(status)) return 'retry';
  return status >= 200 && status < 300 ? 'sent' : 'drop';
};
```

Un lot jeté est compté dans le suivant : un trou dans les données se voit. Après la correction, 552 événements sur 552 ont été enregistrés, sans trou dans la numérotation.

**Les minuteries s'arrêtent en arrière-plan.** React Native suspend les minuteries JavaScript quand l'app quitte l'écran : une minuterie qui envoie toutes les 20 secondes n'envoie plus rien. Désormais, le premier événement qui suit l'échéance déclenche l'envoi.

**Android 15 coupe le réseau.** Sans service de premier plan, l'app perdait sa connexion 5 à 6 secondes après avoir quitté l'écran. Les essais ratés allongeaient le délai avant le suivant, donc les événements arrivaient 20 secondes après le retour dans l'app, et une absence plus longue aurait pu porter cette attente à 5 minutes. Revenir dans l'app remet maintenant ce délai à zéro : les événements en attente arrivent 2 secondes plus tard.

**Les erreurs devenaient `[{}]`.** `JSON.stringify` écrit une `Error` comme un objet vide. Les échecs de stockage que je voulais lire étaient vides, jusqu'à ce que j'écrive moi-même leur nom et leur message.

## Lire le trajet au lieu de le demander

Quelques jours plus tard est arrivé le message sur l'arrivée trop tôt. Mon plan commençait par une étape : demander au testeur l'heure, le départ, la destination et la version de l'app. Je n'en ai pas eu besoin. Le trajet était dans la base.

Les événements `nav` montraient l'arrivée déclarée alors qu'il restait 814 mètres d'itinéraire, soit environ trois minutes de route. Les événements `voice` montraient l'enregistrement de l'arrivée joué en entier, puis plus rien, jusqu'à ce que le testeur arrête le guidage 97 secondes plus tard.

La géométrie expliquait le reste. L'itinéraire passait devant la destination, de l'autre côté de la route, continuait, faisait demi-tour et revenait. L'app avait son propre contrôle d'arrivée, à vol d'oiseau : à moins de 25 mètres du point final, vous êtes arrivé. La voiture était bien à moins de 25 mètres. Il lui restait aussi 814 mètres à faire.

Un suspect a été innocenté au passage. Le testeur utilisait une langue en particulier, et ses enregistrements semblaient coupables. Le même itinéraire rejoué sur un émulateur avec une autre voix a donné la même arrivée trop tôt, deux fois, avec 797 et 798 mètres restants. La langue n'y était pour rien.

## Le correctif pose une question de plus

Être proche ne suffit pas, il faut aussi que l'itinéraire soit presque fini :

```ts
const hasArrived = (metresToEnd: number, routeMetresLeft: number) =>
  metresToEnd < 25 && routeMetresLeft <= 50;
```

J'ai écrit le test d'abord, sur un itinéraire de même forme. Avant le correctif, 8 cas sur 12 échouaient, dont celui qui comptait : à 21 mètres de la fin, avec 814 mètres d'itinéraire restants, « arrivé ». Après, les 12 passaient.

Puis j'ai refait la route sur l'émulateur. L'app est passée devant la destination sans rien dire, avec 801, 789 et 782 mètres restants à trois contrôles successifs. Elle a joué ses 7 consignes restantes, demi-tour compris, et annoncé l'arrivée à la fin de l'itinéraire.

Rejouer le trajet a servi deux fois. En le vérifiant, j'ai remarqué que le demi-tour était annoncé « continuez tout droit », un autre bug que personne n'avait signalé.

## Un trajet est une donnée personnelle

Cette télémétrie n'est pas anonyme, et je ne prétends pas le contraire. Une liste de positions, c'est le déplacement de quelqu'un. Cela a pesé sur la conception autant que le débogage :

- Les jetons et les clés sont retirés sur le téléphone, puis une seconde fois sur le serveur. Le texte tapé et les valeurs stockées ne sont jamais collectés, même si un lieu cherché apparaît dans l'URL de l'appel de recherche.
- Tout part vers l'API de l'application, sans aucun tiers. MongoDB efface les données après 30 jours, et l'adresse du téléphone n'est pas enregistrée.
- Il y a deux interrupteurs : l'un dans le tableau de bord d'administration, qui fait arrêter les téléphones et effacer ce qu'ils gardaient, l'autre dans la compilation. Par défaut, la télémétrie n'est pas dans l'app.
- En France, cette collecte va au-delà du service demandé par l'utilisateur : il faut l'informer et obtenir son accord. La documentation du projet en fait une condition avant de donner une telle version aux testeurs.

Pendant l'enquête sur ce trajet, j'ai gardé les coordonnées et les noms de rue hors du dépôt. Le test utilise un itinéraire inventé, de même forme.

## Ce que je retiens

- Un bug qui ne plante pas demande une trace des décisions : quelle voix, pourquoi cette consigne sautée, combien de route restante.
- Numéroter les événements et compter ce qui se perd. Sans cela, un trou dans les données ressemble à un téléphone silencieux.
- Une télémétrie doit survivre à ses propres mauvaises données : ne réessayer que ce qui peut réussir plus tard, jeter et compter le reste.
- Les tests au vert n'ont trouvé ni les minuteries suspendues, ni le réseau coupé. Un vrai système Android, si.
- Une distance à vol d'oiseau dit où l'on est, pas ce qu'il reste à rouler.
- Collecter précisément, pour peu de temps, avec un interrupteur.
