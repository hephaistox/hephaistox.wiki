# Agora — concepts

[English version](Agora-concepts-en)

## Person.

`agora.entity.person`

### Définition

Une **personne** est quelqu'un à qui un écrit peut être attribué. Une personne a un id et
un nom affiché.

Une personne n'a pas forcément de compte. Victor Hugo est une personne d'agora : une œuvre
lui est attribuée, mais il ne se connecte jamais.

**Auteur** est un rôle d'une personne pour un document : celle à qui il est attribué. Ce
n'est pas une sorte de personne.

Ailleurs, une personne est désignée par son seul `:id`, par exemple comme auteur d'une
œuvre : voir `agora.value.reference`. Un propriétaire ou un contributeur est un utilisateur. Son nom se lit dans les personnes, il n'est jamais copié.

Les personnes que nomment les cas d'usage, avec ou sans compte, sont dans
`agora/use_cases/persons.edn`.

### Buts

- Dire **qui répond** d'un écrit.
- Créditer un **auteur public** qui n'utilise pas agora.
- N'afficher jamais qu'un nom, jamais un id.

### Exemples

```clojure
{:id #uuid "61a3d5a4-a94a-4e02-9e1e-0db6f5c03503" :name "Hephaistox"}   ; an account
{:id #uuid "6dee51b8-bd9b-4104-aefc-e082c0e1644c" :name "Victor hugo"}  ; an author without an account
{:id #uuid "00000000-0000-0000-0000-000000000001" :name "Agora"}        ; the platform itself, an account
```

« Agora » est l'utilisateur qui détient les contenus de la plateforme : le vocabulaire des
types et l'exemple de la page d'accueil.

### Liens

Aucun : c'est le premier concept.

## User.

`agora.entity.user`

### Définition

Un **utilisateur** est une personne qui a un **compte** : il se connecte à agora et y
écrit, avec son compte Google ou avec un mot de passe.

Tout utilisateur est une personne. Toute personne n'est pas un utilisateur :

|                                 | personne | utilisateur                   |
|---------------------------------|----------|-------------------------------|
| a un nom affiché                | oui      | oui                           |
| peut se voir attribuer un écrit | oui      | oui                           |
| se connecte, écrit dans agora   | non      | oui                           |
| nom affiché unique              | non      | oui, parmi les utilisateurs   |

Le nom affiché d'un utilisateur est unique. Celui d'une personne sans compte ne l'est pas :
deux auteurs cités peuvent partager un nom.

### Buts

- Savoir **qui agit** dans agora, et le vérifier à la connexion.
- Distinguer ceux qui écrivent dans agora de ceux qu'agora cite.
- Empêcher un utilisateur de se faire passer pour un autre : un nom affiché ne désigne
  qu'un seul utilisateur. Les noms sont comparés sans tenir compte de la casse ni des
  accents.

### Exemples

- « Hephaistox » est un utilisateur : il se connecte avec Google. Il a enregistré l'œuvre
  « Les misérables ».
- « Victor hugo » est une personne sans compte : cette œuvre lui est attribuée, mais il ne se connecte jamais.
- « Agora » est un utilisateur : le compte qui détient les contenus de la plateforme. Ses
  contenus appartiennent à un utilisateur, il répond donc aux objections qui leur sont
  faites.

### Liens

- `agora.entity.person` : un utilisateur est une personne qui a un compte.

Les utilisateurs que nomment les cas d'usage sont dans `agora/use_cases/users.edn`. Chacun
ne contient que ce que le compte ajoute à sa personne : `{:id :provider :provider-id}`. Le
`:provider-id` est l'id du compte chez son fournisseur : chez Google, le lien OAuth ; pour
un mot de passe, l'identifiant de connexion, agora étant le fournisseur. Ce n'est jamais le
`:id` d'agora. Son nom est celui de sa personne. Pas d'e-mail, pas de mot de passe.

## Document.

`agora.entity.document`

### Définition

Un **document** est l'unité d'écriture d'agora. Tout ce qui s'écrit dans agora est un
document : une définition, un article, une œuvre citée, une publication.

Un document a, en plus de son identité :

- son **contenu**, ce qu'il dit (`:content`) : un **titre**, le plus souvent un **texte**,
  ses citations et sa **date de publication**. Une fois publié, le contenu ne change plus ;
- une **langue** ;
- un **propriétaire** : l'utilisateur qui en répond, désigné par son `:id` : celui qui l'a
  écrit, ou le compte qui détient les contenus de la plateforme, « Agora » ;
- pour une œuvre, un **auteur** : la personne à qui elle est attribuée, avec ou sans
  compte ;
- un **horodatage**, quand son propriétaire a prouvé qu'il existait à une date
  (`agora.value.timestamp`).

La date de publication (`:published-at`) est un `#inst` EDN, en UTC.

Ses autres attributs sont décrits par `agora.value.type`, `agora.value.name`, `agora.value.version` et
`agora.value.identity`.

### Buts

- Un seul concept pour tout ce qui s'écrit. Les mêmes règles valent partout : versions,
  langues, citations.
- Toujours savoir qui répond de ce qui est écrit.

### Exemples

Le plus petit document de l'exemple de la page d'accueil :

```clojure
{:lang :fr
 :content {:title "Ma voiture est rapide"
           :text "Ma voiture est rapide."
           :inputs []
           :published-at #inst "2026-08-28T12:39:01Z"}}
```

Son propriétaire est « Agora ».

### Liens

- `agora.entity.person` : le propriétaire est une personne.
- `agora.entity.user` : un utilisateur écrit le document.
- `agora.value.lang` : chaque document est dans une seule langue.

## Publication.

`agora.entity.publication`

### Définition

Une **publication** est un document de type `:publication` qui rassemble un ensemble de
changements. Elle a un titre, un **texte** (une phrase qui décrit son changement), une
langue, un propriétaire et un **statut** :

- `:open` : elle est encore en cours d'écriture. Ses documents sont des brouillons.
- `:closed` : elle est publiée. Ses documents sont publiés et figés.
- `:canceled` : son propriétaire l'a abandonnée. Elle garde ses brouillons, figés, jamais
  publiés : rien n'est perdu. Son nom reste pris : le statut ne fait pas partie de
  l'identité.

Tout document qui n'est pas une publication appartient à **exactement une** publication :
celle qui l'a créé, sa **publication d'origine** (`from-publication`). Elle ne change
jamais.

Dans une publication ouverte, les brouillons **peuvent se citer entre eux**. C'est la seule
exception à la règle qui interdit de citer un brouillon : ils sont publiés en même temps,
donc une fois la publication fermée, plus aucune citation ne vise un brouillon. Un
brouillon ne peut pas être cité depuis une autre publication.

Dans la publication, un brouillon cite un autre brouillon par son **`:id`** : il n'a pas
encore de mineure, son id est ce qui le relie aux autres. La citation s'écrit `{:id "…"}`
dans `:inputs`, et le lien `[[id:…|label]]` dans le texte.

**Publier** une publication, c'est la fermer. À ce moment :

- chaque brouillon reçoit sa mineure : celle qui suit la dernière déjà publiée pour la même
  majeure, ou 0 s'il n'y en a pas. Si une autre publication a publié une mineure entre-temps,
  elle vient après celle-ci ;
- chaque citation par `:id` devient une citation par tnlr `(type, name, language, major)`,
  comme toute citation publiée.

Une publication ne contient que des documents **de sa langue**. La même publication existe
en plusieurs langues sous un seul nom, comme tout document. Ses documents citent librement
des documents d'autres langues, qu'elle ne contient pas.

Une publication **n'affirme rien** et n'est pas contestée. Ce qui tient ensemble est porté
par les documents qui se citent : une déduction affirme que sa conclusion découle de ses
entrées, un article que son raisonnement tient. Ce sont ces documents qu'on conteste, pas la
publication qui les a publiés. Comme tout type, `:publication` est décrit par le document
`type-publication`.

Un document publié est figé : son identité, son propriétaire et son contenu ne changent
jamais. Seul son horodatage peut être ajouté, puis complété. Pour le **corriger**, son auteur en publie une nouvelle version
dans une nouvelle publication. L'ancienne publication reste lisible telle qu'elle était.

Une publication n'a qu'une **majeure** : ni mineure, ni brouillon. Son statut tient lieu de
brouillon. Ouverte, elle est modifiée sur place, titre compris. Fermée, elle est figée pour
toujours. Elle se corrige par une nouvelle publication, une mineure n'aurait donc pas de
sens.

Le propriétaire d'une publication ouverte peut **inviter** d'autres utilisateurs à y
contribuer : ses **contributeurs** (`:contributors`, chacun `{:id}`). Sans invitation, personne d'autre n'y écrit. Chaque
document nomme son propre propriétaire (`:owner`) : celui qui l'a écrit, le propriétaire de
la publication ou un contributeur. L'invitation vaut pour cette publication seulement, pas
pour ses autres majeures, et peut être révoquée.

Tant qu'une publication est ouverte, on continue de la modifier. Une **nouvelle majeure**
n'est créée qu'une fois la dernière fermée : deux majeures d'une publication ne sont jamais
ouvertes en même temps.

Une nouvelle majeure **reprend le même sujet**. Personne ne cite une publication, donc sa
majeure ne signale pas un changement cassant, comme pour les autres documents : elle marque
une nouvelle reprise. Son identité est :

```
(:publication, name, language, major)
```

### Buts

- Préparer plusieurs documents ensemble, puis les publier d'un coup.
- Toujours savoir d'où vient chaque version.
- Raconter une évolution : une publication par étape.
- Publier chaque langue quand elle est prête, sans attendre les autres.
- Écrire ensemble, sur invitation.
- Garder la trace de ce qui a été publié, puis corrigé.

### Exemples

L'exemple de la page d'accueil tient en quatre publications fermées, une par édition,
chacune en `:fr` et en `:en` :

| publication             | ce qu'elle publie                                 |
|-------------------------|---------------------------------------------------|
| `exemple-pedagogique-1` | l'article 1.0                                     |
| `exemple-pedagogique-2` | la définition « Rapide » et l'article 1.1         |
| `exemple-pedagogique-3` | le chronométrage et l'article 1.2                 |
| `exemple-pedagogique-4` | la déduction, l'induction et l'article 1.3        |

Les deux langues de la première édition :

```clojure
{:type :publication :name "exemple-pedagogique-1" :lang :fr :status :closed
 :documents [{:type :article :name "ma-voiture-est-rapide" :lang :fr
              :content {:title "Ma voiture est rapide" …}}]
 :content {:title "Exemple pédagogique 1" …}}
{:type :publication :name "exemple-pedagogique-1" :lang :en :status :closed
 :documents [{:type :article :name "ma-voiture-est-rapide" :lang :en
              :content {:title "My car is fast" …}}]
 :content {:title "Teaching example 1" …}}
```

« La méthode scientifique » est une publication ouverte : ses huit documents sont des
brouillons.

Dans cette publication, la définition « Énoncé singulier » cite la définition « Énoncé
universel » par son id :

```clojure
{:type :definition :name "enonce-singulier"
 :content {:text "un énoncé portant sur un individu ou un événement déterminé … Là où l'[[id:a526a25d-c823-4295-a8b4-0e6514d3768a]] porte sur une classe non bornée, …"
           :inputs [{:id #uuid "a526a25d-c823-4295-a8b4-0e6514d3768a"}] …}}
```

Une fois publié, ce lien devient `[[definition:enonce-universel:fr@1]]`.

```clojure
{:type :publication :name "la-methode-scientifique" :lang :fr :status :open
 :owner {:id #uuid "61a3d5a4-a94a-4e02-9e1e-0db6f5c03503"}
 :documents [{:type :definition :content {:title "Énoncé universel" …}} …]
 :content {:title "La méthode scientifique" …}}
```

### Liens

- `agora.entity.document`, `agora.value.type` : une publication est un document de type `:publication`.
- `agora.value.version` : ouverte, elle contient des brouillons ; fermée, des versions publiées. Elle-même n'a qu'une majeure.
- `agora.value.identity` : la sienne n'a pas de mineure.
- `agora.entity.person` : son propriétaire.
- `agora.entity.user` : ses contributeurs, invités par le propriétaire.
- `agora.value.lang` : une publication a une langue, celle de ses documents.
- `agora.value.citation` : ses documents citent au-delà de sa langue.

## Objection.

`agora.entity.objection`

### Définition

Une **objection** est une publication particulière, de type `:objection`. Son texte dit ce
qu'elle conteste, et ses `:documents` désignent **une seule version publiée**, par son
`:id` : celle qu'elle veut voir évoluer. Elle demande au propriétaire de la modifier. Elle
vise un document, jamais un ensemble : on ne conteste pas un graphe entier.

Elle échappe à la règle « une version appartient à une publication » : la version qu'elle
désigne reste celle de sa publication d'origine. Comme publication, elle a une langue, une
majeure, un propriétaire et un **statut** :

- `:draft` : elle attend une réponse ;
- `:closed` : elle a été traitée ;
- `:canceled` : son auteur l'a annulée. Elle reste visible, n'attend plus rien, et ne reçoit jamais de réaction : l'annuler clôt la discussion. Une publication qui y répond la laisse annulée.

Tout utilisateur peut objecter. Une objection s'écrit dans la langue du document qu'elle
vise.

Le propriétaire du document visé y répond par une publication qui la désigne par son `:id`
(`:answers`) et contient une nouvelle version du document. Quand cette publication est
publiée, l'objection est fermée : **fermée veut dire qu'un changement a été fait**. L'auteur
de l'objection peut alors réagir à ce changement en ouvrant la majeure suivante de
l'objection, qui vise la nouvelle version. Une nouvelle majeure ne s'ouvre qu'une fois la
précédente fermée.

### Buts

- Contester un document précis, sur son propre terrain, et obtenir un changement.
- Garder la trace de la discussion : chaque majeure de l'objection répond à une version du
  document.
- Empêcher de contester d'un coup des parties entières du graphe.

### Exemples

L'exemple de la page d'accueil : un lecteur actif (Hephaistox2) objecte après chaque
édition de « Ma voiture est rapide », et l'édition suivante lui répond.

```clojure
  {:type :objection
   :name "que-veut-dire-rapide"
   :lang :fr
   :major 1
   :owner {:id #uuid "8e2ad0d5-c936-49ca-ada3-9e7dd84d13a9"}
   :status :closed
   :documents [{:id #uuid "dddddddd-0000-0000-0000-000020010100"}]
   :content {:title "Que veut dire « rapide » ?"
             :text "« Rapide », ça veut dire quoi, au juste ?"
             :reason :omission …}}
;; the edition 1.0, in fr
```

La publication `exemple-pedagogique-2` y répond (`:answers`) et contient l'édition 1.1, qui
définit « rapide ». Une fois celle-ci publiée, l'objection est fermée.

« Et le modèle en général ? » est fermée par l'édition 1.3. Le lecteur réagit à ce
changement : la majeure 2 de son objection, un `:draft`, désigne l'édition 1.3 et dit que
passer d'une voiture au modèle entier est un saut.

### Liens

- `agora.value.identity` : une objection vise une version précise, mineure comprise.
- `agora.entity.user` : son auteur est un utilisateur.
- `agora.entity.publication` : c'est une sorte de publication ; une publication y répond.

`violations` applique les règles de chaque concept, objections comprises.

## Type.

`agora.value.type`

### Définition

Le **type** d'un document dit ce qu'il est, donc comment on le lit et comment on le
discute. Il est pris dans une liste fermée :

| famille       | types                                                                                                                                       |
|---------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| regroupement  | `:publication`                                                                                                                              |
| énoncés       | `:definition`, `:assumption`, `:belief`, `:measurable-fact`, `:prediction`, `:deduction`, `:induction`, `:illustration`, `:counter-example` |
| explication   | `:article`                                                                                                                                  |
| provenance    | `:work`, `:extract`                                                                                                                         |
| contestation  | `:objection`                                                                                                                                |

Chaque type est décrit dans agora même, par un document de type `:definition` nommé
`type-<type>` : `type-definition`, `type-article`, `type-work`… Ce document donne le sens
du type, la formule qui ouvre son texte et la façon de le contester. Le badge qui affiche
le type d'un document renvoie vers lui. Ces descriptions sont le vocabulaire
d'agora : elles appartiennent à l'utilisateur « Agora », qui seul en écrit les versions.

Chaque type est aussi défini comme donnée, dans `definitions` : sa famille, ce qu'il cite
(`:inputs`), la formule qui ouvre son texte (`:opening`), le type par défaut d'un document
construit dessus (`:consequence`) et les **objections qu'il prédéfinit**. Un type peut
recevoir des objections, et chaque type dit comment : une définition n'est jamais
contredite, mais on peut la compléter ou lui en opposer une concurrente ; une affirmation
générale reçoit pour objection un contre-exemple ; une mesure, son protocole ou une mesure
contraire. Chaque objection dit quels types de documents peuvent l'étayer (`:backed-by`).
Une publication et une objection n'en prédéfinissent aucune : elles ne sont pas
contestées.

**Le type fait partie de l'identité du document.** Il ne change jamais. Transformer une
déduction en définition, c'est créer un nouveau document de type `:definition`.
L'interface peut rendre cela facile, mais c'est un autre document.

### Buts

- Donner à chaque document une **règle de lecture** et une **règle de contestation**. Une
  mesure ne se conteste pas comme une déduction.
- Empêcher les glissements de sens : une publication ne devient jamais un article.
- Définir la formule d'ouverture qui commence le texte du document, selon sa règle de
  lecture.
- Permettre au lecteur de toujours savoir ce que signifie un type : sa description suit
  les mêmes règles que tout document ; elle est versionnée, citée et discutée.

### Exemples

Trois documents de types différents :

```clojure
{:type :definition :content {:title "Rapide" …}}
{:type :article    :content {:title "Ma voiture est rapide" …}}
{:type :work       :content {:title "Les misérables" …}}
```

Le type `:definition` est décrit par le document `type-definition` :

```clojure
{:type :definition
 :name "type-definition"
 :lang :fr
 :major 1
 :minor 0
 :content {:title "Définition"
           :text "un contrat sémantique qui fixe le sens d'un terme dans le graphe ; les termes clés des autres énoncés y renvoient.\n\nUne définition ne se conteste pas en elle-même : on lui oppose une autre définition du même mot. Le graphe fait alors apparaître l'ambiguïté — plusieurs définitions concurrentes pour un terme — au lieu de trancher." …}}
```

- Son texte complète la formule « Définition signifie … ».
- Son premier paragraphe donne le sens du type.
- Son second paragraphe dit comment contester un document de ce type.

Ce document est lui-même de type `:definition` : il se décrit lui-même, et son badge
renvoie vers lui. Toutes les autres descriptions de type sont aussi des définitions, et
leur badge renvoie vers `type-definition`.

La définition « Rapide » est de ce type. Son badge renvoie vers cette description :

```
┌──────────────────────────────────────────────────┐
│ [Définition] ──► type-definition                 │
│ Rapide                                           │
│ atteindre 100 km/h en moins de 5 secondes.       │
└──────────────────────────────────────────────────┘
```

Ainsi, « Rapide » ne se conteste pas en elle-même : on écrit une autre définition de
« rapide ».

### Liens

- `agora.entity.document` : tout document a exactement un type.

## Name.

`agora.value.name`

### Définition

Le **nom** d'un document est une chaîne stable qui regroupe tous ses états successifs, dans
toutes ses langues. Il ne change pas quand le titre change.

Le nom est opaque : il n'est pas affiché comme titre, et aucune règle ne le lie au titre.
En pratique, il est tiré du titre à la création, en minuscules, sans accents, les mots
reliés par des tirets : « Groupes et individus » donne `groupes-et-individus`. Si le titre
change ensuite, le nom reste, pour ne pas casser ce qui le cite, et ne correspond plus au
titre.

Les descriptions de type font exception : elles sont toujours nommées `type-<type>`, par
exemple `type-definition`, car elles ne changent pas.

### Buts

- Suivre une même pensée dans le temps, même quand son titre ou son texte changent.
- Désigner un document sans dépendre de son titre.
- Rester lisible : un nom dit de quoi parle le document.

### Exemples

Les quatre éditions de l'article de la page d'accueil, en français et en anglais, sont
toutes nommées `ma-voiture-est-rapide`.

La définition « Énoncé universel » est nommée `enonce-universel`. L'illustration du même
titre est nommée `enonce-universel` aussi : elle est d'un autre type.

*Exemple fictif* : si une nouvelle version de l'article s'intitule « Ma voiture est très
rapide », son nom reste `ma-voiture-est-rapide`. Les citations qui pointent déjà vers lui
restent valides.

### Liens

- `agora.entity.document` : tout document a un nom.
- `agora.value.type` : deux documents de types différents sont deux documents différents,
  même avec le même nom.

`from-title` donne le nom tiré d'un titre. Ce n'est pas une règle : un nom reste valide
quand le titre change. Si ce nom est déjà pris par un autre document de même type et de
même langue, l'auteur en choisit un autre, sans changer le titre : une définition
concurrente de « Rapide » garde le titre « Rapide » et se nomme
`rapide-en-vitesse-de-pointe`.

## Language.

`agora.value.lang`

### Définition

Une **langue** est la langue dans laquelle un texte est écrit, notée par son code ISO 639-1
à deux lettres : `:fr`, `:en`.

### Buts

- Lire agora dans sa langue.
- Écrire la même pensée en plusieurs langues, sans en faire plusieurs pensées.

### Exemples

Le titre « Ma voiture est rapide » est en `:fr`. Le titre « My car is fast » est en `:en`.

### Liens

Aucun.

## Version and draft.

`agora.value.version`

### Définition

Un document évolue par **versions**. Une version se note `major.minor`, par exemple `1.3`.

- La **version majeure** (`:major`) change quand le changement est **cassant** : ce qui
  s'appuyait sur la version précédente pourrait ne plus tenir.
- La **version mineure** (`:minor`) change pour un changement **non cassant** : préciser,
  corriger, compléter.

Une version publiée est **immuable**. Pour changer un document publié, on en écrit une
nouvelle version.

Un **brouillon** est une version en cours d'écriture : une version **sans mineure**, sans
clé `:minor`. Il se modifie sur place. Le publier lui donne sa mineure et le fige.

### Buts

- Améliorer un écrit sans casser ce qui le cite.
- Garder l'historique : chaque version publiée reste lisible.
- Travailler un texte avant de s'engager sur son contenu.

### Exemples

L'article `ma-voiture-est-rapide` a quatre versions mineures. Aucune ne casse la
précédente : chacune ajoute un argument.

| version | texte (fr)                            |
|---------|---------------------------------------|
| 1.0     | Ma voiture est rapide.                |
| 1.1     | + la définition de « rapide »         |
| 1.2     | + le 0 à 100 mesuré                   |
| 1.3     | + la généralisation au modèle         |

Les huit définitions et exemples de « La méthode scientifique » sont encore des
brouillons :

```clojure
{:name "enonce-universel" :major 1 :content {:title "Énoncé universel" …}}
```

### Liens

- `agora.entity.document` : une version est un état d'un document.
- `agora.value.name` : les versions d'un document partagent son nom.

## Identity and tnlr.

`agora.value.identity`

### Définition

L'**identité** d'une version de document est le quintuplet :

```
(type, name, language, major, minor)
```

Deux versions ne peuvent pas avoir la même identité. Deux documents de types différents
peuvent donc partager un nom : ce sont deux documents distincts. C'est permis, même si
c'est étrange en pratique.

Chaque version a aussi un **id** (`:id`, un UUID) qui la désigne de façon permanente. Un
brouillon en a un, alors que son identité est incomplète : il n'a pas encore de mineure.

Le **tnlr** est l'identité sans la mineure :

```
(type, name, language, major)
```

Il désigne une **lignée** : toutes les mineures d'une majeure. C'est ce qu'on cite.

### Buts

- Désigner un document sans ambiguïté.
- Rendre le type inséparable du document : changer de type, c'est changer d'identité.

### Exemples

Identité de la dernière édition de l'article de la page d'accueil, en français :

```
  [:article, "ma-voiture-est-rapide", :fr, 1, 3]
```

Le tnlr de la définition de « rapide », tel que les articles la citent :

```clojure
{:type :definition :name "rapide" :lang :fr :major 1}
```

### Liens

- `agora.value.type`, `agora.value.name`, `agora.value.lang`, `agora.value.version` : les parties de l'identité.
- `agora.value.reference` : la grammaire d'un tnlr.

## Reference.

`agora.value.reference`

### Définition

Une **référence** désigne quelque chose. Jamais utilisée seule : sa sorte dit ce qu'elle
désigne, et comment.

- **Par id** (`{:id …}`) : une entité précise, une personne, un utilisateur, une
  publication, une objection, une version d'un document. Elle ne contient rien d'autre :
  l'entité elle-même, nom compris, est lue dans le dépôt, jamais copiée.
- **Par tnlr** (`{:type :name :lang :major}`) : une lignée, toutes les mineures d'une
  majeure d'un document. C'est ainsi qu'on cite une version publiée.

### Buts

- Désigner sans copier : un changement de l'entité ne laisse jamais de copie périmée.
- Dire quelle sorte d'entité une désignation attend.
- Permettre aux entités de se désigner les unes les autres sans dépendre les unes des
  autres.
- Citer une lignée, pour qu'un lecteur obtienne sa dernière mineure.

### Exemples

```clojure
{:id #uuid "61a3d5a4-a94a-4e02-9e1e-0db6f5c03503"}   ; Hephaistox, a user, as an owner
{:id #uuid "d6f0a3c2-6f1b-4c41-9a51-1f3e0c2a7b11"}   ; an objection a publication answers
{:type :definition :name "rapide" :lang :fr :major 1}  ; the definition of "rapide", cited
```

### Liens

- `agora.value.identity` : le tnlr est l'identité sans la mineure.

## Citation and link.

`agora.value.citation`

### Définition

Une **citation** dit qu'un document s'appuie sur un autre. Un document liste ses citations
dans `:inputs` : par tnlr, ou par id pour un brouillon de la même publication.

Un **lien** est une citation placée dans le texte, là où elle sert :

```
[[type:name:language@major|label]]
```

Le type, le nom, la langue et la majeure sont obligatoires : un lien porte toujours un
tnlr complet. Le libellé est facultatif ; sans lui, le titre du document cité est
affiché.

Tout lien est une citation. Une citation n'est pas forcément un lien : on peut s'appuyer
sur un document sans le nommer dans la phrase.

Seules les versions **publiées** sont citées : un brouillon change encore, on ne peut pas
s'appuyer dessus.

Une citation peut viser un document dans **une autre langue**. Le tnlr porte la
langue du document cité.

### Buts

- Rendre visible **ce sur quoi repose un écrit**.
- Remonter d'une affirmation à ses appuis, en un clic.
- Écrire une prose lisible qui garde ses appuis.
- Citer une pensée sans la figer à une mineure : les mineures ne cassent rien, donc une
  citation reste valide quand le document cité s'améliore.
- S'appuyer sur ce qui existe dans une autre langue, sans le traduire d'abord.

### Exemples

L'édition 1.1 de l'article de la page d'accueil cite la définition de « rapide » et la
place dans sa phrase :

```clojure
  {:type :article
   :name "ma-voiture-est-rapide"
   :lang :fr
   :major 1
   :minor 1
   :content {:text "Ma voiture est rapide. Par « rapide », j'entends atteindre 100 km/h en moins de 5 secondes ([[definition:rapide:fr@1|définition]])."
             :inputs [{:type :definition :name "rapide" :lang :fr :major 1}] …}}
```

L'illustration « Énoncé universel » cite la définition qu'elle illustre, sans lien dans
son texte :

```clojure
{:type :illustration
 :content {:title "Énoncé universel"
           :text "Cet énoncé n'est borné ni dans le temps … ni dans l'espace. …"
           :inputs [{:type :definition :name "enonce-universel" :lang :fr :major 1}] …}}
```

*Exemple fictif* : un concept bien plus répandu en anglais qu'en français. Un texte
français le cite tel quel, sans attendre qu'il existe en français :

```
… comme le montre le [[definition:nudge:en@1|nudge]] …
```

### Liens

- `agora.value.lang` : la langue du document cité fait partie de la citation.
- `agora.entity.document` : une citation va d'un document à un autre.
- `agora.value.reference` : une citation est une référence, par tnlr ou par id.
- `agora.value.type` : le type du document cité fait partie de la citation et du lien.

## Hash.

`agora.value.hash`

### Définition

L'**empreinte** d'une valeur est le SHA-256 de son texte canonique, en hexadécimal
minuscule : 64 caractères. Le texte canonique est l'EDN de la valeur, ses maps triées par
clé. La même valeur donne la même empreinte, en Clojure comme en ClojureScript ; tout
changement en donne une autre.

### Buts

- Savoir si un contenu est exactement celui dont on a pris l'empreinte plus tôt.
- Donner une empreinte courte, de taille fixe, pour horodater un contenu.

### Exemples

```clojure
(of {:b 1 :a 2}) ; same as (of {:a 2 :b 1})
```

### Liens

- `agora.entity.timestamp` : un horodatage contient l'empreinte d'une version publiée.

## Timestamp.

`agora.value.timestamp`

### Définition

Un **horodatage** prouve qu'une version publiée existait à une date, sans faire confiance
à agora. C'est une clé de la version (`:timestamp`). Le propriétaire de la version le
demande, quand son type le permet (une prédiction : on prouve qu'elle a été faite avant ce
qu'elle prédit), et enregistre sa preuve. Une version mineure a au plus un horodatage :
c'est une clé.

Il contient l'**empreinte** de la version, prise au moment de la demande. L'empreinte
couvre ce qui ne change jamais une fois publié : l'identité, l'id du propriétaire et le
contenu. Le nom du propriétaire, lu dans les personnes, est en dehors : renommer une
personne ne casse jamais un horodatage. L'horodatage lui-même est en dehors aussi.

L'empreinte est ancrée dans Bitcoin par OpenTimestamps, hors d'agora, qui renvoie une
**preuve**. Le statut :

- `:pending` : demandé, pas encore de preuve ;
- `:incomplete` : une preuve des calendriers OpenTimestamps, pas encore ancrée dans un bloc ;
- `:complete` : une preuve ancrée dans un bloc Bitcoin.

Un statut ne fait qu'avancer.

### Buts

- Prouver, face à quiconque, qu'une prédiction a été faite avant sa date.
- Ne jamais changer ce que dit la version : l'horodatage est à côté de son contenu.

### Exemples

```clojure
{:id #uuid "…" :type :prediction :name "ventes-2030" :lang :fr :major 1 :minor 0
 :owner {:id #uuid "…"}
 :content {:title "Les ventes de 2030" :text "…" :inputs [] :published-at #inst "…"}
 :timestamp {:hash "04ee5cc5…" :requested-at #inst "2026-10-27T09:00:00Z" :status :pending}}
```

### Liens

- `agora.value.hash` : l'empreinte de la version.
- `agora.value.type` : les types auxquels s'applique un horodatage.
- `agora.value.version` : seule une version publiée est horodatée.

## Repository.

`agora.repository`

### Définition

Le **dépôt** est l'état complet d'agora : ses personnes, ses utilisateurs, ses publications
et ses objections.

```clojure
{:persons [] :users [] :publications [] :objections []}
```

Chaque action le prend et renvoie ses **changements** : par sorte, les entités qu'elle crée
et celles qu'elle modifie, chacune en entier, et celles qu'elle supprime, par leur `{:id}`.

```clojure
{:created {:persons [...] :users [...]} :changed {:publications [...]}}
```

`apply-changes` les applique : une entité créée est ajoutée, une entité modifiée remplace
celle qui a le même `:id`, une entité supprimée est retirée. Il ne modifie jamais le dépôt sur place.

### Buts

- Donner aux actions un seul point d'entrée et de sortie.
- Une seule façon générique d'appliquer ce que fait n'importe quelle action.
- Vérifier d'un coup chaque règle de chaque concept (`violations`).

### Exemples

Le dépôt vide, avant toute inscription : `empty-repository`. Une inscription renvoie
`{:created {:persons [anthony] :users [anthony-account]}}`.

### Liens

- `agora.entity.person`, `agora.entity.user`, `agora.entity.publication`, `agora.entity.objection` : ce qu'il contient.

## Action.

`agora.action`

### Définition

Une **action** est ce que quelqu'un fait dans agora. C'est une fonction pure du dépôt, de
qui agit (`by`) et de ses paramètres, qui renvoie ses changements : ce qu'elle crée, modifie et
supprime.

```clojure
(f repository by parameters) ;=> {:created {:persons [...]} :changed {:publications [...]}}
```

`agora.repository/apply-changes` les transforme en nouveau dépôt.

Les ids sont créés par le backend, hors de l'action, et donnés dans ses paramètres : le
client n'en choisit jamais, et l'action reste pure.

`by` vaut `:anonymous` quand personne n'est connecté, sinon l'utilisateur connecté,
`{:id …}`. Chaque action déclare la grammaire de ses paramètres dans sa métadonnée
`:parameters`.

Une action peut **refuser** : elle lève alors une exception, avec la raison (`:reason`) du
refus (`:not-logged-in`, `:unknown-user`, `:name-taken`…), et rien ne change.

Une action vérifie ce qu'elle sait, pour refuser avec une raison précise. Puis
`check-rules!` vérifie chaque règle sur le dépôt que donnent ses changements : une action
ne renvoie jamais de changements qui enfreignent une règle.

### Buts

- Une seule forme pour tout ce que fait quelqu'un, pour que chaque action s'exécute et se
  teste de la même façon.
- Les refus comme données : la raison dit pourquoi, jamais un simple échec.

### Liens

- `agora.repository` : ce que prend une action, et comment ses changements s'appliquent.
- `agora.entity.user` : qui agit.
