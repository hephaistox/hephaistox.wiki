# Agora — règles

[English version](Agora-rules-en)

| règle | concept | ce qui est vérifié |
|---|---|---|
| `:repository/shape` | `agora.repository` | un dépôt ne contient que des personnes, des utilisateurs, des publications et des objections, chacun sous forme de vecteur |
| `:person/shape` | `agora.entity.person` | une personne est {:id :name} |
| `:person/unique-id` | `agora.entity.person` | un :id ne désigne qu'une seule personne |
| `:user/shape` | `agora.entity.user` | un utilisateur est {:id :provider :provider-id}, :provider :google ou :password |
| `:user/is-a-person` | `agora.entity.user` | un utilisateur est une personne : son :id est celui d'une personne |
| `:user/unique-provider-id` | `agora.entity.user` | un compte chez un fournisseur n'ouvre qu'un seul utilisateur |
| `:user/unique-name` | `agora.entity.user` | le nom d'un utilisateur est unique parmi les utilisateurs, sans tenir compte de la casse ni des accents |
| `:document/shape` | `agora.entity.document` | un document suit sa grammaire : id, identité, propriétaire, titre, texte, citations et date de publication |
| `:document/vocabulary` | `agora.entity.document` | une description de type, brouillon compris, appartient à Agora |
| `:publication/shape` | `agora.entity.publication` | une publication suit sa grammaire : type :publication, un texte, une langue, une majeure et pas de mineure, un statut, un propriétaire, ses contributeurs et ses documents |
| `:publication/identity` | `agora.entity.publication` | l'identité (nom, langue, majeure) est unique ; l':id est unique parmi les publications et les documents |
| `:publication/content` | `agora.entity.publication` | une publication ne contient que des documents de sa langue, jamais une publication |
| `:publication/status` | `agora.entity.publication` | ouverte ou annulée ⇒ brouillons ; fermée ⇒ versions publiées |
| `:publication/majors` | `agora.entity.publication` | les majeures vont de 1 à n ; une nouvelle majeure seulement après une fermée |
| `:publication/one-version` | `agora.entity.publication` | deux versions d'un document ne sont jamais dans la même publication |
| `:publication/citations` | `agora.entity.publication` | les versions publiées sont citées par tnlr, un brouillon de la même publication par :id |
| `:publication/persons` | `agora.entity.publication` | l':id de chaque personne nommée est celui d'une personne |
| `:publication/owner` | `agora.entity.publication` | une publication et chacun de ses documents appartiennent à un utilisateur ; le propriétaire d'un document est celui de la publication, ou un contributeur invité |
| `:publication/contributors` | `agora.entity.publication` | un contributeur invité est un utilisateur |
| `:objection/shape` | `agora.entity.objection` | une objection suit sa grammaire : type :objection, une langue, une majeure et pas de mineure, un titre, un texte, une :reason, un statut :draft, :closed ou :canceled, un propriétaire, un seul {:id} visé, ses citations d'appui |
| `:objection/owner` | `agora.entity.objection` | l'auteur d'une objection est un utilisateur |
| `:objection/target` | `agora.entity.objection` | une objection désigne par son :id une version publiée d'un document, dans sa langue |
| `:objection/reason` | `agora.entity.objection` | une objection invoque une objection que le type de sa cible prévoit, et ne cite que des documents des types qui peuvent l'appuyer |
| `:objection/identity` | `agora.entity.objection` | l'identité (nom, langue, majeure) est unique ; les majeures vont de 1 à n ; une nouvelle majeure seulement après une fermée |
| `:objection/answer` | `agora.entity.objection` | une réponse vise une objection connue, par une publication du propriétaire du document visé, qui le modifie |
| `:objection/status` | `agora.entity.objection` | une objection fermée reçoit la réponse d'une publication fermée ; une objection en attente, non ; une objection annulée, peut-être |
| `:lang/known` | `agora.value.lang` | un document et chacune de ses citations par tnlr sont dans une langue connue |
| `:type/known` | `agora.value.type` | le type est pris dans la liste fermée |
| `:type/described` | `agora.value.type` | chaque type qu'utilise un document est décrit par une définition type-<type>, dans la langue du document |
| `:type/text` | `agora.value.type` | une œuvre a un auteur crédité ; tout autre document a un texte |
| `:version/minor` | `agora.value.version` | une mineure est absente (brouillon : pas de clé :minor) ou un entier ≥ 0 |
| `:identity/unique` | `agora.value.identity` | l'identité est unique parmi les versions publiées ; l':id est unique |
| `:identity/minors` | `agora.value.identity` | les mineures publiées d'une majeure vont de 0 à n, sans trou |
| `:identity/lineage-owner` | `agora.value.identity` | les versions d'une majeure, brouillons compris, appartiennent au propriétaire de sa première version publiée |
| `:citation/shape` | `agora.value.citation` | une citation est un {:id}, ou un tnlr qui suit sa grammaire (type, nom, langue, majeure) |
| `:citation/links` | `agora.value.citation` | un lien est complet (type:nom:langue@majeure ou id:…) et chaque lien est une citation |
| `:citation/published-before` | `agora.value.citation` | une citation par tnlr ne cite que ce qui était déjà publié |
| `:citation/inputs` | `agora.value.citation` | un document cite ce que son type prévoit : rien (:none), au moins un document (:required), ou exactement une œuvre (:one-work) |
| `:timestamp/version` | `agora.value.timestamp` | seule une version publiée, d'un type qui le permet, est horodatée |
| `:timestamp/hash` | `agora.value.timestamp` | l'empreinte d'un horodatage est l'empreinte de sa version |
