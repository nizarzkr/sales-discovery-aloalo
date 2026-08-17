# Discovery Aloalo — construire un produit sales sans deviner

Ce dépôt contient le travail de **discovery** qui a précédé le produit [Aloalo](https://github.com/nizarzkr/aloalo) : cartographier les vraies pertes de temps d'un manager commercial, comprendre le Job-To-Be-Done, déconstruire la concurrence, puis attaquer mes propres hypothèses jusqu'à ce qu'il n'en reste que les solides.

C'est le document que je préfère montrer, parce qu'il montre le raisonnement plutôt que le résultat.

> Par [@nizarzkr](https://github.com/nizarzkr).

---

## La méthode

Chaque note est le produit d'un **prompt de recherche que j'ai conçu**, soumis à un ou plusieurs modèles de frontière (Claude Opus, Gemini, Kimi), puis lu de façon critique. Les prompts sont conservés en tête des fichiers concernés : ils font partie du travail, et c'est souvent la question qui vaut plus que la réponse.

**Deux précisions d'honnêteté intellectuelle**, parce qu'elles comptent :

- Ces analyses sont des **hypothèses structurées, pas des données terrain**. Elles servent à savoir quoi aller vérifier auprès de vrais managers commerciaux, et à ne pas arriver en discovery les mains vides.
- Faire répondre plusieurs modèles à la même question est délibéré : quand ils convergent, l'hypothèse est probablement banale ; quand ils divergent, c'est là qu'il y a quelque chose à creuser.

## Les notes

| # | Note | Ce qu'elle cherche |
|---|---|---|
| 01 | [Cartographie des douleurs manager](./01-cartographie-douleurs-manager.md) | Le temps réel qu'un manager commercial passe par activité dans une semaine type, et le rapport valeur / temps de chacune. Ce qui est répétitif, automatisable ou délégable. |
| 02 | [Où le commercial perd sa valeur ajoutée](./02-ou-le-commercial-perd-sa-valeur-ajoutee.md) | Test à charge d'une thèse volontairement brutale : « un commercial ne crée de la valeur qu'en interaction directe avec un prospect, tout le reste est du gaspillage ». |
| 03 | [Déconstruction de Modjo et Claap](./03-deconstruction-modjo-claap.md) | Le positionnement **réel** des concurrents (pas leur pitch), qui les adopte en premier dans une équipe, et quels gaps ils laissent ouverts. |
| 04 | [Bon coaching vs mauvais coaching](./04-bon-coaching-vs-mauvais-coaching.md) | La différence entre un coaching qui transforme (causes comportementales, en temps réel) et un coaching qui occupe (conséquences chiffrées, en différé). Contient les signaux prédictifs de décrochage d'un commercial. |
| 05 | [Job-To-Be-Done du manager](./05-job-to-be-done-manager.md) | Le JTBD fonctionnel, émotionnel et social d'un manager qui veut coacher son équipe sans budget premium. |
| 06 | [Features vs bénéfices](./06-features-vs-benefices.md) | Passage de 10 features au crible du bénéfice réel, de la criticité (must-have vs nice-to-have) et de la **stickiness**. Beaucoup n'y survivent pas. |
| 07 | [L'avocat du diable](./07-avocat-du-diable-pourquoi-ca-peut-echouer.md) | Le document le plus utile : pourquoi le produit peut échouer dans les 12 mois. Écrit contre mes propres conclusions, pour détruire les biais de confirmation accumulés dans les notes précédentes. |

## Trois conclusions qui ont directement changé le produit

Ce travail n'est pas resté un document. Il a modifié le produit :

1. **La transcription automatique est une commodité, pas un moat.** Bénéfice réel élevé, stickiness quasi nulle : personne ne reste pour la transcription. C'est l'exploitation de la donnée qui fidélise. → Aloalo n'a jamais été vendu comme un outil de transcription.

2. **Une seule hallucination de l'IA tue l'adoption.** Si le commercial doit relire et corriger chaque résumé poussé dans le CRM, le temps gagné est nul et la charge mentale augmente (« est-ce que l'IA a écrit une bêtise dans mon CRM ? »). → D'où le choix de **justifier chaque jugement par une citation de l'appel**, et de calculer les métriques de dynamique (temps de parole, monologues) **sans IA**, pour qu'elles soient incontestables.

3. **Les tableaux de bord commerciaux sont des indicateurs retardés.** Quand le chiffre baisse, le problème est installé depuis 3 à 6 semaines. Les signaux précoces sont comportementaux : mort de la curiosité (moins de questions ouvertes), maquillage du pipeline, écart croissant entre le poids du pipe et le nombre d'interactions réelles. → D'où les alertes de décrochage d'Aloalo, assises sur le comportement en appel plutôt que sur les chiffres de résultat.

## Ce qui en est sorti

| Dépôt | Ce que c'est |
|---|---|
| **[aloalo](https://github.com/nizarzkr/aloalo)** | Le produit : conversation intelligence pour équipes commerciales de 5 à 50 personnes. Se branche sur Ringover / Aircall / Google Meet, analyse les appels, et renvoie notes et tâches dans HubSpot ou Pipedrive. |
