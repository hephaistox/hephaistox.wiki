# Agora — concepts

[Version française](Agora-concepts-fr)

## Person.

`agora.entity.person`

### Definition

A **person** is someone a writing can be attributed to. A person has an id and a display
name.

A person does not necessarily have an account. Victor Hugo is a person of agora: a work is
attributed to him, but he never logs in.

**Author** is a role of a person for a document: the one it is attributed to. It is not a
kind of person.

Elsewhere, a person is designated by its `:id` only, e.g. as the author of a work: see
`agora.value.reference`. An owner or a contributor is a user. Its name is read from the persons, never copied.

The persons the use cases name, with or without an account, are in
`agora/use_cases/persons.edn`.

### Goals

- Say **who answers** for a writing.
- Credit a **public author** who does not use agora.
- Only ever show a display name, never an id.

### Examples

```clojure
{:id #uuid "61a3d5a4-a94a-4e02-9e1e-0db6f5c03503" :name "Hephaistox"}   ; an account
{:id #uuid "6dee51b8-bd9b-4104-aefc-e082c0e1644c" :name "Victor hugo"}  ; an author without an account
{:id #uuid "00000000-0000-0000-0000-000000000001" :name "Agora"}        ; the platform itself, an account
```

"Agora" is the user who holds the contents of the platform: the vocabulary of types and
the example of the home page.

### Links

None: this is the first concept.

## User.

`agora.entity.user`

### Definition

A **user** is a person with an **account**: they log in to agora and write in it, with
their Google account or with a password.

Every user is a person. Not every person is a user:

|                                 | person | user                    |
|---------------------------------|--------|-------------------------|
| has a display name              | yes    | yes                     |
| may be attributed a writing     | yes    | yes                     |
| logs in, writes in agora        | no     | yes                     |
| unique display name             | no     | yes, among the users    |

A user's display name is unique. A person without an account's is not: two cited authors
may share a name.

### Goals

- Know **who acts** in agora, and check it at login.
- Tell apart those who write in agora from those agora cites.
- Prevent a user from passing for another: a display name stands for one user only. Names
  are compared regardless of case and accents.

### Examples

- "Hephaistox" is a user: he logs in with Google. He recorded the work "Les misérables".
- "Victor hugo" is a person without an account: that work is attributed to him, but he never logs in.
- "Agora" is a user: the account holding the contents of the platform. Its contents are
  owned by a user, so it answers the objections made to them.

### Links

- `agora.entity.person`: a user is a person with an account.

The users the use cases name are in `agora/use_cases/users.edn`. Each holds only
what the account adds to its person: `{:id :provider :provider-id}`. The `:provider-id`
is the id of the account at its provider: at Google, the OAuth link; for a password, the
login, agora being the provider. It is never agora's `:id`. Its name is its person's. No
email, no password.

## Document.

`agora.entity.document`

### Definition

A **document** is the unit of writing of agora. Everything written in agora is a document:
a definition, an article, a cited work, a publication.

A document has, apart from its identity:

- its **content**, what it says (`:content`): a **title**, most of the time a **text**, its
  citations and its **publication date**. Once published, the content never changes;
- a **language**;
- an **owner**: the user who answers for it, designated by its `:id`: who wrote it, or the
  account holding the contents of the platform, "Agora";
- for a work, an **author**: the person it is credited to, with or without an account;
- a **timestamp**, when its owner proved it existed at a date (`agora.value.timestamp`).

The publication date (`:published-at`) is an EDN `#inst`, in UTC.

Its other attributes are described by `agora.value.type`, `agora.value.name`, `agora.value.version` and
`agora.value.identity`.

### Goals

- One single concept for everything written. The same rules hold everywhere: versions,
  languages, citations.
- Always know who answers for what is written.

### Examples

The smallest document of the home page example:

```clojure
{:lang :fr
 :content {:title "Ma voiture est rapide"
           :text "Ma voiture est rapide."
           :inputs []
           :published-at #inst "2026-08-28T12:39:01Z"}}
```

Its owner is "Agora".

### Links

- `agora.entity.person`: the owner is a person.
- `agora.entity.user`: a user writes the document.
- `agora.value.lang`: every document is in one language.

## Publication.

`agora.entity.publication`

### Definition

A **publication** is a document of type `:publication` gathering a set of changes. It has a
title, a **text** (a sentence describing its change), a language, an owner and a
**status**:

- `:open`: it is still being written. Its documents are drafts.
- `:closed`: it is published. Its documents are published and frozen.
- `:canceled`: its owner gave it up. It keeps its drafts, frozen, never published: nothing
  is lost. Its name stays taken: the status is not part of the identity.

Every document that is not a publication belongs to **exactly one** publication: the one
that created it, its **origin publication** (`from-publication`). It never changes.

In an open publication, drafts **may cite each other**. That is the only exception to the
rule forbidding to cite a draft: they are published at the same time, so once the
publication is closed, no citation targets a draft any more. A draft cannot be cited from
another publication.

Inside the publication, a draft cites another draft by its **`:id`**: it has no minor yet,
its id is what ties it to the others. The citation is written `{:id "…"}` in `:inputs`,
and the link `[[id:…|label]]` in the text.

**Publishing** a publication means closing it. At that moment:

- every draft gets its minor: the one after the latest already published for the same
  major, or 0 when there is none. If another publication published a minor in between, it
  comes after it;
- every citation by `:id` becomes a citation by tnlr `(type, name, language, major)`, as every
  published citation.

A publication holds only documents **of its language**. The same publication exists in
several languages under one name, as any document. Its documents freely cite documents of
other languages, which it does not hold.

A publication **asserts nothing** and is not contested. What holds together is carried by
the documents citing each other: a deduction asserts that its conclusion follows from its
inputs, an article that its reasoning holds. Those documents are contested, not the
publication that published them. As any type, `:publication` is described by the document
`type-publication`.

A published document is frozen: its identity, owner and content never change. Only its
timestamp may be added, then completed. To **correct** it, its author publishes a new version of it
in a new publication. The former publication stays readable as it was.

A publication has only a **major**: no minor, no draft. Its status stands for the draft.
Open, it is edited in place, title included. Closed, it is frozen forever. It is corrected
by a new publication, so a minor would make no sense.

The owner of an open publication may **invite** other users to contribute: its
**contributors** (`:contributors`, each `{:id}`). Without an invitation, nobody else writes in it. Every
document names its own owner (`:owner`): who wrote it, the owner of the publication or a
contributor. The invitation holds for this publication only, not for its other majors, and
may be revoked.

While a publication is open, it keeps being edited. A **new major** is created only once
the last one is closed: two majors of a publication are never open at the same time.

A new major **takes up the same topic again**. Nobody cites a publication, so its major
does not signal a breaking change, as for the other documents: it marks a new take. Its
identity is:

```
(:publication, name, language, major)
```

### Goals

- Prepare several documents together, then publish them at once.
- Always know where each version comes from.
- Tell an evolution: one publication per step.
- Publish each language when it is ready, without waiting for the others.
- Write together, on invitation.
- Keep track of what was published, then corrected.

### Examples

The home page example fits in four closed publications, one per edition, each in `:fr`
and in `:en`:

| publication             | what it publishes                                 |
|-------------------------|---------------------------------------------------|
| `exemple-pedagogique-1` | the article 1.0                                   |
| `exemple-pedagogique-2` | the definition "Rapide" and the article 1.1     |
| `exemple-pedagogique-3` | the timing and the article 1.2                    |
| `exemple-pedagogique-4` | the deduction, the induction and the article 1.3  |

The two languages of the first edition:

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

"La méthode scientifique" is an open publication: its eight documents are drafts.

In that publication, the definition "Énoncé singulier" cites the definition "Énoncé
universel" by its id:

```clojure
{:type :definition :name "enonce-singulier"
 :content {:text "un énoncé portant sur un individu ou un événement déterminé … Là où l'[[id:a526a25d-c823-4295-a8b4-0e6514d3768a]] porte sur une classe non bornée, …"
           :inputs [{:id #uuid "a526a25d-c823-4295-a8b4-0e6514d3768a"}] …}}
```

Once published, that link becomes `[[definition:enonce-universel:fr@1]]`.

```clojure
{:type :publication :name "la-methode-scientifique" :lang :fr :status :open
 :owner {:id #uuid "61a3d5a4-a94a-4e02-9e1e-0db6f5c03503"}
 :documents [{:type :definition :content {:title "Énoncé universel" …}} …]
 :content {:title "La méthode scientifique" …}}
```

### Links

- `agora.entity.document`, `agora.value.type`: a publication is a document of type `:publication`.
- `agora.value.version`: open, it holds drafts; closed, published versions. Itself has only a major.
- `agora.value.identity`: its own has no minor.
- `agora.entity.person`: its owner.
- `agora.entity.user`: its contributors, invited by the owner.
- `agora.value.lang`: a publication has a language, the one of its documents.
- `agora.value.citation`: its documents cite beyond its language.

## Objection.

`agora.entity.objection`

### Definition

An **objection** is a special publication, of type `:objection`. Its text says
what it objects to, and its `:documents` designate **one single published version**, by
its `:id`: the one it wants to see evolve. It asks the owner to change it. It targets one
document, never a set: a whole graph is not contested.

It escapes the rule "a version belongs to one publication": the version it designates
stays the one of its origin publication. As a publication, it has a language, a major, an
owner and a **status**:

- `:draft`: it awaits an answer;
- `:closed`: it has been dealt with;
- `:canceled`: its author took it back. It stays visible, awaits nothing, and is never
  reacted to: canceling closes the discussion. A publication that answers it leaves it
  canceled.

Any user may object. An objection is written in the language of the document it targets.

The owner of the targeted document answers it with a publication designating it by its
`:id` (`:answers`) and holding a new version of the document. When that publication is
published, the objection is closed: **closed means a change was made**. The author of the
objection may then react to that change by opening the next major of the objection,
targeting the new version. A new major is opened only once the previous one is closed.

### Goals

- Contest a precise document, on its own ground, and obtain a change.
- Keep track of the discussion: each major of the objection answers a version of the
  document.
- Prevent contesting whole parts of the graph at once.

### Examples

The home page example: an active reader (Hephaistox2) objects after each edition of "Ma
voiture est rapide", and the next edition answers him.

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

The publication `exemple-pedagogique-2` answers it (`:answers`) and holds the edition 1.1,
which defines "rapide". Once it is published, the objection is closed.

"Et le modèle en général ?" is closed by the edition 1.3. The reader reacts to that change:
the major 2 of his objection, a `:draft`, designates the edition 1.3 and says that going
from one car to the whole model is a leap.

### Links

- `agora.value.identity`: an objection targets a precise version, minor included.
- `agora.entity.user`: its author is a user.
- `agora.entity.publication`: it is a kind of publication; a publication answers it.

`violations` applies the rules of every concept, objections included.

## Type.

`agora.value.type`

### Definition

The **type** of a document says what it is, hence how it is read and how it is discussed.
It is taken from a closed list:

| family     | types                                                                                                                                       |
|------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| grouping   | `:publication`                                                                                                                              |
| statements | `:definition`, `:assumption`, `:belief`, `:measurable-fact`, `:prediction`, `:deduction`, `:induction`, `:illustration`, `:counter-example` |
| explaining | `:article`                                                                                                                                  |
| provenance | `:work`, `:extract`                                                                                                                         |
| contesting | `:objection`                                                                                                                                |

Each type is described in agora itself, by a document of type `:definition` named
`type-<type>`: `type-definition`, `type-article`, `type-work`… That document gives the
meaning of the type, the phrase that opens its text and the way to contest it. The badge
showing a document's type links to it. These descriptions are the vocabulary of agora: they
belong to the user "Agora", who alone writes their versions.

Each type is also defined as data, in `definitions`: its family, what it cites
(`:inputs`), the phrase that opens its text (`:opening`), the default type of a document
built on it (`:consequence`) and the **objections it predefines**. A type can be objected,
and each type says how: a definition is never contradicted, but it can be completed or
competed with; a general claim is objected by a counter-example; a measure by its protocol
or a contradicting measure. Each objection says which types of documents may back it
(`:backed-by`). A publication and an objection predefine none: they are not contested.

**The type is part of the document's identity.** It never changes. Turning a deduction
into a definition means creating a new document of type `:definition`. The interface may
make that easy, but it is another document.

### Goals

- Give every document a **reading rule** and a **contesting rule**. A measure is not
  contested like a deduction.
- Prevent drifts of meaning: a publication never becomes an article.
- Define the opening phrase that starts the text of the document, according to its reading
  rule.
- Let the reader always know what a type means: its description follows the same rules as
  any document; it is versioned, cited and discussed.

### Examples

Three documents of different types:

```clojure
{:type :definition :content {:title "Rapide" …}}
{:type :article    :content {:title "Ma voiture est rapide" …}}
{:type :work       :content {:title "Les misérables" …}}
```

The type `:definition` is described by the document `type-definition`:

```clojure
{:type :definition
 :name "type-definition"
 :lang :fr
 :major 1
 :minor 0
 :content {:title "Définition"
           :text "un contrat sémantique qui fixe le sens d'un terme dans le graphe ; les termes clés des autres énoncés y renvoient.\n\nUne définition ne se conteste pas en elle-même : on lui oppose une autre définition du même mot. Le graphe fait alors apparaître l'ambiguïté — plusieurs définitions concurrentes pour un terme — au lieu de trancher." …}}
```

- Its text completes the phrase "Définition signifie …" ("Definition means …").
- Its first paragraph gives the meaning of the type.
- Its second paragraph says how to contest a document of that type.

That document is itself of type `:definition`: it describes itself, and its badge links to
it. Every other type description is a definition too, and its badge links to
`type-definition`.

The definition "Rapide" is of that type. Its badge links to that description:

```
┌──────────────────────────────────────────────────┐
│ [Définition] ──► type-definition                 │
│ Rapide                                           │
│ atteindre 100 km/h en moins de 5 secondes.       │
└──────────────────────────────────────────────────┘
```

So "Rapide" is not contested in itself: one writes another definition of "rapide".

### Links

- `agora.entity.document`: every document has exactly one type.

## Name.

`agora.value.name`

### Definition

The **name** of a document is a stable string grouping all its successive states, in all
its languages. It does not change when the title changes.

The name is opaque: it is not shown as a title, and no rule ties it to the title. In
practice it is drawn from the title at creation, in lower case, without accents, words
joined by hyphens: "Groupes et individus" gives `groupes-et-individus`. If the title then
changes, the name stays, not to break what cites it, and no longer matches the title.

Type descriptions are the exception: they are always named `type-<type>`, for instance
`type-definition`, as they don't change.

### Goals

- Follow one thought over time, even when its title or its text change.
- Point at a document without depending on its title.
- Stay readable: a name says what the document is about.

### Examples

The four editions of the home page article, in French and in English, are all named
`ma-voiture-est-rapide`.

The definition "Énoncé universel" is named `enonce-universel`. The illustration with the
same title is named `enonce-universel` too: it is of another type.

*Fictional example*: if a new version of the article is titled "Ma voiture est très
rapide", its name stays `ma-voiture-est-rapide`. The citations already pointing at it stay
valid.

### Links

- `agora.entity.document`: every document has a name.
- `agora.value.type`: two documents of different types are two different documents, even with
  the same name.

`from-title` gives the name drawn from a title. It is not a rule: a name stays valid when
the title changes. If that name is already taken by another document of the same type and
language, the author picks another one, without changing the title: a competing definition
of "Rapide" keeps the title "Rapide" and is named `rapide-en-vitesse-de-pointe`.

## Language.

`agora.value.lang`

### Definition

A **language** is the language a text is written in, noted by its two-letter ISO 639-1
code: `:fr`, `:en`.

### Goals

- Read agora in one's language.
- Write the same thought in several languages, without making it several thoughts.

### Examples

The title "Ma voiture est rapide" is in `:fr`. The title "My car is fast" is in `:en`.

### Links

None.

## Version and draft.

`agora.value.version`

### Definition

A document evolves by **versions**. A version is noted `major.minor`, for instance `1.3`.

- The **major version** (`:major`) changes when the change is **breaking**: what relied on
  the previous version might no longer hold.
- The **minor version** (`:minor`) changes for a **non-breaking** change: making precise,
  correcting, completing.

A published version is **immutable**. To change a published document, one writes a new
version of it.

A **draft** is a version being written: a version **without a minor**: no `:minor` key. It
is edited in place. Publishing it gives it its minor and freezes it.

### Goals

- Improve a writing without breaking what cites it.
- Keep the history: every published version stays readable.
- Work on a text before committing to its content.

### Examples

The article `ma-voiture-est-rapide` has four minor versions. None breaks the previous one:
each adds an argument.

| version | text (fr)                         |
|---------|-----------------------------------|
| 1.0     | Ma voiture est rapide.            |
| 1.1     | + the definition of "rapide"    |
| 1.2     | + the measured 0-to-100           |
| 1.3     | + the generalization to the model |

The eight definitions and examples of "La méthode scientifique" are still drafts:

```clojure
{:name "enonce-universel" :major 1 :content {:title "Énoncé universel" …}}
```

### Links

- `agora.entity.document`: a version is a state of a document.
- `agora.value.name`: the versions of a document share its name.

## Identity and tnlr.

`agora.value.identity`

### Definition

The **identity** of a document version is the quintuple:

```
(type, name, language, major, minor)
```

Two versions cannot have the same identity. Two documents of different types may hence
share a name: they are two distinct documents. It is allowed, even if odd in practice.

Every version also has an **id** (`:id`, a UUID) standing for it permanently. A draft has
one, while its identity is incomplete: it has no minor yet.

The **tnlr** is the identity without the minor:

```
(type, name, language, major)
```

It stands for a **lineage**: all the minors of one major. That is what is cited.

### Goals

- Designate a document without ambiguity.
- Make the type inseparable from the document: changing type means changing identity.

### Examples

Identity of the last edition of the home page article, in French:

```
  [:article, "ma-voiture-est-rapide", :fr, 1, 3]
```

The tnlr of the definition of "rapide", as the articles cite it:

```clojure
{:type :definition :name "rapide" :lang :fr :major 1}
```

### Links

- `agora.value.type`, `agora.value.name`, `agora.value.lang`, `agora.value.version`: the parts of the identity.
- `agora.value.reference`: the grammar of a tnlr.

## Reference.

`agora.value.reference`

### Definition

A **reference** designates something. Never used alone: its kind says what it designates,
and how.

- **By id** (`{:id …}`): one entity precisely, a person, a user, a publication, an
  objection, a version of a document. It holds nothing else: the entity itself, its name
  included, is read from the repository, never copied.
- **By tnlr** (`{:type :name :lang :major}`): a lineage, every minor of one major of a
  document. That is how a published version is cited.

### Goals

- Designate without copying: a change of the entity never leaves a stale copy.
- Say which kind of entity a designation expects.
- Let the entities designate each other without depending on each other.
- Cite a lineage, so a reader gets its latest minor.

### Examples

```clojure
{:id #uuid "61a3d5a4-a94a-4e02-9e1e-0db6f5c03503"}   ; Hephaistox, a user, as an owner
{:id #uuid "d6f0a3c2-6f1b-4c41-9a51-1f3e0c2a7b11"}   ; an objection a publication answers
{:type :definition :name "rapide" :lang :fr :major 1}  ; the definition of "rapide", cited
```

### Links

- `agora.value.identity`: the tnlr is the identity without the minor.

## Citation and link.

`agora.value.citation`

### Definition

A **citation** says that a document relies on another one. A document lists its citations
in `:inputs`: by tnlr, or by id for a draft of the same publication.

A **link** is a citation placed in the text, where it is used:

```
[[type:name:language@major|label]]
```

The type, the name, the language and the major are mandatory: a link always carries a
complete tnlr. The label is optional; without it, the title of the cited document is
shown.

Every link is a citation. A citation is not necessarily a link: one may rely on a document
without naming it in the sentence.

Only **published** versions are cited: a draft still changes, one cannot rely on it.

A citation may target a document in **another language**. The tnlr carries the
language of the cited document.

### Goals

- Make visible **what a writing rests on**.
- Go back from a claim to its supports, in one click.
- Write readable prose that keeps its supports.
- Cite a thought without freezing it to a minor: minors break nothing, so a citation stays
  valid when the cited document improves.
- Rely on what exists in another language, without translating it first.

### Examples

The edition 1.1 of the home page article cites the definition of "rapide" and places it
in its sentence:

```clojure
  {:type :article
   :name "ma-voiture-est-rapide"
   :lang :fr
   :major 1
   :minor 1
   :content {:text "Ma voiture est rapide. Par « rapide », j'entends atteindre 100 km/h en moins de 5 secondes ([[definition:rapide:fr@1|définition]])."
             :inputs [{:type :definition :name "rapide" :lang :fr :major 1}] …}}
```

The illustration "Énoncé universel" cites the definition it illustrates, with no link in
its text:

```clojure
{:type :illustration
 :content {:title "Énoncé universel"
           :text "Cet énoncé n'est borné ni dans le temps … ni dans l'espace. …"
           :inputs [{:type :definition :name "enonce-universel" :lang :fr :major 1}] …}}
```

*Fictional example*: a concept far more widespread in English than in French. A French
text cites it as it is, without waiting for it to exist in French:

```
… comme le montre le [[definition:nudge:en@1|nudge]] …
```

### Links

- `agora.value.lang`: the language of the cited document is part of the citation.
- `agora.entity.document`: a citation goes from one document to another.
- `agora.value.reference`: a citation is a reference, by tnlr or by id.
- `agora.value.type`: the type of the cited document is part of the citation and of the link.

## Hash.

`agora.value.hash`

### Definition

The **hash** of a value is the SHA-256 of its canonical text, in lower-case hexadecimal: 64
characters. The canonical text is the EDN of the value, its maps sorted by key. The same
value gives the same hash, in Clojure as in ClojureScript; any change gives another one.

### Goals

- Tell whether a content is exactly the one hashed earlier.
- Give a short, fixed-size fingerprint to timestamp a content.

### Examples

```clojure
(of {:b 1 :a 2}) ; same as (of {:a 2 :b 1})
```

### Links

- `agora.entity.timestamp`: a timestamp holds the hash of a published version.

## Timestamp.

`agora.value.timestamp`

### Definition

A **timestamp** proves that a published version existed at a date, without trusting agora.
It is a key of the version (`:timestamp`). The owner of the version asks for it, when its
type allows it (a prediction: one proves it was made before what it predicts), and records
its proof. A minor version has one timestamp at most: it is a key.

It holds the **hash** of the version, taken when it is asked for. The hash covers what never
changes once published: the identity, the id of the owner and the content. The name of the
owner, read from the persons, is outside: renaming a person never breaks a timestamp. The
timestamp itself is outside too.

The hash is anchored in Bitcoin by OpenTimestamps, outside agora, which returns a **proof**.
The status:

- `:pending`: asked for, no proof yet;
- `:incomplete`: a proof from the OpenTimestamps calendars, not yet anchored in a block;
- `:complete`: a proof anchored in a Bitcoin block.

A status only moves forward.

### Goals

- Prove, against anyone, that a prediction was made before its date.
- Never change what the version says: the timestamp is beside its content.

### Examples

```clojure
{:id #uuid "…" :type :prediction :name "ventes-2030" :lang :fr :major 1 :minor 0
 :owner {:id #uuid "…"}
 :content {:title "Les ventes de 2030" :text "…" :inputs [] :published-at #inst "…"}
 :timestamp {:hash "04ee5cc5…" :requested-at #inst "2026-10-27T09:00:00Z" :status :pending}}
```

### Links

- `agora.value.hash`: the hash of the version.
- `agora.value.type`: the types a timestamp applies to.
- `agora.value.version`: only a published version is timestamped.

## Repository.

`agora.repository`

### Definition

The **repository** is the whole state of agora: its persons, its users, its publications
and its objections.

```clojure
{:persons [] :users [] :publications [] :objections []}
```

Every action takes it and returns its **changes**: per kind, the entities it creates and
the entities it changes, each whole, and the entities it deletes, by their `{:id}`.

```clojure
{:created {:persons [...] :users [...]} :changed {:publications [...]}}
```

`apply-changes` applies them: a created entity is added, a changed one replaces the
entity with the same `:id`, a deleted one is removed. It never changes the repository in place.

### Goals

- Give the actions a single entry and exit point.
- One generic way to apply what any action does.
- Check at once every rule of every concept (`violations`).

### Examples

The empty repository, before anyone signs up: `empty-repository`. A sign-up returns
`{:created {:persons [anthony] :users [anthony-account]}}`.

### Links

- `agora.entity.person`, `agora.entity.user`, `agora.entity.publication`, `agora.entity.objection`: what it holds.

## Action.

`agora.action`

### Definition

An **action** is what someone does in agora. It is a pure function of the repository, who
acts (`by`) and its parameters, returning its changes: what it creates, changes and
deletes.

```clojure
(f repository by parameters) ;=> {:created {:persons [...]} :changed {:publications [...]}}
```

`agora.repository/apply-changes` turns them into the new repository.

The ids are created by the backend, outside the action, and given in its parameters: the
client never chooses one, and the action stays pure.

`by` is `:anonymous` when nobody is logged in, else the logged-in user, `{:id …}`. Each
action declares the grammar of its parameters in its `:parameters` metadata.

An action may **refuse**: it then throws, with the `:reason` of the refusal
(`:not-logged-in`, `:unknown-user`, `:name-taken`…), and nothing changes.

An action checks what it knows to refuse with a precise reason. Then `check-rules!` checks
every rule on the repository its changes give: an action never returns changes breaking a
rule.

### Goals

- One shape for everything someone does, so every action is run and tested the same way.
- Refusals as data: the reason says why, never a bare failure.

### Links

- `agora.repository`: what an action takes, and how its changes apply.
- `agora.entity.user`: who acts.
