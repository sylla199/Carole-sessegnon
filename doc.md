# Modifications front impactant le back-office

Période : 22 octobre – 28 novembre 2026

Seules les modifications qui touchent des données à gérer côté back-office sont listées. Les ajustements de mise en page et de texte ne sont pas concernés.

> Le site est aujourd'hui une maquette sans serveur : rien de ce qui suit n'est encore enregistré. Cette liste décrit ce que le back-office devra recevoir ou gérer.

## 1. Commande : message cadeau

Commit `128a34b` — ⚠️ **remplacé par le point 11** (une carte par pièce)

Une commande peut porter un message cadeau.

| Champ | Type | Règle |
|---|---|---|
| `gift.message` | texte | 250 caractères maximum, obligatoire s'il y a un cadeau |
| `gift.to` | texte | prénom du destinataire, facultatif, 60 caractères maximum |

- À afficher sur la fiche commande, pour que l'atelier glisse le mot dans l'écrin.
- Le message est copié dans la commande au moment du paiement.
- Absence de cadeau : `gift = null`.

## 2. Commande : livraison uniquement

Commit `5b5f684`

- Le « Retrait en boutique » est supprimé du tunnel de commande, ainsi que le choix ville / boutique.
- Le mode de retrait et la liste des boutiques ne servent plus pour les nouvelles commandes.

## 3. Adresse de livraison : civilité

Commit `5b5f684`

- Nouveau champ **civilité** dans l'adresse de livraison.

## 4. Alerte de retour en stock

Commit `5b5f684`

- Sur une pièce en rupture, le visiteur peut laisser son e-mail via « Me prévenir quand elle sera disponible ».
- Le back-office doit gérer une liste d'abonnés par pièce et l'envoi d'un e-mail quand le stock revient.
- Aujourd'hui le formulaire n'enregistre rien.

## 5. Formulaire de contact

Commits `5b5f684`, `23ff9cc`, `931838c`

Champs ajoutés :

- civilité
- téléphone (juste après l'e-mail)
- numéro de commande
- pièce jointe
- préférence de contact

Choix du champ **Objet** :

- Une pièce
- Une commande
- Le passeport numérique
- Presse
- Livraison
- Retour et échange
- Commande en ligne
- Service après-vente
- Autre demande

Les demandes reçues devraient être classables par objet et rattachées au numéro de commande.

À confirmer : les champs ont été relevés d'après les messages de commit, pas relus un par un dans la page.

## 6. Coordonnées de la Maison

Commit `5b5f684`

- E-mail : **contact@carolesessegnon.com** (remplace bonjour@)
- Téléphone : **+225 07 20 00 95 20**
- Le bloc « Réserver un rendez-vous en boutique » est remplacé par « La Maison vous accompagne » avec un bouton « Échanger avec la Maison ». Il n'y a plus de prise de rendez-vous en boutique à gérer.

## 7. Passeport numérique : 5 tentatives

Commit `c9c6718` et `1b0e8a7`

- La saisie est bloquée après **5 tentatives** erronées, au lieu de 3.
- Le message de blocage invite à écrire à contact@carolesessegnon.com.
- Si le back-office gère le déblocage d'une saisie suspendue, la règle des 5 essais s'applique.

## 8. Fiche produit : couleur — vraies variantes par pièce, de nouveau sélectionnable

Commits `5b5f684`, `757b30c`, `4f1c981`, puis remplacé le 27/10

Historique court : un sélecteur de couleur existait (commit `5b5f684`), a été retiré à la demande de la cliente (commits `757b30c`, `4f1c981`, la couleur restant affichée en texte seul), puis remis le 27/10 — cette fois avec de vraies variantes par pièce au lieu d'un état de démonstration partagé.

Chaque pièce qui propose plusieurs couleurs porte maintenant un tableau `variants` :

```js
variants: [
  { label: 'Noir Ébène',  hex: '#2E2724' },
  { label: 'Cuir naturel', hex: '#C2A079' },
  { label: 'Bordeaux',     hex: '#6A2430' }
]
```

- Concerne **Huperano, Sikadi et Wèlè** (3 coloris chacune pour l'instant). **Radah, Nafi et Ayaba** n'ont pas de variante de couleur et n'affichent plus rien à cet endroit.
- La couleur se choisit via une pastille carrée de la couleur réelle (plus de texte seul, plus de cercle) : cliquer dessus change le libellé affiché et la photo principale de la fiche.
- **Non géré pour l'instant — à prévoir côté back-office si besoin** : le panier et la commande ne retiennent pas la couleur choisie. Le clic sur « Ajouter au panier » n'envoie que l'identifiant de la pièce et la quantité ; la couleur sélectionnée à l'écran n'est pas transmise. Si l'atelier a besoin de savoir quelle couleur préparer, il faudra ajouter un champ `variant` à la ligne de panier et le faire remonter jusqu'à la commande (même logique que le message cadeau, point 1).
- Le prix et le stock restent communs à toutes les couleurs d'une même pièce : pas de prix ni de stock par variante à ce stade. À confirmer si c'est le fonctionnement voulu.

## 9. Formulaire de contact : pièce jointe

Commit du 24/10 (non numéroté)

- Le champ « Pièce jointe » est resté un envoi de fichier classique (un seul fichier, aucun type ni poids limité côté interface) ; seul son habillage visuel a changé. Pas de nouveau champ ni de changement de contrat de données pour le back-office.

## 10. Coordonnées de contact : source unique

Commit du 27/10

- Les quatre cartes de canaux de la page Contact (WhatsApp, Téléphone, Chat en direct, Email) sont supprimées. Elles étaient décoratives : aucun lien, texte générique répété. **« Chat en direct » disparaît** — aucun chat n'était branché derrière, et rien n'est prévu côté back-office.
- WhatsApp et le téléphone sont repliés dans le bloc latéral de la page Contact, et deviennent cliquables (`mailto:`, `tel:`, `wa.me`).
- **Point important** : l'e-mail et le téléphone étaient écrits en dur à cinq endroits du site. Ils sont désormais regroupés dans une constante unique `CONTACT` en tête de `index.html` :

```js
const CONTACT = {
  email: "contact@carolesessegnon.com",
  tel: "+225 07 20 00 95 20",
  telBrut: "2250720009520",        // pour tel: et wa.me
  horaires: "Lundi – samedi, 9h – 18h (GMT)"
};
```

- Le bloc Contact, les mentions légales, la réponse FAQ « Puis-je vous joindre par téléphone ou par WhatsApp ? » et le message de blocage du passeport numérique y puisent tous. **Changer le numéro ou l'e-mail à un seul endroit le change partout sur le site.**
- Le numéro WhatsApp est le même que le numéro de téléphone. Si la Maison ouvre une ligne WhatsApp distincte, il faudra ajouter un champ séparé dans cette constante.
- Si ces coordonnées doivent un jour être pilotées depuis le back-office, c'est cette constante qu'il faudra alimenter.

## 11. Checkout : coordonnées du destinataire, code postal, moyens de paiement

Commit du 27/10

- **Adresse de livraison** : deux nouveaux champs, **e-mail** (facultatif) et **téléphone** (obligatoire) du destinataire — distincts des coordonnées de l'acheteur saisies plus haut dans « Coordonnées ». Objectif : que le livreur puisse joindre la personne qui réceptionne le colis, même si ce n'est pas elle qui a payé (cas d'un cadeau envoyé à quelqu'un d'autre).
- Nouveau champ **code postal** (facultatif), avec une note affichée sous le champ précisant qu'il ne concerne que les livraisons hors Côte d'Ivoire. Aucun champ « pays » n'a été ajouté : rien ne conditionne automatiquement l'affichage de cette note, c'est une indication textuelle. ⚠️ **Depuis le 16/11, ce champ devient obligatoire pour toutes les livraisons — voir point 17.**
- **Moyens de paiement** : « Carte de crédit » est renommé **« Carte bancaire »** (cohérent avec le reste du site). **« Paiement en espèces » est retiré** : il ne reste que Carte bancaire et Mobile money. Si le back-office avait prévu une réconciliation pour les règlements en espèces à la livraison, elle n'a plus lieu d'être pour les nouvelles commandes.
- **Commande sans compte** : vérifié, déjà possible aujourd'hui — aucune étape du tunnel n'exige une connexion, le bouton « Se connecter » reste une option. Rien à changer ici, mentionné pour mémoire. ⚠️ **Depuis le 02/11, ce point est encadré par un choix explicite à l'entrée du paiement — voir point 13.**

## 12. Bannière de cookies

Commit du 27/10

- Une bannière s'affiche en bas de toutes les pages à la première visite, avec deux boutons **Accepter** / **Refuser** et un lien vers la Politique de confidentialité.
- Le choix est mémorisé uniquement dans le navigateur du visiteur (`localStorage`), pour ne plus réafficher la bannière. **Rien n'est envoyé ni enregistré côté serveur** : pas de champ, pas de table à prévoir pour l'instant.
- Le site n'a aujourd'hui aucun cookie de mesure d'audience ou publicitaire réellement actif derrière ce choix — la bannière anticipe un futur outil (analytics) qui n'est pas encore branché. Si un tel outil est ajouté plus tard, il devra respecter le choix mémorisé (ne pas se charger si « Refuser »).
- Si la Maison a besoin un jour de prouver le consentement (obligation légale, audit), il faudra faire remonter ce choix au serveur avec sa date — ce n'est pas le cas actuellement.

## 11. Cadeau : une carte par pièce (remplace le cadeau unique)

Commit du 27/10

**Ceci remplace le point 1.** Le message cadeau n'est plus unique pour toute la commande : **chaque pièce porte sa propre carte**.

### Ce que reçoit le back-office

Chaque ligne de commande porte un champ `gift`, soit `null`, soit :

| Champ | Type | Règle |
|---|---|---|
| `gift.kind` | `"message"` ou `"vierge"` | `"vierge"` = carte vierge, à remplir à la main par le client |
| `gift.message` | texte | 250 caractères maximum ; **vide** quand `kind` vaut `"vierge"` |

- **Une seule carte par ligne**, quelle que soit la quantité. Une ligne à 2 exemplaires reçoit une carte, pas deux.
- L'ancien champ `gift` au niveau de la commande n'est plus la source : il ne faut plus le lire.
- ⚠️ **Depuis le 16/11, le champ `gift.to` (prénom du destinataire) est retiré** : le champ de saisie correspondant a été supprimé du formulaire à la demande de la cliente. Si le back-office le lisait, il faut l'enlever — il ne sera plus jamais rempli.

### Point important : la règle d'héritage ne concerne pas le back-office

Dans le panier, le client dispose de deux niveaux :

1. une carte **globale** (encadré Récapitulatif, « Le plaisir d'offrir ») ;
2. une carte **par pièce**, qui prime sur la globale ;
3. un retrait par pièce (« Ne pas offrir cette pièce »), qui l'emporte sur les deux.

**Cette résolution est faite côté site avant l'envoi.** Le back-office reçoit déjà le résultat ligne par ligne et n'a aucune logique de repli à implémenter.

### Reste à faire

Rien n'est encore enregistré : comme le reste du site, la commande ne vit que dans la page. Le back-office devra stocker `gift` par ligne de commande et le faire remonter sur le bon de préparation, pour que l'atelier glisse la bonne carte dans chaque écrin.

## 13. Panier : pop-up « Se connecter / Créer un compte / Continuer en tant qu'invité »

Commit du 02/11

- Quand un visiteur **non connecté** clique sur « Passer au paiement » depuis le panier, un pop-up s'affiche désormais avant d'accéder au paiement, avec trois choix : « Se connecter », « Créer un compte » ou « Continuer en tant qu'invité ».
- « Se connecter » et « Créer un compte » renvoient vers l'écran de connexion/inscription déjà existant sur le site.
- « Continuer en tant qu'invité » ferme le pop-up et poursuit normalement vers le paiement : **le mode invité reste pleinement disponible**, ce pop-up est un choix explicite, pas un blocage.
- Un visiteur déjà connecté ne voit pas ce pop-up : il accède directement au paiement, comme avant.
- Aucun nouveau champ de données : ce pop-up ne change rien à ce que reçoit le back-office, seulement le parcours affiché avant d'y arriver.
- ⚠️ **Bug corrigé le 05/12, puis revu le même jour.** Premier correctif : sous 700 px de large, la fenêtre devenait défilable en elle-même (les deux panneaux passaient l'un sous l'autre et dépassaient l'écran, avec `overflow: hidden` qui rendait le bouton « invité » inatteignable). **La cliente a demandé qu'il n'y ait aucun défilement à faire** : l'image décorative de la clé est masquée sous 700 px, les boutons ne sont plus positionnés en absolu sur l'image mais s'enchaînent normalement sous le titre, et les hauteurs minimales forcées sont retirées — la fenêtre entière tient maintenant dans l'écran sans défiler, vérifié jusqu'à 600 px de hauteur d'écran.
- ⚠️ **Second bug trouvé pendant la vérification du premier (05/12)** : la bannière de cookies (même z-index que cette fenêtre, affichée après elle dans la page) passait visuellement **par-dessus** le bas de la fenêtre sur un petit écran, cachant une partie du bouton « Continuer en tant qu'invité » tant que les cookies n'avaient pas été acceptés ou refusés. La fenêtre passe maintenant au-dessus de la bannière de cookies. Aucune donnée concernée dans les deux cas.

## 14. Adresse de livraison : nouveaux champs (nom de l'adresse, second téléphone, ville, pays)

Commit du 02/11

Quatre champs ajoutés à l'adresse de livraison, en plus de ceux déjà listés au point 11 :

| Champ | Type | Règle |
|---|---|---|
| `adresse_nom` | texte | facultatif — nom donné à l'adresse par le client (ex. « Maison », « Bureau ») — ⚠️ **retiré le 05/12, voir point 21** |
| `tel_livraison2` | texte | facultatif — second numéro de téléphone du destinataire, révélé par le lien « Ajouter un numéro » — ⚠️ **retiré le 05/12, voir point 21** |
| `ville` | texte | **obligatoire** |
| `pays` | liste | **obligatoire** — Côte d'Ivoire par défaut ; options actuelles : Côte d'Ivoire, Sénégal, France, Autre |

- Le champ **Pays/Région** est nouveau : jusqu'ici aucun champ pays n'existait (point 11 précisait justement qu'aucun champ pays n'était nécessaire). La liste d'options ci-dessus est un point de départ, à confirmer/compléter côté back-office selon les pays réellement livrés.
- Le champ **Ville** n'existait pas non plus ; il est désormais obligatoire, à la suite de « Plus de précision ».
- Le retrait en boutique (« En magasin ») n'a volontairement pas été réintroduit : la livraison à domicile reste le seul mode, conformément à la décision prise au point 2.

## 15. Livraison : « à moi-même / à quelqu'un d'autre », et adresses enregistrées dans l'espace client

Commit du 02/11

- **Choix du destinataire** : en haut du bloc « Adresse de livraison », le client choisit désormais « Je livre à moi-même » ou « Je livre à quelqu'un d'autre ». ⚠️ **Depuis le 16/11, ce choix n'existe plus du tout — voir point 18.**
  - Avec « à moi-même » : la civilité, le prénom/nom du destinataire, son e-mail et son téléphone (et le second numéro) ne sont plus demandés — on réutilise les coordonnées déjà saisies plus haut, dans « Coordonnées » (celles de l'acheteur). ⚠️ **Depuis le 16/11, ce point n'est plus vrai pour la civilité et le prénom/nom — voir point 17.**
  - Avec « à quelqu'un d'autre » : tous ces champs réapparaissent, inchangés par rapport au point 11. ⚠️ **Depuis le 16/11, l'e-mail du destinataire n'est plus demandé — voir point 17.**
  - Le back-office doit donc prévoir que, pour certaines commandes, le nom/contact du destinataire soit absent de la ligne de livraison : dans ce cas, c'est l'acheteur lui-même qui réceptionne, ses coordonnées déjà connues (`email`/`tel` de l'étape « Coordonnées ») font foi.

- **Nouvel onglet « Mes adresses »** dans l'espace client (menu Mon compte, après « Mes pièces ») : liste des adresses nommées du client (nom de l'adresse, prénom, nom, adresse, ville, téléphone), avec suppression et ajout d'une nouvelle adresse via un petit formulaire. ⚠️ **Cet onglet existe toujours tel quel (non concerné par le point 21) ; seul son usage dans le tunnel de commande (ci-dessous et point 16) est retiré.**
  - Ceci répond directement à la remarque du point 14 : donner un nom à une adresse n'avait de sens que si elle pouvait être gérée dans la durée.
  - **Toujours en maquette** : les adresses ajoutées ou supprimées ne vivent que dans la page (deux adresses de démonstration au chargement, « Maison » et « Bureau »). Rien n'est encore enregistré côté serveur.
  - À prévoir côté back-office : une table d'adresses par client (nom, destinataire, rue, ville, code postal, téléphone).

## 16. Checkout connecté : coordonnées en lecture seule et sélection d'une adresse enregistrée

Commit du 02/11

⚠️ **Le deuxième et le troisième point ci-dessous (sélection d'une adresse enregistrée dans le tunnel) sont retirés depuis le 05/12 — voir point 21.** Le premier point (coordonnées en lecture seule) ne concerne de toute façon plus l'étape Livraison depuis le point 20 (le bloc Coordonnées y a été retiré).

- **Coordonnées (e-mail, téléphone)** à l'étape 1 du paiement : pour un visiteur **connecté**, ces deux champs ne sont plus des champs de saisie — ils affichent en lecture seule l'e-mail et le téléphone du compte, avec un lien « Modifier » qui renvoie vers Mon compte → Informations. Un visiteur non connecté continue de les saisir normalement.
- **Sélection d'une adresse enregistrée** : complète directement le point 15 (« rien n'est encore relié au formulaire de livraison »). Un visiteur connecté voit désormais, dans le bloc « Adresse de livraison », ses adresses enregistrées (celles du point 15) sous la même forme de carte que dans « Mes adresses » (nom de l'adresse, destinataire, rue et ville, téléphone), cliquables pour les choisir, plus une carte « + Nouvelle adresse ».
- **Dès qu'une adresse enregistrée est sélectionnée, tous les champs de saisie disparaissent** (civilité, prénom/nom et téléphone du destinataire le cas échéant, nom de l'adresse, rue, complément, code postal, ville, pays) : seule la carte choisie reste affichée, rien à ressaisir. Les champs ne réapparaissent (vides) que si « + Nouvelle adresse » est sélectionnée.
- Pour le back-office, ceci ne change pas les champs envoyés avec la commande (toujours ceux des points 11 et 14) : seule la manière de les renseigner change, à partir d'une adresse déjà connue plutôt que d'une saisie à chaque fois. Techniquement, le contenu de l'adresse choisie devra être transmis avec la commande puisqu'il n'y a plus de champs visibles à lire pour le reconstituer.
- La carte sélectionnée n'est pas modifiable en place : pour corriger une adresse enregistrée, il faut passer par « Mes adresses ».

## 17. Livraison : champs réorganisés selon le croquis de la cliente, téléphone scindé en indicatif + numéro

Commit du 16/11

À la demande de la cliente (croquis manuscrit transmis par photo), le bloc « Adresse de livraison » est réorganisé et complété. **Ceci modifie ce que décrivaient les points 11, 14 et 15** pour les commandes livrées à partir de maintenant.

Nouvel ordre d'affichage : Pays/Région, Civilité, Prénom/Nom, Entreprise, Nom de l'adresse (facultatif), Adresse, Plus de précision, Ville, Code postal, Indicatif + Numéro de téléphone.

Ce qui change pour les données reçues :

| Champ | Changement |
|---|---|
| `pays` | Déplacé en tête du bloc (le champ lui-même ne change pas, voir point 14) |
| `civilite` | **Désormais demandée dans tous les cas**, y compris « Je livre à moi-même » — annule ce que disait le point 15 sur ce point |
| `prenom` / `nom` | Idem : demandés dans tous les cas, plus seulement pour « à quelqu'un d'autre » |
| `entreprise` | **Nouveau champ**, texte, facultatif |
| `email_livraison` | **Retiré.** Le site ne redemande plus l'e-mail du destinataire ; l'e-mail de l'acheteur (saisi dans « Coordonnées ») reste la seule adresse e-mail de la commande |
| `codepostal` | **Devient obligatoire.** La note « uniquement pour les commandes hors Côte d'Ivoire » (point 11) est retirée : le champ est désormais demandé pour toutes les livraisons, y compris en Côte d'Ivoire — ⚠️ **revu le 05/12, voir point 21 : le champ est redevenu masqué pour la Côte d'Ivoire, mais désormais par un vrai lien avec le champ Pays** |
| `indicatif` | **Nouveau champ**, liste : Côte d'Ivoire (+225), Sénégal (+221), France (+33), Autre. Valeur par défaut +225 — ⚠️ **retiré le 05/12, voir point 21** |
| `tel_livraison` | **Ne contient plus que le numéro local** (ex. « 07 00 00 00 00 ») — l'indicatif est désormais dans le champ `indicatif` séparé, alors qu'il était inclus dans ce même champ auparavant (ex. « +225 07 00 00 00 00 ») — ⚠️ **revu le 05/12 : `indicatif` disparaît, `tel_livraison` reprend le numéro complet avec indicatif inclus, voir point 21** |

**Point d'attention pour le back-office** : pour reconstituer le numéro complet, il faut désormais concaténer `indicatif` + `tel_livraison`, et non plus lire `tel_livraison` seul. ⚠️ **Ceci ne vaut plus depuis le 05/12 — voir point 21.**

Le choix « Je livre à moi-même / à quelqu'un d'autre » (point 15) reste affiché, mais ne change plus que l'affichage du second numéro de téléphone facultatif et de la note « pour que le livreur puisse joindre le destinataire » : la civilité, le prénom/nom et le téléphone sont désormais communs aux deux cas. ⚠️ **Depuis le 16/11 (toujours le même jour), ce paragraphe n'est plus vrai : voir point 18, ce choix est retiré.**

La sélection d'une adresse enregistrée (point 16) n'est pas affectée dans son principe : elle masque toujours l'ensemble de ces champs, carte choisie ou « + Nouvelle adresse ».

## 18. Livraison : le choix « à moi-même / à quelqu'un d'autre » est retiré, « Mode de réception » devient une ligne d'info

Commit du 16/11

**Ceci annule la première puce du point 15 et le dernier paragraphe du point 17.**

- Le choix « Je livre à moi-même / Je livre à quelqu'un d'autre » n'existe plus du tout sur la page, à la demande de la cliente. Depuis le point 17, la civilité, le prénom/nom et le téléphone du destinataire sont déjà demandés dans tous les cas : ce choix ne servait donc plus qu'à révéler le second numéro de téléphone facultatif.
- Le lien **« Ajouter un numéro »** (second numéro de téléphone, champ `tel_livraison2`) reste disponible, mais **affiché pour toutes les commandes**, juste après le champ Numéro de téléphone — plus besoin de choisir « à quelqu'un d'autre » pour le faire apparaître.
- **Aucun champ ne disparaît côté données** : `civilite`, `prenom`, `nom`, `tel_livraison`, `tel_livraison2` restent exactement ceux du point 17. Seul le chemin pour y arriver dans l'interface change.
- **« Mode de réception » devient une simple ligne d'information**, affichée à droite du titre (« Livraison à votre adresse · À partir de 2 000 FCFA »), sans encadré ni effet de sélection : avec un seul mode de livraison disponible (le retrait en boutique ayant été retiré, point 2), l'ancien encadré donnait à tort l'impression d'un choix possible. Changement d'habillage uniquement, aucun champ de données concerné.

## 19. Catalogue : nouveau champ « genre » (Femme / Homme), navigation associée

Commit du 28/11

- Chaque pièce porte désormais un champ `genre` (`'Femme'` ou `'Homme'`). Toutes les pièces existantes sont pour l'instant `genre: 'Femme'` — aucune pièce homme n'existe encore dans le catalogue.
- Le menu principal propose une entrée dépliable « Les Pièces » (flèche, plus de lien direct) qui révèle Tout / Femme / Homme ; le choix filtre la page catalogue et le titre affiche alors « Les Pièces Femme » ou « Les Pièces Homme ».
- **À prévoir côté back-office** : un champ `genre` par pièce dans le catalogue, à renseigner pour toute future pièce homme. Sans valeur `'Homme'` sur au moins une pièce, le filtre « Homme » affiche un catalogue vide — c'est attendu tant qu'aucune pièce homme n'est ajoutée.

## 20. Paiement : le bloc « Coordonnées » (e-mail / téléphone de l'acheteur) est retiré de l'étape Livraison

Commit du 28/11

**Modifie le point 16.**

- Le bloc « Coordonnées » en haut de l'étape 1 (Livraison) — qui affichait l'e-mail et le téléphone du compte pour un visiteur connecté, ou les demandait en saisie pour un invité — est retiré, à la demande de la cliente.
- **Visiteur connecté** : aucun changement de fond, l'e-mail et le téléphone restent ceux du compte ; ils ne sont simplement plus affichés/modifiables depuis cette page.
- **⚠️ Visiteur non connecté (invité)** : plus aucun champ e-mail ni téléphone de l'acheteur n'est demandé par défaut sur cette étape. Le seul e-mail encore collecté est celui, facultatif, de l'adresse de facturation (`factemail`), si le client active « Adresse de facturation différente ». Le seul téléphone encore collecté est celui du destinataire de la livraison (`tel_livraison`, point 17), qui peut être la même personne que l'acheteur sans que ce soit garanti.
- **Point d'attention pour le back-office** : une commande passée en invité peut désormais arriver sans aucune adresse e-mail exploitable pour une confirmation de commande. À signaler à la cliente si une confirmation par e-mail est nécessaire : il faudra soit réintroduire un champ e-mail obligatoire dans le tunnel invité, soit accepter que certaines commandes invité n'aient pas de contact e-mail.

## 21. Livraison : formulaire simplifié d'après le croquis de la cliente, code postal lié au pays, adresses enregistrées retirées du tunnel

Commit du 05/12

À la demande de la cliente (nouveau croquis), le bloc « Adresse de livraison » de l'étape 1 du paiement est simplifié. **Ceci modifie ce que décrivaient les points 11, 14, 15, 16 et 17.**

Nouvel ordre d'affichage, et la totalité des champs désormais demandés : Pays/Région, Prénom/Nom, Entreprise (facultatif), Adresse, Appartement/suite (facultatif), Ville, Code postal (si pertinent, voir plus bas), Téléphone.

### Champs retirés

| Champ | Ce qui change |
|---|---|
| `civilite` | **Retiré.** Plus demandé du tout. |
| `adresse_nom` | **Retiré.** Le client ne nomme plus son adresse dans le tunnel (point 14). |
| `indicatif` | **Retiré.** Le téléphone redevient un champ unique, indicatif inclus (ex. « +225 07 00 00 00 00 »), comme avant le point 17. |
| `tel_livraison2` | **Retiré**, avec le lien « Ajouter un numéro » qui le faisait apparaître. Il n'y a plus de second numéro de téléphone. |

### Code postal : de nouveau masqué pour la Côte d'Ivoire, mais désormais réactif au pays choisi

Le point 17 l'avait rendu obligatoire pour tous les pays. Depuis ce commit :
- **masqué et non envoyé** quand `pays` vaut « Côte d'Ivoire » ;
- **affiché et obligatoire** pour tout autre pays (Sénégal, France, Autre) ;
- ce comportement est réactif : si le client change le champ Pays/Région, le champ Code postal apparaît ou disparaît immédiatement, sans recharger la page.

Le back-office doit donc accepter que `codepostal` soit absent de la commande selon le pays choisi — ce n'est pas un oubli du client.

### Les adresses enregistrées disparaissent du tunnel de commande

Le sélecteur de cartes « Utiliser une adresse enregistrée » / « + Nouvelle adresse » (points 15 et 16) **est entièrement retiré de l'étape Livraison**. Un client connecté voit désormais le même formulaire vide que tout le monde, à chaque commande.

**L'onglet « Mes adresses » de l'espace client (point 15) n'est pas concerné et continue d'exister tel quel** — seule la case de son utilisation automatique en tunnel de commande disparaît.

### Nouveau champ `saveCoords`

Une case à cocher **« Sauvegarder mes coordonnées pour la prochaine fois »** remplace le sélecteur d'adresses. Champ : `saveCoords`, booléen, décoché par défaut.

⚠️ **Ce champ n'est câblé à rien pour l'instant.** Cocher la case ne sauvegarde rien nulle part (ni `localStorage`, ni compte, ni serveur) : c'est une intention affichée, à implémenter. Quand le back-office s'en empare, il faudra décider : pour un client connecté, l'enregistrer comme une nouvelle entrée de « Mes adresses » ? Pour un invité, proposer la création de compte ? Ce choix reste ouvert.

### Autres changements, sans impact sur les données

- « Plus de précision » est renommé **« Appartement, suite, etc. (facultatif) »** — même champ `precision`, seul le libellé change.
- Un petit « ? » apparaît à côté du champ Téléphone, avec une bulle d'aide (« Pour que le livreur puisse vous joindre en cas de besoin. ») au survol — aucune donnée concernée.

## Sans impact back-office

Mise en page de la fiche produit (galerie, structure, alignements, centrage des sections, bouton « Ajouter aux favoris ») et de la FAQ, y compris un bug corrigé où les questions restaient invisibles après un changement de catégorie ; contenu supplémentaire ajouté dans les quatre catégories de FAQ existantes (pas de nouvelle catégorie) ; retrait de la ligne de matière (« Cuir de vachette, tannage végétal »…) de la fiche produit — la donnée existe toujours et reste utilisée dans le panier et la commande, seul l'affichage change ; reformulation du toast d'ajout au panier (« Cette pièce a été ajoutée au panier ») ; retrait du bouton « Acheter maintenant », du sélecteur de quantité et de la ligne de repères Atelier / Numérotation / Passeport numérique sur la fiche produit ; renommage « Passeport numérique » ; corrections d'orthographe ; footer, newsletter et page La Maison ; correction d'un bug d'affichage où la photo de la pièce s'étirait dans le panier et sur la page de détail de commande dès qu'une carte cadeau était ajoutée (l'image était étirée par la hauteur du bloc cadeau à côté d'elle — purement visuel, aucune donnée concernée) ; police des titres (« --font-display ») passée brièvement de Bodoni Moda à Celias puis revenue à Bodoni Moda sur demande de la cliente — un seul réglage dans `typography.css`, aucune donnée concernée ; ajout d'une section « Le passeport numérique » sur la page d'accueil (juste après le Coffret Signature), à la demande de la cliente pour mettre en avant cette fonctionnalité — texte et lien vers la page existante uniquement, aucune nouvelle donnée ; nouveau texte pour cette même section (16/11) ; nouveau texte pour chacun des deux cas de la carte cadeau (« Message » / « Carte vierge »), simple reformulation ; choix « Je livre à moi-même / à quelqu'un d'autre » déplacé à droite du titre « Mode de réception », libellés raccourcis en « Moi-même » / « Quelqu'un d'autre » pour tenir sur la ligne — aucun champ ne change, `pourQui` garde les mêmes valeurs `'moi'`/`'autre'` ; corrections suite à une revue UX du tunnel de commande (aucun champ de données concerné) — les champs de l'étape Livraison ne sont plus effacés quand on revient en arrière depuis l'étape Paiement (ils étaient perdus faute d'être rattachés à l'état de l'application) ; le bouton retour de l'étape Paiement a désormais un intitulé accessible pour les lecteurs d'écran ; les messages de champ obligatoire sont en français au lieu de l'anglais par défaut du navigateur ; le bouton de l'étape Livraison dit « Continuer vers le paiement » (il ne menait pas encore au paiement, contrairement à son ancien intitulé identique à celui de l'étape Paiement) ; la bannière de cookies est plus compacte sur mobile ; points de finition de la même revue UX — placeholders du titulaire de carte plus naturels (Kouassi / Jean au lieu de Fols / Biran), mention « Visa · Mastercard » à côté de « Carte bancaire », phrase de sécurité (cadenas + HTTPS) déplacée avant les champs de carte au lieu d'après — aucun champ de données concerné ; le bouton de discussion flottant (bas droite) alterne désormais toutes les secondes entre son icône habituelle et le logo de la Maison, simple animation ; fenêtre « Le plaisir d'offrir » du panier réorganisée — les onglets « Message » / « Carte vierge » remontés juste sous le titre, la phrase d'explication mise en encadré « info » et reformulée (« accompagnera les pièces qui n'ont pas déjà leur propre message » au lieu de « sans message propre », pour lever l'ambiguïté), même reformulation reprise dans le récapitulatif du panier — aucun champ de données concerné ; accordéon de la fiche produit réorganisé et renommé — « Matière et fabrication » devient « Description » (même texte), un nouvel onglet « Règles de tendresse » (résumé + même contenu que la page dédiée) est ajouté, l'ordre devient Description / Règles de tendresse / Passeport numérique / Livraison et retours ; le contenu « Livraison et retours » est aussi affiché en bas de la page de détail d'une commande (texte statique, repris de la fiche produit) — aucun champ de données concerné. les paires de champs côte à côte (Prénom/Nom, Nom/Prénoms du titulaire de carte, etc. — 6 endroits au total : livraison, facturation, carte bancaire, connexion/inscription, profil) s'empilent désormais un par ligne sous 700px de large, au lieu de rester côte à côte en version réduite — aucun champ de données concerné, seule la mise en page mobile change.
