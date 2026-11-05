---
title: "Sites statiques : mon blog n’a pas besoin de backend"
seoTitle: "Sites statiques : mon blog avec Hugo et Eleventy"
date: 2026-11-05
draft: false
translationKey: "static-websites-hugo-eleventy"
translatedFrom: "en"
translatedDate: 2026-11-05
description: "Sites statiques avec Hugo et Eleventy : mon passage de WordPress à Markdown, Git et Cloudflare pour héberger mon blog et les sites de mes logiciels."
tags:
  ["Hugo", "Eleventy", "Développement web", "Markdown", "GitHub", "Cloudflare"]
categories: ["Développement"]
images: ["static-websites-hugo-eleventy-featured.jpg"]
---

J’ai passé des années à mettre des bases de données derrière des sites web. WordPress, Drupal, Joomla, des sites sur mesure avec Symfony ou CakePHP. Aujourd’hui, pour mon blog et les sites de mes logiciels, je fais des sites statiques : du Markdown et des templates transformés en HTML avant même que quelqu’un arrive sur le site.

Mes applications Rust et Go tournent sur la machine de l’utilisateur. Mais elles ont quand même besoin d’un site : quelques captures d’écran, un lien de téléchargement, de la documentation. Pourquoi monter un serveur et une base de données juste pour publier ça ?

## Mon réflexe, c’était PHP et une base de données

Pendant longtemps, faire un site web voulait dire monter une stack LAMP. Linux, Apache, MySQL, PHP. Parfois pour un client, parfois pour moi. Choisir un CMS, installer un thème, ajouter des plugins, écrire ce que les plugins ne savaient pas faire.

Ça marchait. Ça venait aussi avec un petit boulot de maintenance permanent : versions de PHP, mises à jour du CMS, compatibilité des plugins, sauvegardes de la base. L’hébergement restait abordable tant que le trafic était modeste. Ensuite, il fallait configurer des caches et réfléchir à la capacité du serveur.

WordPress, Drupal et Joomla me donnaient une interface pour publier. Symfony et CakePHP, les briques pour construire quelque chose sur mesure. Des outils différents, mais dans ces projets le déploiement finissait généralement au même endroit : du code applicatif sur un serveur, avec une base de données derrière.

Puis je suis allé plus loin dans le développement backend. Moins de sites, davantage d’applications. Là, la machinerie avait sa place. Utilisateurs, permissions, état persistant, règles métier : le serveur avait un vrai travail à faire.

Mais je continuais à traîner cette architecture dans des projets dont le seul but était d’afficher quelques pages de texte.

## Je veux toujours la logique métier dans le backend

J’ai essayé React et Vue, et les frameworks autour, dont Next.js et Nuxt. Je n’ai jamais vraiment accroché à cet univers.

Ma préférence est assez tenace : les règles métier restent dans le backend. Le frontend gère la présentation, les interactions et les animations. Je n’ai pas envie d’y reconstruire une deuxième fois ce que l’application sait déjà.

Le rendu côté serveur et les fonctions serveur répondent à une partie du problème. Je sais. Je n’aime toujours pas particulièrement écrire du JavaScript, y compris sur un serveur. TypeScript apporte des vérifications utiles, mais ça n’en fait pas le langage dans lequel j’ai envie de passer mes soirées. Avis personnel, complètement assumé. J’ai parlé des contrats que je préfère dans [mon article sur les types stricts]({{< ref "/blog/plus-pres-de-la-machine-types-stricts/" >}}).

Ensuite, je me suis mis à développer davantage de logiciels desktop en Rust et Go. L’application tourne sur la machine de l’utilisateur ; ses calculs ne m’obligent plus à provisionner un serveur. Il peut toujours y avoir des API externes, mais le programme lui-même est installé localement.

Et là, il me faut un site pour montrer le truc.

Une description. Des captures d’écran. Un lien de téléchargement. De la documentation. Éventuellement un article pour annoncer une nouvelle version.

Mon ancien réflexe aurait été d’installer WordPress. Un backend hébergé ou un service comme Firebase pourrait aussi prendre en charge une bonne partie de l’infrastructure. Mais j’ajouterais quand même du stockage, des permissions et du comportement applicatif pour du contenu qui ne change que quand je le modifie.

Je suis seul à maintenir ces projets. J’ai déjà assez d’applications comme ça.

## Markdown me suffit comme éditeur

J’aime Markdown parce que le fichier source reste lisible.

Les titres ressemblent à des titres. Les listes à des listes. Les liens sont visibles. Le code est dans des blocs de code. Beaucoup plus léger que LaTeX pour ce que j’écris, et bien adapté à des articles qui finiront sur le web.

Je n’ai pas besoin d’un éditeur de texte enrichi entre moi et mon paragraphe. Il me faut un fichier, un aperçu et un endroit où mettre les images.

Pour ce blog, un article est un dossier avec un `index.md` et ses ressources. En haut du fichier, quelques métadonnées, le front matter, le décrivent :

```yaml
---
title: "A Website for My Software"
date: 2026-11-05
description: "What the application does and how to get started."
tags: ["Development", "Open Source"]
---
```

En dessous, l’article. Le générateur combine le contenu et les métadonnées avec les templates pour produire la page et l’intégrer au reste du site.

Et puisque la source est du texte, Git me montre exactement ce que j’ai changé. Un paragraphe, un lien, un titre. Relire une modification de contenu ressemble beaucoup à relire une modification de code.

Ça me convient. Quelqu’un qui publie toute la journée dans un éditeur visuel peut très bien vouloir un autre outil pour écrire.

## GitHub garde le contenu, Hugo construit le site

Ça m’a amené à une question : est-ce que GitHub pourrait faire le travail pour lequel je gardais un CMS ?

Pour ma façon de travailler, en grande partie oui. Le dépôt contient le contenu, les templates et la configuration. Git garde l’historique. Un push déclenche le build et le déploiement. Le navigateur n’a pas d’API de contenu à interroger ; les visiteurs reçoivent les fichiers générés.

Ce blog utilise **[Hugo](https://gohugo.io/about/features/)**. Il prend le Markdown, les métadonnées et les templates, puis construit les articles, la navigation, les archives et les flux. Sa gestion du multilingue convient aussi à ce site en anglais et en français.

Le parcours, en simplifiant :

```text
Markdown + templates + configuration
                  |
                build
                  |
       HTML, CSS et ressources
                  |
         hébergement statique
                  |
             navigateur
```

Ce qui change, c’est **le moment où le rendu se fait**. Hugo tourne quand je publie. Il n’a pas besoin de tourner quand quelqu’un lit.

En local, je prévisualise avec `hugo server -D`. Pour la production, `hugo --minify` écrit le site généré dans `public/`. La CI du dépôt le construit et vérifie le résultat ; Cloudflare Pages s’occupe de l’hébergement et du déploiement.

Il reste de la logique dans les templates. Il faut trier les archives, relier les traductions, construire la navigation. Ce travail se fait avant le déploiement. Une fois les fichiers produits, le générateur a fini son boulot.

## Héberger des sites statiques avec Cloudflare Workers et Wrangler

**[GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages)** permet d’héberger un site statique directement depuis un dépôt, y compris un dépôt public avec GitHub Free. Ce blog utilise Cloudflare Pages. Pour certains sites de mes projets, dont Slint Kit et YotoMediaManager, j’utilise **Cloudflare Workers avec Static Assets**, déployés avec Wrangler.

Le nom Workers pourrait laisser croire que j’ai remis un serveur applicatif dans l’histoire. Ce que je déploie reste un dossier de fichiers générés, avec un peu de code pour traiter les requêtes là où j’en ai besoin.

### Construire en local, envoyer avec Wrangler

Eleventy produit un dossier `_site/` avec le HTML, le CSS, le JavaScript et les images prêts à servir. [Wrangler](https://developers.cloudflare.com/workers/wrangler/configuration/) est l’outil en ligne de commande de Cloudflare : sa configuration lui indique quel dossier envoyer et quel script Worker l’accompagne.

Un `wrangler.toml` simplifié, avec des noms fictifs, ressemble à ça :

```toml
name = "example-static-site"
main = "worker.js"
compatibility_date = "2026-11-05"

[assets]
directory = "./_site"
binding = "ASSETS"
run_worker_first = true
```

Sous les scripts propres à chaque projet, publier revient à :

```bash
npm run build
npx wrangler deploy
```

Le build crée les pages. Wrangler envoie ensemble les ressources et le code du Worker. Cloudflare s’occupe de [servir ces fichiers et de les mettre en cache sur son réseau](https://developers.cloudflare.com/workers/static-assets/). Ces mêmes commandes peuvent tourner en CI après les vérifications. Pour prévisualiser le comportement côté Cloudflare en local, il y a `npx wrangler dev`.

Le binding `ASSETS` donne au Worker accès aux fichiers envoyés. Dans mes configurations, un petit handler peut rediriger une requête vers l’URL canonique ou ajuster les en-têtes de réponse, puis passer la main à `env.ASSETS.fetch(request)`. Il ne lit pas de Markdown et ne fait pas de rendu de template. La page existe déjà.

Le [paramètre `run_worker_first`](https://developers.cloudflare.com/workers/static-assets/binding/#run_worker_first) fait passer ce handler avant les fichiers statiques. Sans lui, les fichiers qui correspondent à la requête sont servis directement par défaut. Il y a donc du code qui s’exécute chez Cloudflare dans mes configurations Workers, mais son rôle est de servir le site. Je n’ai pas de processus CMS, de connexion à une base ou de serveur Node à garder en vie.

### Ce qui est vraiment gratuit

En novembre 2026, Cloudflare indique que [les requêtes vers les fichiers statiques de Workers sont gratuites et illimitées](https://developers.cloudflare.com/workers/static-assets/billing-and-limitations/). **Les appels au script Worker ont leurs propres quotas et leur propre tarification.** Faire passer une requête par un handler, comme dans l’exemple ci-dessus, consomme ce quota d’exécution même si le handler finit par retourner un fichier statique. Mieux vaut savoir par où passe la requête avant de dire que tout est gratuit.

Pages fait une distinction similaire entre [les requêtes vers les fichiers statiques et les Functions](https://developers.cloudflare.com/pages/functions/pricing/), avec ses propres [limites de build et de fichiers](https://developers.cloudflare.com/pages/platform/limits/). Ce qui m’intéresse pour un petit site de contenu, c’est le peu d’infrastructure nécessaire, et tout ce qui tient dans les quotas inclus.

R2 a un autre rôle : du **stockage objet**, pour les gros fichiers que je pourrais vouloir servir à part. Son [offre gratuite pour le stockage Standard](https://developers.cloudflare.com/r2/pricing/) inclut des quotas de stockage et d’opérations, et le trafic sortant direct est gratuit. Le stockage et les requêtes au-delà de ces quotas sont facturés. Workers Static Assets et Pages peuvent héberger eux-mêmes les fichiers du site ; un bucket reste un ajout facultatif.

L’argument des performances suit la même logique. Servir un fichier HTML déjà prêt évite d’exécuter du code applicatif ou d’interroger une base pour construire la page à l’arrivée d’un visiteur.

Un WordPress avec un bon cache peut aussi servir du HTML en cache. La différence pour moi, c’est ce qui reste derrière : je n’ai plus du tout à faire tourner le CMS et sa base de données.

Je dois toujours faire attention au poids des images, au CSS, aux scripts et à la qualité de la page. Un générateur statique ne sauvera pas une page de présentation qui embarque vingt mégaoctets de captures d’écran. Ce qu’il enlève, c’est toute une catégorie de travail côté serveur dont mon contenu n’avait jamais eu besoin.

## Korben a gardé WordPress et changé la façon de servir les pages

[Korben](https://korben.info/comment-jai-nettoye-repare-et-migre-17-000-articles-de-blog-wordpress.html) est un bon exemple à une tout autre échelle. C’est un blog tech français que je suis depuis ses débuts. Dans son article sur la migration, publié en octobre 2024, il raconte le travail sur une archive de 17 000 articles, en gardant WordPress pour le back-office et Hugo pour les pages publiques.

C’est la distinction qui me plaît : l’outil utilisé pour **écrire** un site n’a pas besoin d’être celui qui le **sert**.

Sa façon de publier justifiait de garder WordPress. La mienne tient dans Markdown et Git. Les deux approches peuvent aboutir à du HTML généré pour le lecteur.

Une grosse archive n’oblige pas à générer les pages à la demande. Elle oblige en revanche à surveiller le temps de build et de déploiement. Le trafic et la fréquence de publication deviennent deux sujets distincts : davantage de visiteurs ne déclenchent pas davantage de builds Hugo ; publier une modification, si.

## Eleventy pour les sites de mes logiciels

Pour les autres projets, j’utilise **[Eleventy, aussi appelé 11ty](https://www.11ty.dev/)**. Même idée générale : des templates et du contenu en entrée, des fichiers statiques en sortie.

Hugo donne à ce blog une structure qui me convient. Avec Eleventy, je peux partir de quelques templates HTML et fichiers de données, puis ajouter les pages dont le projet a besoin. Les deux outils savent faire des blogs ou de la documentation ; ce sont simplement les usages que j’en ai retenus.

On retrouve trois variantes dans les dépôts :

- **[Slint Kit](https://slint-kit.dev/)** a des guides et une référence des composants. Le build de la documentation combine du Markdown, des données structurées sur les composants et des exemples générés, dont des aperçus interactifs. Générer la documentation à l’avance n’empêche pas de faire une démonstration d’une bibliothèque d’interface.
- **[YotoMediaManager]({{< ref "/blog/yoto-media-manager/" >}})** a une page de présentation et un guide utilisateur. Des templates partagés et des données par langue produisent les pages en anglais et en français ; la documentation est en Markdown. Le navigateur reçoit des pages qu’il peut afficher directement.
- **[Soufflé]({{< ref "/blog/souffle-transcription-locale-macos/" >}})** utilise des templates partagés et des fichiers de traduction pour son site bilingue. L’application Rust fait la transcription. Le site explique ce qu’elle fait et pointe vers le téléchargement.

Eleventy utilise Node.js pendant le build. Ce que je déploie, c’est son résultat statique : du HTML, du CSS, des images et le JavaScript dont le site a besoin dans le navigateur. Ni Eleventy ni un serveur Node.js ne sont nécessaires pour servir ces pages.

Du JavaScript pour faire ce travail-là, ça me va. Le build tourne, produit les fichiers, puis s’arrête. Les visiteurs reçoivent les pages terminées ; ils n’ont pas besoin d’un framework côté client pour afficher le contenu.

Ces pages peuvent toujours embarquer du JavaScript : un menu mobile, une recherche, des animations, un exemple interactif. Statique décrit la façon dont les pages sont produites et servies. Ça ne veut pas dire que chaque élément doit rester immobile.

## Ce qu’il me reste à maintenir

Il reste les mises à jour du générateur et des dépendances, les templates, la configuration CI, les domaines et le contenu lui-même. J’ai réduit le travail de maintenance ; je ne l’ai pas fait disparaître.

Je renonce aussi à la publication immédiate depuis une base de données. Une modification doit passer par un build et un déploiement réussis avant d’apparaître. Un article programmé demande un build au bon moment. Les commentaires, les formulaires de contact et les comptes utilisateurs nécessitent un service ou un backend supplémentaire si je décide d’en proposer.

Ce sont de vrais compromis. Pour une équipe qui a besoin de validations éditoriales, d’une médiathèque et d’un éditeur visuel familier, un CMS peut avoir toute sa place. Le montage de Korben montre qu’il peut aussi rester derrière un site public statique.

Pour mon blog, publier plusieurs articles par jour reviendrait toujours à faire quelques modifications de contenu suivies de builds. Ça ne créerait pas, à lui seul, un besoin de base de données à chaque requête.

Ce qui changerait la décision, c’est le comportement attendu : comptes privés, données partagées qui évoluent, transactions, pages personnalisées. Là, je construirais le backend applicatif que ces besoins méritent. Mon [application de planning poker]({{< ref "/blog/planning-poker-app/" >}}), par exemple, a des salles en direct et un état partagé. Un dossier de HTML ne peut pas coordonner les votes de tout le monde.

Mais un article ne change pas pendant qu’on le lit. Une page de téléchargement peut pointer vers une version existante. Un guide peut expliquer comment fonctionne un bouton sans appeler une API avant.

Avant, je commençais ces projets en choisissant un backend. Maintenant, je commence par le contenu. Pour pas mal d’entre eux, du Markdown, une commande de build et du HTML suffisent.
