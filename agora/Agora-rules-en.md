# Agora — rules

[Version française](Agora-rules-fr)

| rule | concept | what is checked |
|---|---|---|
| `:repository/shape` | `agora.repository` | a repository holds only persons, users, publications and objections, each as a vector |
| `:person/shape` | `agora.entity.person` | a person is {:id :name} |
| `:person/unique-id` | `agora.entity.person` | an :id designates one person only |
| `:user/shape` | `agora.entity.user` | a user is {:id :provider :provider-id}, :provider :google or :password |
| `:user/is-a-person` | `agora.entity.user` | a user is a person: its :id is a person's |
| `:user/unique-provider-id` | `agora.entity.user` | an account at a provider opens one user only |
| `:user/unique-name` | `agora.entity.user` | a user's name is unique among users, regardless of case and accents |
| `:document/shape` | `agora.entity.document` | a document follows its grammar: id, identity, owner, title, text, citations and publication date |
| `:document/vocabulary` | `agora.entity.document` | a type description, draft included, belongs to Agora |
| `:publication/shape` | `agora.entity.publication` | a publication follows its grammar: type :publication, a text, a language, a major and no minor, a status, an owner, its contributors and documents |
| `:publication/identity` | `agora.entity.publication` | the identity (name, language, major) is unique; the :id is unique among publications and documents |
| `:publication/content` | `agora.entity.publication` | a publication holds only documents of its language, never a publication |
| `:publication/status` | `agora.entity.publication` | open or canceled ⇒ drafts; closed ⇒ published versions |
| `:publication/majors` | `agora.entity.publication` | majors go 1..n; a new major only after a closed one |
| `:publication/one-version` | `agora.entity.publication` | two versions of a document are never in the same publication |
| `:publication/citations` | `agora.entity.publication` | published versions are cited by tnlr, a draft of the same publication by :id |
| `:publication/persons` | `agora.entity.publication` | every named person's :id is a person's |
| `:publication/owner` | `agora.entity.publication` | a publication and each of its documents are owned by a user; a document's owner is the publication's, or an invited contributor |
| `:publication/contributors` | `agora.entity.publication` | an invited contributor is a user |
| `:objection/shape` | `agora.entity.objection` | an objection follows its grammar: type :objection, a language, a major and no minor, a title, a text, a :reason, a status :draft, :closed or :canceled, an owner, a single {:id} targeted, its backing citations |
| `:objection/owner` | `agora.entity.objection` | the author of an objection is a user |
| `:objection/target` | `agora.entity.objection` | an objection designates by its :id a published version of a document, in its language |
| `:objection/reason` | `agora.entity.objection` | an objection invokes an objection its target's type predefines, and cites only documents of the types that may back it |
| `:objection/identity` | `agora.entity.objection` | the identity (name, language, major) is unique; majors go 1..n; a new major only after a closed one |
| `:objection/answer` | `agora.entity.objection` | an answer targets a known objection, by a publication of the targeted document's owner that changes it |
| `:objection/status` | `agora.entity.objection` | a closed objection is answered by a closed publication; a pending one is not; a canceled one may be |
| `:lang/known` | `agora.value.lang` | a document and every citation by tnlr are in a known language |
| `:type/known` | `agora.value.type` | the type is taken from the closed list |
| `:type/described` | `agora.value.type` | every type a document uses is described by a type-<type> definition, in the document's language |
| `:type/text` | `agora.value.type` | a work has a credited author; any other document has a text |
| `:version/minor` | `agora.value.version` | a minor is absent (draft: no :minor key) or an integer ≥ 0 |
| `:identity/unique` | `agora.value.identity` | the identity is unique among published versions; the :id is unique |
| `:identity/minors` | `agora.value.identity` | the published minors of a major go from 0 to n, without gap |
| `:identity/lineage-owner` | `agora.value.identity` | the versions of a major, drafts included, belong to the owner of its first published version |
| `:citation/shape` | `agora.value.citation` | a citation is an {:id}, or a tnlr following its grammar (type, name, language, major) |
| `:citation/links` | `agora.value.citation` | a link is complete (type:name:language@major or id:…) and every link is a citation |
| `:citation/published-before` | `agora.value.citation` | a citation by tnlr only cites what was already published |
| `:citation/inputs` | `agora.value.citation` | a document cites as its type says: nothing (:none), at least one document (:required), or exactly one work (:one-work) |
| `:timestamp/version` | `agora.value.timestamp` | only a published version, of a type that allows it, is timestamped |
| `:timestamp/hash` | `agora.value.timestamp` | the hash of a timestamp is the hash of its version |
