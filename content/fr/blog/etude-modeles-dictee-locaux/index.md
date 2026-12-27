---
title: "Ma première étude pour choisir un modèle de dictée"
date: 2026-12-27T12:00:00-05:00
draft: false
translationKey: "local-dictation-models-study"
description: "Huit modèles de dictée locaux, dix langues, des règles figées avant les résultats : comment j'ai mené ma première étude, et ce qu'elle ne prouve pas."
tags: ["STT", "Whisper", "Parakeet", "Kyutai", "Benchmark", "Soufflé"]
categories: ["AI", "Développement"]
images: ["local-dictation-models-study-featured.jpg"]
---

Quel modèle de dictée une app doit-elle proposer à quelqu'un qui l'installe en polonais ?

Je n'en avais aucune idée. [Soufflé]({{< ref "/blog/souffle-transcription-locale-macos/" >}}) proposait Kyutai par défaut, parce que c'était mon pari de départ et qu'il me convenait. Il connaît le français et l'anglais. Ça tombe bien, moi aussi.

Sauf que je ne suis pas le seul concerné. L'app n'a aucune télémétrie, donc je ne sais pas qui l'utilise. Mais les statistiques du site montrent d'où viennent les visiteurs. J'en ai tiré une liste de langues à mettre en avant, et l'interface en compte maintenant dix. Une interface en polonais avec un modèle qui ne comprend pas le polonais, c'est une promesse mal tenue.

## Arrêter de choisir au feeling

Après [le QA à deux]({{< ref "/blog/qa-app-agent-ia-peer-qa/" >}}), j'avais déjà remplacé Kyutai par Whisper pour les nouveaux profils. Ma preuve : six phrases réussies sur six, à voix basse, avec ma voix. C'est mieux que rien. Ce n'est pas une mesure.

Et les modèles évoluent vite. J'ai ajouté Cohere Transcribe 2.0 Nano, Parakeet Ultra, GigaAM v4 et une version compressée de Whisper. L'app en propose huit à télécharger aujourd'hui, en plus de la reconnaissance vocale de macOS sur certains Mac. Grâce au [QA par voix de synthèse]({{< ref "/blog/qa-voix-synthese-dictee/" >}}), je savais aussi générer des phrases et compter les fautes.

Il me manquait la méthode. Je n'avais jamais fait de recherche. J'ai donc demandé à Claude une masterclass rapide : comment on mène une étude scientifique, concrètement. Ensuite, on a cherché ensemble la façon la plus propre de le faire sur mon ordinateur.

## Fixer les règles avant de regarder

S'il y a une idée à retenir, c'est celle-là. Je fais l'app, je choisis les modèles, et j'en ai converti trois moi-même. J'ai donc toutes les raisons de préférer certains résultats. Si je choisis la façon de compter **après** avoir vu les chiffres, je trouverai toujours une façon qui m'arrange.

Un premier banc a servi de brouillon. Il a occupé mon MacBook Pro M4 Pro toute une nuit, environ 14 heures. Des règles ont été ajustées après lecture de ses résultats, donc il ne peut rien confirmer. Il a servi à préparer la vraie étude, avec de nouvelles phrases.

Pour celle-là, tout a été figé avant de mesurer la moindre faute :

- **Les phrases :** 160 par langue, plus quatre textes plus longs, partagés entre quatre voix ElevenLabs.
- **Le comptage :** est-ce que « 14:30 » vaut « quatorze heures trente » ? La liste des écritures acceptées est écrite d'avance. Huit oublis, trouvés après coup, sont comptés à part et ne décident de rien.
- **La décision :** un modèle de départ par langue, et ce qu'un autre doit prouver pour prendre sa place.
- **Le programme d'analyse**, avec l'empreinte de chaque fichier.

Tout changement ensuite est noté, avec la date et la raison. Le protocole dit une chose et le code en fait une autre ? C'est écrit aussi. Il y en avait.

Puis j'ai fait ma part, celle qu'on ne délègue pas. J'ai relu les 328 textes en français et en anglais, et écouté chaque son jusqu'au bout, sans connaître un seul taux d'erreur. Seulement après, on a ouvert les chiffres. Une seule fois.

Au total : huit modèles, chacun dans les langues qu'il connaît, et 8 692 transcriptions comptées.

## Pas de grand gagnant

J'aurais aimé écrire « voici le meilleur modèle pour chaque langue ». Les données ne disent pas ça. Voici le français, sur 1 567 mots :

| Modèle | Fautes | Attente après la parole |
|---|---|---|
| Cohere Transcribe 2.0 Nano | 14 | 0,08 s |
| Parakeet Ultra | 14 | 0,09 s |
| Whisper Large V3 Turbo | 14 | 1,34 s |
| Whisper Large V3 Turbo Q5 | 15 | 1,51 s |
| Kyutai STT 1B | 21 | 0,44 s |
| Parakeet TDT 0.6B v3 | 27 | 0,10 s |

*Les fautes viennent de l'étude. L'attente est une médiane du premier banc, exploratoire, en français et en anglais.*

Trois modèles font exactement le même nombre de fautes. Ce qui les sépare surtout, à l'usage, c'est le temps entre la fin de ma phrase et l'arrivée du texte. Pour une dictée, plus d'une seconde d'attente à chaque fois, ça se sent.

Résultat, Soufflé propose Cohere Nano dans huit langues, GigaAM v4 en russe et Parakeet Ultra en ukrainien. C'étaient les modèles prévus au départ, et ils ont gardé leur place. Avec un détail qui compte : dans les huit langues que je n'ai pas pu relire, mon protocole interdisait de changer le modèle prévu sur la seule foi de cette étude. Le résultat y est publié, mais il ne pouvait pas renverser le choix.

Techniquement, ils ne sont « pas pires de 2 points ou plus » que les modèles de référence. Ça ne veut dire ni égaux, ni meilleurs.

Le russe montre bien la fragilité de l'exercice. Avec ma façon principale de compter, GigaAM passe le test. Avec un comptage strict, où un nombre écrit en chiffres est faux, le calcul donnerait la place à Parakeet Ultra. Mêmes sons, mêmes textes, autre conclusion. D'où l'intérêt d'avoir choisi la règle avant.

## Ce que cette étude ne prouve pas

- **Les voix sont synthétiques.** Avec de vraies personnes, il y aura sans doute plus de fautes, et l'ordre des modèles proches peut changer.
- **Huit langues n'ont été relues par personne.** Je ne pouvais relire que le français et l'anglais.
- **La règle protège le modèle de départ.** Selon une simulation faite avant les résultats, un modèle qui ferait deux fois plus de fautes que ses rivaux garderait sa place environ une fois sur deux, selon les hypothèses. En russe, la règle est plus exigeante. C'est un choix de produit, pas un concours neutre.
- **Ce sont surtout des phrases courtes, sur un seul Mac puissant.** Je n'ai pas évalué la justesse des longues dictées.
- **Personne d'extérieur n'a vérifié.** L'étude n'est pas relue par des pairs, et la date du gel repose sur un fichier de mon ordinateur. Des outils d'IA ont aidé à préparer les phrases, les règles et l'analyse, et ont lancé les mesures. Les décisions sont les miennes.

Cette liste compte autant que le tableau. Chaque ligne est une phrase que je ne peux pas écrire sur la page d'accueil.

## Ce que j'en garde

J'ai commencé avec un doute d'utilisateur : est-ce que ma dictée est vraiment bonne ? Un QA à deux a trouvé les bugs. Des voix de synthèse ont montré qu'un correctif pouvait en créer d'autres. L'étude a confirmé un choix par langue que je peux maintenant expliquer, limites comprises.

Je ne suis pas devenu chercheur. Mais fixer la règle avant de regarder le résultat, ça se transporte partout : un test A/B, un choix d'entrepôt de données, un benchmark de LLM. C'est un peu de discipline au début, et ça évite de défendre un chiffre qu'on a choisi.

Une suite avec de vraies voix est en cours.

L'[étude complète](https://usesouffle.app/fr/research/synthetic-speech-benchmark/) donne la méthode et tous les tableaux, et le [benchmark](https://usesouffle.app/fr/benchmark/) aide à choisir un modèle selon ta langue. Les phrases, les sorties des modèles et les programmes sont [sur GitHub](https://github.com/damione1/souffle-benchmark). Si tu parles une des huit langues que je n'ai pas pu relire, les corrections sont les bienvenues.
