# Agora — actions

[English version](Agora-actions-en)

## answer

`agora.action.answer/answer`

Répondre à une objection : le propriétaire de la version contestée déclare qu'une de ses
publications ouvertes y répond.

La publication contient déjà la modification : une version ultérieure du document contesté.
Quand elle est publiée, l'objection est fermée : fermée signifie qu'une modification a été faite.

Le propriétaire de la `publication` ouverte déclare qu'elle répond à `objection`. Refuse avec :

- `:not-logged-in`, `:unknown-user` : qui agit n'est pas un utilisateur ;
- `:unknown-publication` : aucune publication n'a cet `:id` ;
- `:publication-closed`, `:publication-canceled` : la publication n'est plus ouverte ;
- `:not-the-owner` : qui agit n'est pas propriétaire de la publication ;
- `:unknown-objection` : aucune objection n'a cet `:id` ;
- `:objection-closed` : l'objection est déjà fermée ;
- `:objection-canceled` : son auteur l'a annulée ;
- `:not-the-target-owner` : qui agit n'est pas propriétaire de la version contestée ;
- `:already-answered` : la publication répond déjà à l'objection ;
- `:no-change` : la publication ne contient aucune version ultérieure du document contesté ;
- `:rules-broken` : la réponse enfreint une règle.

**Paramètres** : `:publication`, `:objection`

## cancel-objection

`agora.action.cancel-objection/cancel-objection`

Annuler une objection : son auteur reprend une objection en attente, parce qu'il s'est trompé ou a été convaincu.

L'objection reste visible, annulée : elle n'attend plus rien, et ne reçoit jamais de réaction. L'annulation ne change que l'objection : une publication ouverte qui déclare y répondre garde sa réponse, et la publier ensuite laisse l'objection annulée.

L'auteur de l'`objection` en attente l'annule. Refuse avec :

- `:not-logged-in`, `:unknown-user` : qui agit n'est pas un utilisateur ;
- `:unknown-objection` : aucune objection n'a cet `:id` ;
- `:not-the-owner` : qui agit n'a pas écrit l'objection ;
- `:objection-closed` : l'objection a reçu sa réponse, une modification a donc été faite ;
- `:objection-canceled` : l'objection est déjà annulée ;
- `:rules-broken` : l'annulation enfreint une règle.

**Paramètres** : `:objection`

## cancel-publication

`agora.action.cancel-publication/cancel-publication`

Annuler une publication : son propriétaire renonce à une publication ouverte.

Elle garde ses brouillons, figés, jamais publiés : rien n'est perdu. Son nom reste pris : le
statut ne fait pas partie de l'identité. Aucun texte ne dit pourquoi.

Avant l'annulation, toute l'intégrité est vérifiée, comme pour publier : chaque brouillon
appartient au propriétaire ou à un contributeur déclaré.

Le propriétaire de la `publication` ouverte l'annule : ses brouillons restent, figés. Refuse avec :

- `:not-logged-in`, `:unknown-user` : qui agit n'est pas un utilisateur ;
- `:unknown-publication` : aucune publication n'a cet `:id` ;
- `:publication-closed` : la publication est publiée ;
- `:publication-canceled` : la publication est déjà annulée ;
- `:not-the-owner` : qui agit n'est pas propriétaire de la publication ;
- `:foreign-draft` : un brouillon appartient à quelqu'un qui n'est ni son propriétaire ni un
  contributeur déclaré ;
- `:rules-broken` : la publication annulée enfreint une règle.

**Paramètres** : `:publication`

## create-person

`agora.action.create-person/create-person`

Créer une personne : un utilisateur connecté enregistre quelqu'un sans compte, pour lui
attribuer une œuvre.

Un utilisateur connecté crée une personne sans compte. `by` est cet utilisateur, `{:id …}` ; les
paramètres sont la personne, `{:id :name}`. Deux personnes peuvent porter le même nom. Refuse avec
`:not-logged-in` quand personne n'est connecté, et `:unknown-user` quand aucun utilisateur n'a l'id
de `by`.

**Paramètres** : `:id`, `:name`

## delete-draft

`agora.action.delete-draft/delete-draft`

Supprimer un brouillon : son propriétaire, ou le propriétaire de la publication, le retire
d'une publication ouverte.

Le propriétaire de la publication a priorité sur ses contributeurs : il supprime n'importe quel
brouillon, si bien qu'aucun contributeur ne peut bloquer la publication avec un brouillon qu'il ne
modifie ni ne supprime jamais. Il ne le modifie jamais : seul son propriétaire le fait.

Un brouillon n'a jamais été publié : personne hors de sa publication ne s'appuie dessus. À
l'intérieur, un autre brouillon peut le citer par son id ; le supprimer casserait cette citation,
écrite par quelqu'un d'autre, donc c'est refusé.

Le propriétaire de `draft`, ou de la `publication` ouverte, supprime le brouillon. Refuse avec :

- `:not-logged-in`, `:unknown-user` : qui agit n'est pas un utilisateur ;
- `:unknown-publication` : aucune publication n'a cet `:id` ;
- `:publication-closed`, `:publication-canceled` : la publication n'est plus ouverte ;
- `:unknown-draft` : la publication ne contient aucun brouillon avec cet `:id` ;
- `:not-the-owner` : qui agit n'est propriétaire ni du brouillon ni de la publication ;
- `:draft-cited` : un autre brouillon de la publication le cite par son id ;
- `:rules-broken` : la publication sans lui enfreint une règle.

**Paramètres** : `:publication`, `:draft`

## edit-draft

`agora.action.edit-draft/edit-draft`

Modifier un brouillon : son propriétaire change ce qu'il dit, dans une publication ouverte.

Seul le propriétaire d'un brouillon le modifie, pas le propriétaire de la publication. L'identité
du brouillon (type, nom, langue, majeure) et son propriétaire ne changent jamais : une autre
identité est un autre brouillon. Ce qu'il dit (`:content`) est remplacé en bloc : titre, texte,
citations, et les attributs d'une œuvre.

Le propriétaire d'un brouillon de la `publication` ouverte remplace ce qu'il dit par `draft`.
Refuse avec :

- `:not-logged-in`, `:unknown-user` : qui agit n'est pas un utilisateur ;
- `:unknown-publication` : aucune publication n'a cet `:id` ;
- `:publication-closed` : la publication est publiée ;
- `:unknown-draft` : la publication ne contient aucun brouillon avec cet `:id` ;
- `:not-the-owner` : qui agit n'est pas propriétaire du brouillon ;
- `:rules-broken` : le brouillon enfreint une règle, par exemple un lien qui n'est pas une citation.

**Paramètres** : `:publication`, `:draft`

## edit-objection

`agora.action.edit-objection/edit-objection`

Modifier une objection : son auteur change ce que dit une objection en attente.

Ce qu'elle dit est remplacé en bloc : titre, texte, raison, citations d'appui. Son nom, sa langue, sa majeure et la version qu'elle conteste ne changent jamais. Dès qu'une publication déclare y répondre, elle est figée : la réponse a été préparée d'après ce qu'elle disait. Pour dire autre chose, son auteur écrit une autre objection.

L'auteur de l'`objection` en attente remplace ce qu'elle dit par `content`. Refuse avec :

- `:not-logged-in`, `:unknown-user` : qui agit n'est pas un utilisateur ;
- `:unknown-objection` : aucune objection n'a cet `:id` ;
- `:not-the-owner` : qui agit n'a pas écrit l'objection ;
- `:objection-closed`, `:objection-canceled` : l'objection n'est plus en attente ;
- `:objection-answered` : une publication déclare y répondre ;
- `:unknown-reason` : le type de la version contestée ne prévoit aucune objection avec cette `:reason` ;
- `:invalid-backing` : une citation d'appui est d'un type que la raison n'admet pas ;
- `:rules-broken` : l'objection enfreint une règle.

**Paramètres** : `:objection`, `:content`

## edit-publication

`agora.action.edit-publication/edit-publication`

Modifier une publication : son propriétaire change ce que dit une publication ouverte.

Une publication ouverte est modifiée sur place : son titre, le texte qui décrit sa modification,
sa date. Son identité, son statut, ses contributeurs et ses documents ne changent jamais ainsi.

Le propriétaire de la `publication` ouverte remplace ce qu'elle dit par `content`. Refuse avec :

- `:not-logged-in`, `:unknown-user` : qui agit n'est pas un utilisateur ;
- `:unknown-publication` : aucune publication n'a cet `:id` ;
- `:publication-closed`, `:publication-canceled` : la publication n'est plus ouverte ;
- `:not-the-owner` : qui agit n'est pas propriétaire de la publication, un contributeur compris ;
- `:rules-broken` : la publication enfreint une règle.

**Paramètres** : `:publication`, `:content`

## erase-account

`agora.action.erase-account/erase-account`

Effacer un compte : un utilisateur fait supprimer sa personne et son compte.

Ce qu'il a écrit ne disparaît pas : c'est réattribué à Anonymus, une seule personne partagée, si bien que ce qui reste regroupe toutes les personnes effacées et n'en identifie aucune. Ses publications, ses documents, ses objections, ses places de contributeur et les œuvres qui lui sont créditées passent toutes à Anonymus. Seule l'attribution change, jamais ce qui est écrit : c'est la seule action qui modifie ce que d'autres détiennent, les brouillons qu'il a écrits dans les publications des autres, parce que la loi le demande.

Ses horodatages sont retirés : une preuve d'antériorité ne sert qu'à la personne qui la revendique, et son empreinte contient son id. Ses publications encore ouvertes sont annulées : personne ne les publierait jamais.

Qui agit efface son compte. Refuse avec :

- `:not-logged-in`, `:unknown-user` : qui agit n'est pas un utilisateur ;
- `:reserved-account` : qui agit est Anonymus ;
- `:rules-broken` : l'effacement enfreint une règle.

**Paramètres** : 

## invite-contributor

`agora.action.invite-contributor/invite-contributor`

Inviter un contributeur : le propriétaire d'une publication ouverte permet à un autre
utilisateur d'y écrire.

L'invitation vaut pour cette publication seulement, pas pour ses autres majeures. Une autre action
la révoque.

Le propriétaire de la `publication` ouverte invite l'utilisateur `contributor` à y écrire.
Refuse avec :

- `:not-logged-in`, `:unknown-user` : qui agit n'est pas un utilisateur ;
- `:unknown-publication` : aucune publication n'a cet `:id` ;
- `:publication-closed` : la publication est publiée ;
- `:not-the-owner` : qui agit n'est pas propriétaire de la publication ;
- `:not-a-user` : aucun utilisateur n'a l'id de `contributor` ;
- `:already-a-writer` : `contributor` y écrit déjà, comme propriétaire ou contributeur ;
- `:rules-broken` : l'invitation enfreint une règle.

**Paramètres** : `:publication`, `:contributor`

## object

`agora.action.object/object`

Objecter : un utilisateur conteste une version publiée, en demandant à son propriétaire de la
modifier.

Son propriétaire peut aussi objecter : l'objection peut venir de quelqu'un sans compte, sur un
réseau social, dans la vie réelle. Un utilisateur peut avoir plusieurs objections en attente sur
une version, pour des raisons différentes, mais une par raison.

L'objection prend la langue de la version, sa majeure 1, le statut `:draft` (elle attend une
réponse), et un nom tiré de son titre ; quand ce nom est pris dans cette langue, un numéro le
suit : `que-veut-dire-rapide-2`.

Qui agit conteste la `version` publiée. Refuse avec :

- `:not-logged-in`, `:unknown-user` : qui agit n'est pas un utilisateur ;
- `:id-taken` : quelque chose a déjà l'`:id` de l'objection ;
- `:unknown-version` : aucune version publiée n'a cet `:id`, brouillon compris ;
- `:unknown-reason` : le type de la version ne prédéfinit aucune objection avec cette `:reason` ;
- `:invalid-backing` : une citation qui l'étaye est d'un type que la raison n'admet pas ;
- `:already-objected` : qui agit a une objection en attente sur cette version, pour cette raison ;
- `:rules-broken` : l'objection enfreint une règle.

**Paramètres** : `:id`, `:version`, `:content`

## open-publication

`agora.action.open-publication/open-publication`

Ouvrir une publication : un utilisateur connecté lance un nouveau sujet, pour y écrire des
documents.

L'utilisateur devient le propriétaire de la publication, ouverte dans sa majeure 1, sans document.
Un nom est pris une fois par langue : reprendre un sujet est une autre action.

Un utilisateur connecté ouvre une publication. Refuse avec :

- `:not-logged-in`, `:unknown-user` : qui agit n'est pas un utilisateur ;
- `:id-taken` : une publication, un document ou une objection a déjà son `:id` ;
- `:name-taken` : une publication de cette langue a déjà ce nom ;
- `:rules-broken` : la publication enfreint une règle.

**Paramètres** : `:id`, `:name`, `:lang`, `:title`, `:text`, `:published-at`

## prepare-timestamp

`agora.action.prepare-timestamp/prepare-timestamp`

Préparer un horodatage : le propriétaire d'une version publiée demande à prouver qu'elle
existait maintenant.

La version reçoit son horodatage, en attente, contenant son empreinte : OpenTimestamps, hors
d'agora, l'ancre, et `record-timestamp` écrit sa preuve.

Le propriétaire de la `version` publiée demande à l'horodater : un horodatage en attente
contenant son empreinte. Refuse avec :

- `:not-logged-in`, `:unknown-user` : qui agit n'est pas un utilisateur ;
- `:unknown-version` : aucune version publiée n'a cet `:id`, brouillon compris ;
- `:not-the-owner` : qui agit n'est pas propriétaire de la version ;
- `:not-timestampable` : le type de la version ne peut pas être horodaté ;
- `:already-timestamped` : la version a déjà son horodatage ;
- `:rules-broken` : l'horodatage enfreint une règle.

**Paramètres** : `:version`, `:requested-at`

## publish

`agora.action.publish/publish`

Publier : le propriétaire d'une publication ouverte la ferme, et ses brouillons deviennent des
versions publiées.

Chaque brouillon reçoit sa mineure : la suivante après la dernière publiée de sa majeure, ou 0.
Chaque citation et chaque lien par id devient une citation par tnlr. Les objections auxquelles la
publication répond sont fermées. Une publication sans document n'est pas publiée : elle est
annulée, par une autre action.

Avant la fermeture, toute l'intégrité est vérifiée : chaque brouillon appartient au propriétaire
ou à un contributeur déclaré, et le dépôt qui en résulte n'enfreint aucune règle.

Le propriétaire de la `publication` ouverte la publie à `published-at`. Refuse avec :

- `:not-logged-in`, `:unknown-user` : qui agit n'est pas un utilisateur ;
- `:unknown-publication` : aucune publication n'a cet `:id` ;
- `:publication-closed` : la publication est déjà publiée ;
- `:not-the-owner` : qui agit n'est pas propriétaire de la publication ;
- `:empty-publication` : la publication ne contient aucun document ;
- `:foreign-draft` : un brouillon appartient à quelqu'un qui n'est ni son propriétaire ni un
  contributeur déclaré ;
- `:rules-broken` : le dépôt publié enfreint une règle, par exemple une citation par tnlr d'une
  version pas encore publiée.

**Paramètres** : `:publication`, `:published-at`

## react

`agora.action.react/react`

Réagir : l'auteur d'une objection fermée réagit à la modification qui y a répondu.

Il ouvre une nouvelle majeure de l'objection : même nom, même langue, de nouveau en attente. Il
peut réagir depuis n'importe quelle majeure : la nouvelle vient après la dernière majeure de
l'objection, pas après celle à laquelle il réagit. Elle conteste une version ultérieure à celle
que contestait la dernière majeure. Elle n'est ouverte que si aucune majeure de l'objection n'est
en attente : la réponse est venue d'abord.

L'auteur de `objection` en ouvre une nouvelle majeure, après sa dernière, sur la `version`
plus récente.
Refuse avec :

- `:not-logged-in`, `:unknown-user` : qui agit n'est pas un utilisateur ;
- `:id-taken` : quelque chose a déjà l'`:id` de la nouvelle majeure ;
- `:unknown-objection` : aucune objection n'a cet `:id` ;
- `:not-the-owner` : qui agit n'a pas écrit l'objection ;
- `:objection-pending` : une majeure de l'objection attend encore sa réponse ;
- `:objection-canceled` : son auteur a annulé sa dernière majeure, ce qui clôt la discussion ;
- `:unknown-version` : aucune version publiée n'a cet `:id` ;
- `:not-newer` : la version n'est pas ultérieure à celle que conteste la dernière majeure ;
- `:unknown-reason` : le type de la version ne prédéfinit aucune objection avec cette `:reason` ;
- `:invalid-backing` : une citation qui l'étaye est d'un type que la raison n'admet pas ;
- `:rules-broken` : la réaction enfreint une règle.

**Paramètres** : `:id`, `:objection`, `:version`, `:content`

## record-timestamp

`agora.action.record-timestamp/record-timestamp`

Enregistrer un horodatage : le propriétaire d'une version écrit la preuve renvoyée par
OpenTimestamps.

Les calendriers renvoient d'abord une preuve incomplète ; une fois ancrée dans un bloc Bitcoin,
la preuve complète la remplace. Le statut ne fait qu'avancer. Vérifier la preuve par rapport à
l'empreinte est le rôle d'OpenTimestamps, hors d'agora.

Le propriétaire de `version` écrit `proof` sur son horodatage, qui prend `status`. Refuse
avec :

- `:not-logged-in`, `:unknown-user` : qui agit n'est pas un utilisateur ;
- `:unknown-version` : aucune version publiée n'a cet `:id` ;
- `:not-the-owner` : qui agit n'est pas propriétaire de la version ;
- `:not-timestamped` : la version n'a pas d'horodatage à enregistrer ;
- `:status-not-advancing` : le statut ne vient pas après le statut actuel ;
- `:rules-broken` : l'horodatage enfreint une règle.

**Paramètres** : `:version`, `:proof`, `:status`

## rename-user

`agora.action.rename-user/rename-user`

Renommer un utilisateur : un utilisateur change le nom qu'agora affiche pour lui.

Le nom appartient à la personne : tout ce qu'elle a écrit la désigne par son id, donc tout affiche
aussitôt le nouveau nom, et aucun horodatage ne casse. Le nom d'un utilisateur reste unique parmi
les utilisateurs, sans tenir compte de la casse ni des accents : personne ne se fait passer pour
un autre.

Qui agit prend `name`. Refuse avec :

- `:not-logged-in`, `:unknown-user` : qui agit n'est pas un utilisateur ;
- `:name-taken` : un autre utilisateur a ce nom, sans tenir compte de la casse ni des accents ;
- `:reserved-account` : ce nom est celui d'Anonymus ;
- `:rules-broken` : le nom enfreint une règle.

**Paramètres** : `:name`

## revoke-contributor

`agora.action.revoke-contributor/revoke-contributor`

Révoquer un contributeur : le propriétaire d'une publication ouverte empêche un utilisateur
d'y écrire.

Le contributeur supprime d'abord ses brouillons : la révocation est refusée tant qu'il en a, ainsi
rien de ce qu'il a écrit ne change de propriétaire ni ne disparaît en silence.

Le propriétaire de la `publication` ouverte révoque `contributor`. Refuse avec :

- `:not-logged-in`, `:unknown-user` : qui agit n'est pas un utilisateur ;
- `:unknown-publication` : aucune publication n'a cet `:id` ;
- `:publication-closed`, `:publication-canceled` : la publication n'est plus ouverte ;
- `:not-the-owner` : qui agit n'est pas propriétaire de la publication ;
- `:not-invited` : `contributor` n'est pas contributeur de la publication ;
- `:has-drafts` : `contributor` a encore des brouillons dans la publication ;
- `:rules-broken` : la révocation enfreint une règle.

**Paramètres** : `:publication`, `:contributor`

## sign-up

`agora.action.sign-up/sign-up`

S'inscrire : quelqu'un sans compte en crée un.

Quelqu'un sans compte s'inscrit : une personne, et l'utilisateur qui est son compte.
`by` vaut `:anonymous` ; ses paramètres sont `{:id :name :provider :provider-id}`. Refuse
avec `:already-logged-in` quand quelqu'un est connecté : on s'inscrit avant d'avoir un
compte. Refuse avec `:already-signed-up` quand un utilisateur a déjà ce compte : le
même fournisseur et le même `:provider-id`. Refuse avec `:reserved-account` pour le nom ou
l'identifiant d'Anonymus.

**Paramètres** : `:id`, `:name`, `:provider`, `:provider-id`

## take-up

`agora.action.take-up/take-up`

Reprendre une publication : son propriétaire ouvre une nouvelle majeure, sur le même sujet.

N'importe quelle majeure peut être reprise : la nouvelle vient après la dernière majeure de la
publication, pas après celle reprise. Reprendre la majeure 2 quand une majeure 3 existe ouvre la
majeure 4. Elle a le même nom et la même langue, s'ouvre vide, et n'a encore aucun contributeur :
une invitation vaut pour une majeure. Elle n'est ouverte que si aucune majeure de la publication
n'est ouverte : deux majeures ne sont jamais ouvertes en même temps. Les majeures précédentes
restent telles quelles.

Le propriétaire de `publication` ouvre une nouvelle majeure, après sa dernière. Refuse avec :

- `:not-logged-in`, `:unknown-user` : qui agit n'est pas un utilisateur ;
- `:id-taken` : quelque chose a déjà l'`:id` de la nouvelle majeure ;
- `:unknown-publication` : aucune publication n'a cet `:id` ;
- `:not-the-owner` : qui agit n'est pas propriétaire de la publication ;
- `:publication-open` : une majeure de la publication est encore ouverte ;
- `:rules-broken` : la nouvelle majeure enfreint une règle.

**Paramètres** : `:id`, `:publication`, `:content`

## unanswer

`agora.action.unanswer/unanswer`

Retirer une réponse : le propriétaire d'une publication ouverte déclare qu'elle ne répond plus
à une objection.

Tant qu'elle n'est pas publiée, une publication peut retirer une réponse déclarée par erreur. Une
fois publiée, la réponse est faite : l'objection est fermée.

Le propriétaire de la `publication` ouverte retire sa réponse à `objection`. Refuse avec :

- `:not-logged-in`, `:unknown-user` : qui agit n'est pas un utilisateur ;
- `:unknown-publication` : aucune publication n'a cet `:id` ;
- `:publication-closed`, `:publication-canceled` : la publication n'est plus ouverte ;
- `:not-the-owner` : qui agit n'est pas propriétaire de la publication ;
- `:not-answered` : la publication ne répond pas à l'objection ;
- `:rules-broken` : la publication enfreint une règle.

**Paramètres** : `:publication`, `:objection`

## write-draft

`agora.action.write-draft/write-draft`

Écrire un brouillon : le propriétaire d'une publication ouverte, ou l'un de ses contributeurs,
y ajoute un brouillon.

Le brouillon prend la langue de la publication. Il n'a pas encore de mineure : pas de clé `:minor`.
Son propriétaire est qui l'écrit. C'est un nouveau document (majeure 1), une nouvelle version d'un
document (l'une de ses majeures, pour une mineure), ou sa majeure suivante (une modification
incompatible). Une nouvelle mineure est réservée au propriétaire de la majeure, pour que personne ne change ce que lisent ceux qui citent la majeure d'un autre ; n'importe qui peut écrire la majeure suivante. Les descriptions des types font exception : elles appartiennent à Agora, qui seul en écrit les versions.

Qui agit écrit `draft` dans la `publication` ouverte, comme son propriétaire ou un contributeur.
Refuse avec :

- `:not-logged-in`, `:unknown-user` : qui agit n'est pas un utilisateur ;
- `:unknown-publication` : aucune publication n'a cet `:id` ;
- `:publication-closed` : la publication est publiée ;
- `:not-a-contributor` : qui agit n'est ni son propriétaire ni un contributeur ;
- `:id-taken` : une publication, un document ou une objection a déjà l'`:id` du brouillon ;
- `:already-in-publication` : la publication contient déjà une version de ce document ;
- `:invalid-major` : la majeure n'est ni l'une de celles du document ni la suivante ;
- `:not-the-lineage-owner` : la majeure est déjà publiée et appartient à quelqu'un d'autre : une nouvelle mineure est réservée à son propriétaire, n'importe qui peut écrire la majeure suivante ;
- `:vocabulary-of-agora` : le brouillon décrit un type, et qui agit n'est pas Agora ;
- `:rules-broken` : le brouillon enfreint une règle, par exemple un lien qui n'est pas une citation.

**Paramètres** : `:publication`, `:draft`
