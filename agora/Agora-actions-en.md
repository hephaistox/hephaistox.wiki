# Agora — actions

[Version française](Agora-actions-fr)

## answer

`agora.action.answer/answer`

Answering an objection: the owner of the version contested declares that one of their
open publications answers it.

The publication already holds the change: a later version of the document contested. When
it is published, the objection is closed: closed means a change was made.

The owner of the open `publication` declares it answers `objection`. Refuses with:

- `:not-logged-in`, `:unknown-user`: who acts is no user;
- `:unknown-publication`: no publication has this `:id`;
- `:publication-closed`, `:publication-canceled`: the publication is no longer open;
- `:not-the-owner`: who acts does not own the publication;
- `:unknown-objection`: no objection has this `:id`;
- `:objection-closed`: the objection is already closed;
- `:objection-canceled`: its author canceled it;
- `:not-the-target-owner`: who acts does not own the version contested;
- `:already-answered`: the publication already answers the objection;
- `:no-change`: the publication holds no later version of the document contested;
- `:rules-broken`: the answer breaks a rule.

**Parameters** : `:publication`, `:objection`

## cancel-objection

`agora.action.cancel-objection/cancel-objection`

Canceling an objection: its author takes back a pending objection, mistaken or
convinced.

The objection stays visible, canceled: it awaits nothing any more, and is never reacted to.
Canceling changes nothing but the objection: an open publication that declares to answer
it keeps its answer, and publishing it later leaves the objection canceled.

The author of the pending `objection` cancels it. Refuses with:

- `:not-logged-in`, `:unknown-user`: who acts is no user;
- `:unknown-objection`: no objection has this `:id`;
- `:not-the-owner`: who acts did not write the objection;
- `:objection-closed`: the objection was answered, so a change was made;
- `:objection-canceled`: the objection is already canceled;
- `:rules-broken`: the cancellation breaks a rule.

**Parameters** : `:objection`

## cancel-publication

`agora.action.cancel-publication/cancel-publication`

Canceling a publication: its owner gives up an open publication.

It keeps its drafts, frozen, never published: nothing is lost. Its name stays taken: the
status is not part of the identity. No text says why.

Before canceling, the whole integrity is checked, as for publishing: every draft is owned
by the owner or a declared contributor.

The owner of the open `publication` cancels it: its drafts stay, frozen. Refuses with:

- `:not-logged-in`, `:unknown-user`: who acts is no user;
- `:unknown-publication`: no publication has this `:id`;
- `:publication-closed`: the publication is published;
- `:publication-canceled`: the publication is already canceled;
- `:not-the-owner`: who acts does not own the publication;
- `:foreign-draft`: a draft is owned by someone neither its owner nor a declared
  contributor;
- `:rules-broken`: the canceled publication breaks a rule.

**Parameters** : `:publication`

## create-person

`agora.action.create-person/create-person`

Creating a person: a logged-in user records someone without an account, to credit a
work to them.

A logged-in user creates a person without an account. `by` is that user, `{:id …}`; the
parameters are the person, `{:id :name}`. Two persons may share a name. Refuses with
`:not-logged-in` when nobody is logged in, and `:unknown-user` when no user has the id of
`by`.

**Parameters** : `:id`, `:name`

## delete-draft

`agora.action.delete-draft/delete-draft`

Deleting a draft: its owner, or the owner of the publication, removes it from an open
publication.

The owner of the publication has priority over its contributors: they delete any draft, so
no contributor can block the publication with a draft they never amend nor delete. They
never edit it: only its owner does.

A draft was never published: nobody outside its publication relies on it. Inside, another
draft may cite it by its id; deleting it would break that citation, written by someone
else, so it is refused.

The owner of `draft`, or of the open `publication`, deletes the draft. Refuses with:

- `:not-logged-in`, `:unknown-user`: who acts is no user;
- `:unknown-publication`: no publication has this `:id`;
- `:publication-closed`, `:publication-canceled`: the publication is no longer open;
- `:unknown-draft`: the publication holds no draft with this `:id`;
- `:not-the-owner`: who acts owns neither the draft nor the publication;
- `:draft-cited`: another draft of the publication cites it by its id;
- `:rules-broken`: the publication without it breaks a rule.

**Parameters** : `:publication`, `:draft`

## edit-draft

`agora.action.edit-draft/edit-draft`

Editing a draft: its owner changes what it says, in an open publication.

Only the owner of a draft edits it, not the owner of the publication. The identity of the
draft (type, name, language, major) and its owner never change: another identity is
another draft. What it says (`:content`) is replaced as a whole: title, text, citations,
and the attributes of a work.

The owner of a draft of the open `publication` replaces what it says by `draft`.
Refuses with:

- `:not-logged-in`, `:unknown-user`: who acts is no user;
- `:unknown-publication`: no publication has this `:id`;
- `:publication-closed`: the publication is published;
- `:unknown-draft`: the publication holds no draft with this `:id`;
- `:not-the-owner`: who acts does not own the draft;
- `:rules-broken`: the draft breaks a rule, e.g. a link that is no citation.

**Parameters** : `:publication`, `:draft`

## edit-objection

`agora.action.edit-objection/edit-objection`

Editing an objection: its author changes what a pending objection says.

What it says is replaced as a whole: title, text, reason, backing citations. Its name,
language, major and the version it contests never change. Once a publication declares to
answer it, it is frozen: the answer was prepared from what it said. To say something else,
its author writes another objection.

The author of the pending `objection` replaces what it says by `content`. Refuses with:

- `:not-logged-in`, `:unknown-user`: who acts is no user;
- `:unknown-objection`: no objection has this `:id`;
- `:not-the-owner`: who acts did not write the objection;
- `:objection-closed`, `:objection-canceled`: the objection is no longer pending;
- `:objection-answered`: a publication declares to answer it;
- `:unknown-reason`: the type of the version contested predefines no objection with this
  `:reason`;
- `:invalid-backing`: a citation backing it is of a type the reason does not admit;
- `:rules-broken`: the objection breaks a rule.

**Parameters** : `:objection`, `:content`

## edit-publication

`agora.action.edit-publication/edit-publication`

Editing a publication: its owner changes what an open publication says.

An open publication is edited in place: its title, the text describing its change, its
date. Its identity, status, contributors and documents never change this way.

The owner of the open `publication` replaces what it says by `content`. Refuses with:

- `:not-logged-in`, `:unknown-user`: who acts is no user;
- `:unknown-publication`: no publication has this `:id`;
- `:publication-closed`, `:publication-canceled`: the publication is no longer open;
- `:not-the-owner`: who acts does not own the publication, a contributor included;
- `:rules-broken`: the publication breaks a rule.

**Parameters** : `:publication`, `:content`

## erase-account

`agora.action.erase-account/erase-account`

Erasing an account: a user has their person and their account deleted.

What they wrote does not disappear: it is reattributed to Anonymus, one shared person, so
what survives groups every erased person together and identifies none. Their publications,
documents, objections, places as contributor and the works credited to them all go to
Anonymus. Only the attribution changes, never what is written: this is the one action
changing what others hold, the drafts they wrote in others' publications, because the law
asks it.

Their timestamps are removed: a proof of anteriority only serves the person claiming it,
and its hash holds their id. Their publications still open are canceled: nobody would
ever publish them.

Who acts erases their account. Refuses with:

- `:not-logged-in`, `:unknown-user`: who acts is no user;
- `:reserved-account`: who acts is Anonymus;
- `:rules-broken`: the erasure breaks a rule.

**Parameters** : 

## invite-contributor

`agora.action.invite-contributor/invite-contributor`

Inviting a contributor: the owner of an open publication lets another user write in it.

The invitation holds for this publication only, not for its other majors. Another action
revokes it.

The owner of the open `publication` invites the user `contributor` to write in it.
Refuses with:

- `:not-logged-in`, `:unknown-user`: who acts is no user;
- `:unknown-publication`: no publication has this `:id`;
- `:publication-closed`: the publication is published;
- `:not-the-owner`: who acts does not own the publication;
- `:not-a-user`: no user has the id of `contributor`;
- `:already-a-writer`: `contributor` already writes in it, as owner or contributor;
- `:rules-broken`: the invitation breaks a rule.

**Parameters** : `:publication`, `:contributor`

## object

`agora.action.object/object`

Objecting: a user contests a published version, asking its owner to change it.

Its owner may object too: the objection may come from someone without an account, on a
social network, in real life. A user may have several objections pending on a version,
for different reasons, but one per reason.

The objection takes the language of the version, its major 1, the status `:draft` (it
awaits an answer), and a name drawn from its title; when that name is taken in that
language, a number follows it: `que-veut-dire-rapide-2`.

Who acts contests the published `version`. Refuses with:

- `:not-logged-in`, `:unknown-user`: who acts is no user;
- `:id-taken`: something already has the objection's `:id`;
- `:unknown-version`: no published version has this `:id`, a draft included;
- `:unknown-reason`: the type of the version predefines no objection with this `:reason`;
- `:invalid-backing`: a citation backing it is of a type the reason does not admit;
- `:already-objected`: who acts has an objection pending on this version, for this reason;
- `:rules-broken`: the objection breaks a rule.

**Parameters** : `:id`, `:version`, `:content`

## open-publication

`agora.action.open-publication/open-publication`

Opening a publication: a logged-in user starts a new topic, to write documents in it.

The user becomes the owner of the publication, opened in its major 1, with no document. A
name is taken once per language: taking up a topic again is another action.

A logged-in user opens a publication. Refuses with:

- `:not-logged-in`, `:unknown-user`: who acts is no user;
- `:id-taken`: a publication, a document or an objection already has its `:id`;
- `:name-taken`: a publication of that language already has that name;
- `:rules-broken`: the publication breaks a rule.

**Parameters** : `:id`, `:name`, `:lang`, `:title`, `:text`, `:published-at`

## prepare-timestamp

`agora.action.prepare-timestamp/prepare-timestamp`

Preparing a timestamp: the owner of a published version asks to prove it existed now.

The version gets its timestamp, pending, holding its hash: OpenTimestamps, outside agora,
anchors it, and `record-timestamp` writes its proof.

The owner of the published `version` asks to timestamp it: a pending timestamp holding
its hash. Refuses with:

- `:not-logged-in`, `:unknown-user`: who acts is no user;
- `:unknown-version`: no published version has this `:id`, a draft included;
- `:not-the-owner`: who acts does not own the version;
- `:not-timestampable`: the type of the version may not be timestamped;
- `:already-timestamped`: the version already has its timestamp;
- `:rules-broken`: the timestamp breaks a rule.

**Parameters** : `:version`, `:requested-at`

## publish

`agora.action.publish/publish`

Publishing: the owner of an open publication closes it, and its drafts become published
versions.

Each draft gets its minor: the next one after the latest published of its major, or 0.
Every citation and link by id becomes a citation by tnlr. The objections the publication
answers are closed. A publication without document is not published: it is canceled, by
another action.

Before closing, the whole integrity is checked: every draft is owned by the owner or a
declared contributor, and the repository it gives breaks no rule.

The owner of the open `publication` publishes it at `published-at`. Refuses with:

- `:not-logged-in`, `:unknown-user`: who acts is no user;
- `:unknown-publication`: no publication has this `:id`;
- `:publication-closed`: the publication is already published;
- `:not-the-owner`: who acts does not own the publication;
- `:empty-publication`: the publication holds no document;
- `:foreign-draft`: a draft is owned by someone neither its owner nor a declared
  contributor;
- `:rules-broken`: the published repository breaks a rule, e.g. a citation by tnlr of a
  version not yet published.

**Parameters** : `:publication`, `:published-at`

## react

`agora.action.react/react`

Reacting: the author of a closed objection reacts to the change that answered it.

They open a new major of the objection: same name, same language, pending again. They may
react from any major: the new one comes after the latest major of the objection, not after
the one reacted to. It contests a version later than the one the latest major contested.
It is opened only when no major of the objection is pending: the answer came first.

The author of `objection` opens a new major of it, after its latest, on the newer
`version`.
Refuses with:

- `:not-logged-in`, `:unknown-user`: who acts is no user;
- `:id-taken`: something already has the new major's `:id`;
- `:unknown-objection`: no objection has this `:id`;
- `:not-the-owner`: who acts did not write the objection;
- `:objection-pending`: a major of the objection still awaits its answer;
- `:objection-canceled`: its author canceled its latest major, closing the discussion;
- `:unknown-version`: no published version has this `:id`;
- `:not-newer`: the version is not later than the one the latest major contests;
- `:unknown-reason`: the type of the version predefines no objection with this `:reason`;
- `:invalid-backing`: a citation backing it is of a type the reason does not admit;
- `:rules-broken`: the reaction breaks a rule.

**Parameters** : `:id`, `:objection`, `:version`, `:content`

## record-timestamp

`agora.action.record-timestamp/record-timestamp`

Recording a timestamp: the owner of a version writes the proof OpenTimestamps returned.

The calendars first return an incomplete proof; once anchored in a Bitcoin block, the
complete one replaces it. The status only moves forward. Checking the proof against the
hash is the job of OpenTimestamps, outside agora.

The owner of `version` writes `proof` on its timestamp, which takes `status`. Refuses
with:

- `:not-logged-in`, `:unknown-user`: who acts is no user;
- `:unknown-version`: no published version has this `:id`;
- `:not-the-owner`: who acts does not own the version;
- `:not-timestamped`: the version has no timestamp to record;
- `:status-not-advancing`: the status does not come after the current one;
- `:rules-broken`: the timestamp breaks a rule.

**Parameters** : `:version`, `:proof`, `:status`

## rename-user

`agora.action.rename-user/rename-user`

Renaming a user: a user changes the name agora shows for them.

The name belongs to the person: everything they wrote designates them by their id, so it
shows the new name at once, and no timestamp breaks. A user's name stays unique among the
users, regardless of case and accents: nobody passes for another.

Who acts takes `name`. Refuses with:

- `:not-logged-in`, `:unknown-user`: who acts is no user;
- `:name-taken`: another user has that name, regardless of case and accents;
- `:reserved-account`: the name is Anonymus's;
- `:rules-broken`: the name breaks a rule.

**Parameters** : `:name`

## revoke-contributor

`agora.action.revoke-contributor/revoke-contributor`

Revoking a contributor: the owner of an open publication stops a user writing in it.

The contributor first deletes their drafts: revoking is refused while they have some, so
nothing they wrote changes owner nor disappears silently.

The owner of the open `publication` revokes `contributor`. Refuses with:

- `:not-logged-in`, `:unknown-user`: who acts is no user;
- `:unknown-publication`: no publication has this `:id`;
- `:publication-closed`, `:publication-canceled`: the publication is no longer open;
- `:not-the-owner`: who acts does not own the publication;
- `:not-invited`: `contributor` is not a contributor of the publication;
- `:has-drafts`: `contributor` still has drafts in the publication;
- `:rules-broken`: the revocation breaks a rule.

**Parameters** : `:publication`, `:contributor`

## sign-up

`agora.action.sign-up/sign-up`

Signing up: someone without an account creates one.

Someone without an account signs up: a person, and the user that is its account.
`by` is `:anonymous`; its parameters are `{:id :name :provider :provider-id}`. Refuses
with `:already-logged-in` when someone is logged in: one signs up before having an
account. Refuses with `:already-signed-up` when a user already has this account: the
same provider and `:provider-id`. Refuses with `:reserved-account` for the name or the
login of Anonymus.

**Parameters** : `:id`, `:name`, `:provider`, `:provider-id`

## take-up

`agora.action.take-up/take-up`

Taking up a publication: its owner opens a new major, on the same topic.

Any major may be taken up: the new one comes after the latest major of the publication,
not after the one taken up. Taking up the major 2 when a major 3 exists opens the major 4.
It has the same name and language, opens empty, and has no contributor yet: an invitation
holds for one major. It is opened only when no major of the publication is open: two
majors are never open at the same time. The former majors stay as they were.

The owner of `publication` opens a new major, after its latest one. Refuses with:

- `:not-logged-in`, `:unknown-user`: who acts is no user;
- `:id-taken`: something already has the new major's `:id`;
- `:unknown-publication`: no publication has this `:id`;
- `:not-the-owner`: who acts does not own the publication;
- `:publication-open`: a major of the publication is still open;
- `:rules-broken`: the new major breaks a rule.

**Parameters** : `:id`, `:publication`, `:content`

## unanswer

`agora.action.unanswer/unanswer`

Withdrawing an answer: the owner of an open publication declares it no longer answers an
objection.

Until it is published, a publication may take back an answer declared by mistake. Once
published, the answer is made: the objection is closed.

The owner of the open `publication` takes back its answer to `objection`. Refuses with:

- `:not-logged-in`, `:unknown-user`: who acts is no user;
- `:unknown-publication`: no publication has this `:id`;
- `:publication-closed`, `:publication-canceled`: the publication is no longer open;
- `:not-the-owner`: who acts does not own the publication;
- `:not-answered`: the publication does not answer the objection;
- `:rules-broken`: the publication breaks a rule.

**Parameters** : `:publication`, `:objection`

## write-draft

`agora.action.write-draft/write-draft`

Writing a draft: the owner of an open publication, or one of its contributors, adds a
draft to it.

The draft takes the language of the publication. It has no minor yet: no `:minor` key. Its owner is who
writes it. It is a new document (major 1), a new version of a document (one of its majors,
for a minor), or its next major (a breaking change). A new minor is for the owner of the
major only, so nobody changes what citers of another's major read; anyone may write the
next major. The descriptions of the types are the exception: they belong to Agora, who alone
writes their versions.

Who acts writes `draft` in the open `publication`, as its owner or a contributor.
Refuses with:

- `:not-logged-in`, `:unknown-user`: who acts is no user;
- `:unknown-publication`: no publication has this `:id`;
- `:publication-closed`: the publication is published;
- `:not-a-contributor`: who acts is neither its owner nor a contributor;
- `:id-taken`: a publication, a document or an objection already has the draft's `:id`;
- `:already-in-publication`: the publication already holds a version of that document;
- `:invalid-major`: the major is neither one of the document's nor the next;
- `:not-the-lineage-owner`: the major is published already and owned by someone else: a
  new minor is for its owner only, anyone may write the next major;
- `:vocabulary-of-agora`: the draft describes a type, and who acts is not Agora;
- `:rules-broken`: the draft breaks a rule, e.g. a link that is no citation.

**Parameters** : `:publication`, `:draft`
