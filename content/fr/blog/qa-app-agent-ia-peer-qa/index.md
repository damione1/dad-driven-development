---
title: "Faire le QA de son app avec un agent IA"
date: 2026-12-27T10:00:00-05:00
draft: false
translationKey: "ai-agent-app-qa"
description: "Comment j'ai confié le QA de mon app macOS à Claude, puis comment on a testé la dictée à deux : lui aux commandes, moi devant un prompteur."
tags: ["QA", "Claude Code", "LLM", "macOS", "Soufflé"]
categories: ["Développement", "AI"]
images: ["ai-agent-app-qa-featured.jpg"]
---

Claude m'avait préparé un beau plan de QA pour mon app de dictée. Une page web avec les phrases à dire en français et en anglais, et un champ de commentaire sous chacune. Il ne me restait qu'à l'exécuter : lire la phrase, changer d'app, dicter, comparer, revenir à la page, écrire le commentaire, recommencer.

Je lui avais pourtant demandé quelque chose de simple. C'était quand même une corvée. Alors je lui ai proposé de le faire lui-même.

## L'app marchait, mais je doutais

[Soufflé]({{< ref "/blog/souffle-transcription-locale-macos/" >}}), c'est mon app macOS de dictée et de transcription de réunions, tout en local. Je l'ai vibe-engineerée : des agents écrivent beaucoup de code, et moi je me concentre sur sa qualité, et surtout sur le fait qu'il respecte [mes standards, comme les enums et les types stricts]({{< ref "/blog/plus-pres-de-la-machine-types-stricts/" >}}). Ensuite vient la fiabilité de l'app. Qu'elle ne plante pas. Qu'elle ne mange pas toute la mémoire. Qu'elle transcrive à peu près bien, assez pour mon usage quotidien.

Le problème d'être son propre premier utilisateur, c'est qu'on finit par remarquer des choses. J'avais de plus en plus de doutes sur la qualité de la reconnaissance. Est-ce que ça venait du modèle, et donc est-ce que toutes les apps qui utilisent le même ont les mêmes défauts ? Ou est-ce que ça venait de la mienne ?

Et puis il y avait tout ce que j'avais ajouté autour : le dictionnaire, les snippets, la réécriture par un LLM. Les tests passaient. À l'usage, ça ne semblait pas vraiment fonctionner.

## Étape 1 : un plan à taille humaine

J'ai d'abord demandé un QA pas trop compliqué. C'est moi qui allais l'exécuter, et je ne voulais pas y passer la journée. J'ai donc limité ce qu'on testait à ce que j'avais la patience de faire.

L'agent a accès au code et aux tickets, il peut lister ce qui mérite d'être vérifié. Ce qui compte ensuite, c'est la forme. Pour chaque test, il me faut quatre choses :

- ce qu'il faut faire ;
- ce qui est attendu, écrit **avant** l'essai ;
- un verdict : réussi, raté, ou pas concluant ;
- la preuve, et ce que personne n'a regardé.

Le « pas concluant » a l'air d'un détail. Il ne l'est pas. Si le modèle a mal entendu ma phrase, le test du dictionnaire qui venait derrière n'a pas échoué : il n'a pas eu lieu.

## Étape 2 : lui donner la souris, et viser plus haut

J'ai donné à Claude l'accès au curseur et aux captures d'écran. Et là, le calcul change. Si ce n'est plus moi qui clique, pourquoi garder un plan taillé pour ma patience ?

Je lui ai donc demandé un QA beaucoup plus poussé, à faire lui-même. Il m'a donné la liste de ce qu'il comptait valider. Je l'ai relue, un peu ajustée, puis je l'ai lancé : les réglages, les styles de réécriture, le dictionnaire, tout ce qui se vérifie sans ouvrir la bouche.

Cette relecture est courte, mais je ne la sauterais pas. C'est le moment où je décide ce qui compte, avant que l'agent parte cliquer partout.

Si tu veux essayer sur ton app, voici un prompt de départ, à adapter :

```text
Prépare un plan de QA poussé pour cette version de l'app.
C'est toi qui l'exécutes : ne le limite pas à ce qu'un humain ferait à la main.
Pour chaque test : les étapes, le résultat attendu, la preuve à garder.
Montre-moi la liste et attends mon accord.

Ensuite, exécute tout ce qui ne demande pas ma présence.
Avant de commencer, sauvegarde les données de l'app et note les réglages.
Avant chaque clic ou frappe, vérifie quelle app est au premier plan.
Un résultat surprenant est refait une fois avant de conclure.
Remets tout en place à la fin, et dis-moi ce que tu n'as pas pu vérifier.
```

Trois choses méritent une explication.

**Sauvegarder d'abord.** Une version de test peut migrer la base au premier lancement. Mieux vaut avoir une copie.

**Vérifier l'app au premier plan.** Un agent qui tape au clavier tape dans la fenêtre active. Si c'est la mienne, il écrit dans mon document.

**Lire l'interface autrement qu'avec des images.** Sur macOS, les API d'accessibilité donnent le texte et les boutons de la fenêtre. C'est plus direct que de deviner des coordonnées sur une capture. La capture reste utile pour ce qui est vraiment visuel.

À ce stade, l'agent couvrait ce qui ne demandait pas de parler. Sauf que c'est une app de dictée.

## Étape 3 : le QA à deux

La voix, je ne pouvais pas y échapper. Mais je ne voulais pas revenir à la page web et à ses champs de commentaire. J'ai donc proposé un peer QA, un peu comme du pair programming : lui aux commandes, moi au micro.

| Claude | Moi |
|---|---|
| Règle l'app et le dictionnaire | Je lis la phrase affichée |
| Lance et arrête la dictée | Je regarde ce qui est visuel |
| Compare le texte collé, la base et le journal | Je donne les permissions macOS |
| Note le verdict | Je décide |

Le prompteur, c'est un simple document TextEdit. Claude y affiche la phrase, déclenche le raccourci de dictée, me laisse parler, arrête, puis lit ce qui a été collé dans le même document. Moi, je ne touche à rien. Je lis.

On a commencé avec quelques phrases. À partir des premiers résultats, on a construit la suite ensemble, pour viser les défauts que j'avais remarqués au quotidien, comme la qualité de la réécriture.

Quelques règles apprises en route :

- **Grouper.** Trois séries de quinze phrases valent mieux que neuf séries de cinq. Chaque série me coûte un changement de contexte.
- **N'afficher que la phrase à dire.** Tout ce qui est à l'écran finit lu à voix haute, consignes comprises.
- **Vérifier que le bon modèle est chargé** avant de me faire parler.
- **Me demander ce que j'ai vu.** La base ne garde que le résultat final.

Cette dernière règle vient d'un cas précis. Je dictais une phrase qui finissait par « and choose French ». Dans l'aperçu en direct, la fin était juste. Puis le texte final est arrivé, et elle avait été remplacée par « Yeah ». Claude ne voyait que le mauvais texte. Moi, j'avais vu le bon passer. Le défaut était donc dans la dernière passe du moteur, avant toute réécriture.

## Étape 4 : du rapport aux correctifs

Une soixantaine de phrases plus tard, on avait un vrai rapport. Douze tickets ouverts pendant la séance ou juste après, neuf bugs et trois améliorations, et de quoi répondre à une partie de mes doutes :

- **Le modèle :** Parakeet perdait des fins de phrase, et mettait parfois un mot inventé à la place.
- **La réécriture :** en style e-mail, « J'ai vu Kowalski ce matin » devenait « Je suis allé voir Kowalski ce matin ». Bien écrit, sauf que je n'ai jamais dit ça.
- **Le dictionnaire :** une virgule posée par Kyutai entre deux mots suffisait à empêcher la correction d'un terme.
- **L'interface :** une alerte de permission décrivait un chemin dans les réglages, sans bouton pour y aller.

Pris un par un, ce sont des détails. Mis ensemble, ils expliquent assez bien pourquoi « ça ne semblait pas vraiment fonctionner ».

Les correctifs sont ensuite partis chez des agents, chacun avec son ticket : le symptôme exact, la phrase pour le reproduire, ce qui doit être vrai à la fin. Puis on a recommencé le QA sur la version corrigée. Dans l'ensemble, j'étais satisfait. Mais ce second passage a aussi sorti du nouveau. En style e-mail, « Demande à Julie si elle peut venir jeudi » devenait « **Je** demande à Julie » : une consigne transformée en affirmation. Et avec Parakeet, une série de quinze phrases n'en donnait que six justes. « Merci. », dit seul, ne donnait rien du tout, six fois sur six.

C'est pour ça qu'on refait le QA après les correctifs, et pas seulement les tests automatiques.

## Ce que l'agent ne fait pas

Il ne sait pas si une animation est agréable, ni si un ton sonne faux. Il ne voit pas ce qui passe une demi-seconde à l'écran, à moins que je le lui dise. Et il ne décide pas à ma place si un comportement est un bug ou un choix.

Ce qu'il m'enlève, c'est tout le reste : régler, lancer, copier, comparer, noter. C'est ce reste qui rend le QA pénible, et donc facile à repousser.

## Et la version 1.0.0 ?

Aujourd'hui, une fois tout ce chantier passé, je me sens assez en confiance pour me rapprocher de la version 1.0.0. Les fonctions principales de la dictée marchent correctement, et je sais maintenant comment le vérifier.

Mon prochain défi, ce sera les réunions : les résumés des plus longues, et peut-être un retour de la diarisation, que [j'avais fini par supprimer]({{< ref "/blog/souffle-transcription-locale-macos/" >}}). Mais ça, c'est une autre histoire.

## La question qui restait

À la fin de ce QA à deux, je n'en étais pas encore là. J'avais testé avec une seule voix, la mienne, dans mes deux langues, avec quelques dizaines de phrases. Dans la vraie vie, l'app en entendra bien plus. Et je n'étais pas prêt à en lire davantage : même bien automatisé, c'est long.

Alors, qui pouvait parler à ma place ? C'est [la suite]({{< ref "/blog/qa-voix-synthese-dictee/" >}}).
