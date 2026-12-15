# OSLC Resource Shape Extensions

**Status:** Proposed extensions to OSLC Core 3.0. Parts 1 and 2 are implemented and in use in oslc4js, except Part 1's fallback to a vocabulary's `oslc:inverseLabel`, which oslc4js does not read yet. Part 3 (`oslc:superShape`) is implemented in a separate Java OSLC server; oslc4js does not resolve it yet.
**Target:** OASIS OSLC-OP (Open Services for Lifecycle Collaboration - Open Project).
**Tracking issue:** [oslc-op/oslc-specs#647](https://github.com/oslc-op/oslc-specs/issues/647).

This document collects the OSLC ResourceShape extensions proposed by the oslc4js project. Each extension is independently submittable to OSLC-OP; they are described together here because they share the same audience and the same broader goal — letting the shape carry enough domain context that clients can render and navigate without hardcoded type knowledge.

## Summary

| Property | Used on | Range | Purpose |
|---|---|---|---|
| `oslc:inversePropertyLabel` | `oslc:Property` | string | Human-readable label for the inverse direction of a directional link property. Its presence also marks the direction the server stores. |
| `oslc:icon` (already in the Core vocabulary) | `oslc:ResourceShape` | URI | Icon URL representing this resource type, for use in browsers, dialogs, diagrams, and Compact previews. |
| `oslc:superShape` | `oslc:ResourceShape` | `oslc:ResourceShape` | A higher-level resource shape that this shape inherits property constraints from. Supports DRY shape authoring when several concrete shapes share a common base. |

The first enables transparent inverse-link rendering. The second lets a server give every resource type a glyph that clients can show next to the title — without each client carrying its own per-domain icon table. The third lets shape authors express constraint inheritance, with conjunctive semantics computed at parse time across documents.

`oslc:inversePropertyLabel` and `oslc:superShape` are new terms. `oslc:icon` is already in the Core vocabulary, with no `rdfs:domain`; Part 2 proposes using it on shapes. `oslc:inversePropertyLabel` is not the same property as Core's existing `oslc:inverseLabel`; see "Relationship to `oslc:inverseLabel`".

## Part 1 — Inverse property label

A new property on `oslc:Property` nodes in an OSLC `ResourceShape`:

| Property | Range | Purpose |
|---|---|---|
| `oslc:inversePropertyLabel` | string | Human-readable label for the inverse direction of a directional link property. |

The name mirrors `jrs:inversePropertyLabel` (`http://jazz.net/ns/jrs#`), which IBM Jazz Reporting Services — the Lifecycle Query Engine and Report Builder — uses on shapes for the same purpose, to enable bidirectional report traversal. OSLC-OP's ShapeChecker already accepts the JRS term on property constraints. Adopting the same form under the `oslc:` namespace keeps tooling consistent.

This lets a resource shape declare, for a forward link property such as `bmm:channelsEffortsToward`, that its inverse label is `"Efforts Channeled By"`. Clients discovering incoming links to a resource can then render them on the target side using the inverse wording without needing a hardcoded inverse-type table.

## Motivation

OSLC relationships are directional: a triple `<source> <predicate> <target> .` is stored on the source resource. When a client displays the *target* resource, it has no built-in way to name or render the relationship — the predicate's local name belongs to the source's domain (e.g., `channelsEffortsToward` is a Strategy concept, not a Vision concept).

Existing clients handle this in one of two ways, both unsatisfactory:

1. **Hardcoded inverse tables.** DOORS Next and `oslc-client`'s `LDMClient` carry static maps from forward predicate URIs to human-readable inverse strings. Every new link type requires a client code change. The table drifts from the server's actual vocabulary.
2. **No inverse rendering.** The incoming link is shown with the forward predicate's local name prefixed by a back-arrow (e.g., `← channelsEffortsToward`). Users must infer link ownership and interpret the forward wording in reverse — cognitively expensive.

The OSLC contract already describes link properties declaratively via `ResourceShape`. Extending that declaration to cover the inverse direction removes both problems: the shape becomes the single source of truth, and clients reflect off it at render time.

## Relationship to `oslc:inverseLabel`

OSLC Core 3.0 already defines `oslc:inverseLabel`. It is a different property at a different layer, and this proposal neither replaces nor redefines it.

| | `oslc:inverseLabel` (Core 3.0) | `oslc:inversePropertyLabel` (proposed) |
|---|---|---|
| Subject | an `rdf:Property` in a vocabulary | an `oslc:Property` constraint in a shape |
| Says | how the inverse direction of the term reads | how the inverse direction reads in this server's contract, and that this server stores the link |
| Scope | every use of the term, everywhere | one server's contract |
| Controlled by | the vocabulary's namespace authority | the server that publishes the shape |

The two work together. The vocabulary label is a term's default inverse wording, and the shape label is the wording for one contract. A client looks for the shape's label first, and uses the vocabulary's when the shape declares none (see "Client behavior").

### History

All of the following is in the [oslc-op/oslc-specs](https://github.com/oslc-op/oslc-specs) history. Entries up to 2016 were imported from the OASIS OSLC Core TC's svn repository.

- **2014-02.** Arthur Ryman's W3C Member Submission, *[OSLC Resource Shape 2.0](https://www.w3.org/submissions/2014/SUBM-shapes-20140211/)*, §7.2 "Recommended Extensions", proposed `ext:isInverseProperty`. It was an optional boolean on `oslc:Property`, meaning that the described resource is the object of the property rather than its subject.
- **2015-02-13.** Steve Speicher added `oslc:inverseLabel` to the OSLC Core 3.0 draft vocabulary ([`0642840`](https://github.com/oslc-op/oslc-specs/commit/064284007c8f12e7775906283512ec798ed95eb4)). The motivating example was a query builder that has to describe `oslc_rm:validatedBy` from the test case's side, as "validates".
- **2015-12 to 2016-01.** The OASIS conversion of the Resource Shapes submission kept the Recommended Extensions and added `ext:inversePropertyName`. That property was later replaced by `ext:inverseProperty`, the URI of the inverse property, with labels for incoming links left to `oslc:inverseLabel` ([`4c3f13c`](https://github.com/oslc-op/oslc-specs/commit/4c3f13c8b8f5b1f23506e5061447cdbebc81e822)). The Core vocabulary's Inverse Labels section was made normative ([`a4f9694`](https://github.com/oslc-op/oslc-specs/commit/a4f9694f7d323e57d060f0b7a43e86e888db8c35)). It describes `oslc:inverseLabel` as a vocabulary annotation property "like `rdfs:label`", and gives the example `oslc_rm:validatedBy oslc:inverseLabel "validates"`.
- **2016-02-05.** The OSLC Core TC voted to remove the Recommended Extensions section from Resource Shapes 3.0, and `ext:isInverseProperty` and `ext:inverseProperty` went with it ([`6c32224`](https://github.com/oslc-op/oslc-specs/commit/6c32224d503874375e14bb0a24f0f47714d9d63c)). Since then Core has had only the vocabulary annotation.
- **2019-10 to 2020-07.** [#261](https://github.com/oslc-op/oslc-specs/issues/261) asked for inverse labels on QM vocabulary properties, for reporting tools that offer QM artifacts as link targets. Twelve were added in 2020 ([`61f0e67`](https://github.com/oslc-op/oslc-specs/commit/61f0e67daa8c3f3aa31074ca43c258901034aeeb), [#366](https://github.com/oslc-op/oslc-specs/pull/366)). These are the only uses of `oslc:inverseLabel` in any OSLC domain vocabulary. RM, CM and AM have none, and the RM example in the Core text was never added to the RM vocabulary.

### Why the vocabulary label cannot mark ownership

One could try to formalize link ownership with the existing term instead: a vocabulary property that has `oslc:inverseLabel` is the one stored, and a property without one is not. Checked against the ownership table in the [OSLC Linking Profiles project note](https://github.com/oslc-op/oslc-specs/blob/master/notes/linking-profiles/link-profiles.md), the rule fails in both directions:

- **Four of the twelve labelled QM properties are secondary predicates, which the table says are not stored.** CM owns all four links:
  - `oslc_qm:testsChangeRequest` ("tested by")
  - `oslc_qm:affectedByChangeRequest` ("affects")
  - `oslc_qm:blockedByChangeRequest` ("blocks")
  - `oslc_qm:relatedChangeRequest` ("relates to")

  These are correct as labels; #261 asked for them so that reports could offer QM artifacts as link targets. They say nothing about storage.
- **25 of the 27 primary predicates in the table, the ones that are stored, have no `oslc:inverseLabel`.** This covers every RM, CM and AM link property. Only `oslc_qm:validatesRequirement` and `oslc_qm:validatesRequirementCollection` fit the rule.

Making the rule hold would mean removing labels that were requested and are in use. It would also give a term in an OASIS Standard a meaning that its normative definition does not have.

### Why the constraint is the right place

1. **Ownership is a choice a group of servers makes, not a fact about the term.** The Linking Profile's ownership table records the usual choice and its rationale: a link is stored on the downstream side, the resource created later in the lifecycle. The same note recognizes that this does not suit every method. A team doing test-driven development creates test cases before the requirements they validate, and may want RM to store `oslc_rm:validatedBy` rather than QM storing `oslc_qm:validatesRequirement`. Where links are stored also depends on the profile: the Bi-Directional profile says servers *should* follow the table, the Config and Full profiles say they MUST, and the note records that ELM may still store backlinks when configuration management is off. A vocabulary term is shared by every server that uses it, so it cannot say which side a particular group of servers stores. Each server's shape can.
2. **The shape is reachable; the vocabulary often is not.** A client reaches shapes through `oslc:resourceShape` and `oslc:instanceShape`. A vocabulary is named only by its namespace, which is an identity, not a locator, and which often does not resolve ([oslc-op/oslc-specs#644](https://github.com/oslc-op/oslc-specs/issues/644)).
3. **A shape is a per-contract view of a term.** A property constraint can already present a term differently from its vocabulary — `dcterms:title` on the constraint, `rdfs:label` on the property — and the inverse wording belongs to the same presentation.
4. **The vocabulary may not be OSLC-OP's to annotate.** The AM rows of the ownership table use `jazz_am:` terms from IBM's vocabulary. A server's shape can constrain them; OSLC-OP cannot add triples to that vocabulary.

### What is different from 2016

The 2016 extensions addressed a different problem. `ext:isInverseProperty` let a shape describe a triple whose subject is some other resource, and `ext:inverseProperty` named an inverse predicate. This proposal does neither. Each constraint stays in the shape of the resource that stores the triple, and no inverse URI is minted. The commits do not record the TC's reasons for the 2016 removal.

Two things have changed since then. Configuration management makes single-sided storage necessary, because a baselined target cannot be modified to add a backlink. And the Linking Profiles note now defines ownership, but gives clients no way to discover it.

## Property definition

```turtle
@prefix oslc: <http://open-services.net/ns/core#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

oslc:inversePropertyLabel a rdf:Property ;
  rdfs:isDefinedBy oslc: ;
  rdfs:label "inverse property label" ;
  rdfs:comment "Human-readable label for the inverse direction of a link property constraint. Used by clients when rendering incoming links on the target side so link ownership is transparent to the user. Its presence marks the direction the server stores. Mirrors jrs:inversePropertyLabel used by IBM Jazz Reporting Services. Distinct from oslc:inverseLabel, which annotates the vocabulary term rather than a constraint on it." ;
  rdfs:seeAlso oslc:inverseLabel ;
  rdfs:domain oslc:Property ;
  rdfs:range xsd:string .
```

### Applicability

`oslc:inversePropertyLabel` is meaningful **only** on `oslc:Property` nodes whose `oslc:valueType` is `oslc:Resource`, `oslc:AnyResource`, or `oslc:LocalResource` — i.e., link properties. It has no defined semantics on literal-valued properties.

### Cardinality

Optional, with cardinality `zero-or-one` per `oslc:Property` node.

### Why no separate URI for the inverse direction

An earlier draft of this proposal included a companion `oslc:inversePropertyDefinition` property carrying a URI for the inverse direction. It was dropped because:

- No OSLC consumer queries by an inverse URI. The reverse direction of `<x> <forwardURI> <y>` is found by swapping subject and object on the same forward predicate; there is no separate stored triple and no need to name one.
- The "URI not declared as an `rdf:Property`" pattern it required (a referenceable handle that isn't itself a vocabulary term) created authoring confusion without enabling any concrete behavior.
- The presence-or-absence of `oslc:inversePropertyLabel` is sufficient to mark a property as a forward link versus an inverse view (see "Link ownership" below).
- OSLC link guidance recommends storing a link assertion in one place as `<x> <forwardURI> <y>` and not also define redundant backlinks such as `<y> <inverseURI> <x>`. The inverse direction is intended to be handled as a query instead of being stored redundantly.

### Link ownership — using presence of `oslc:inversePropertyLabel` as the signal

Some existing OSLC specifications already declare logically-inverse pairs in different vocabularies — for example, `oslc_rm:implementedBy` (declared on requirements) and `oslc_cm:implementsRequirement` (declared on change requests). The OSLC Linking Profile indicates which direction owns the triple: in this case, `oslc_cm:implementsRequirement` is the asserted link because change requests are not versioned resources, while requirements are.

In a shape that follows this convention:

- The **owning forward** property — e.g., `oslc_cm:implementsRequirement` on `ChangeRequestShape` — carries `oslc:inversePropertyLabel "implementedBy"`. This is the link clients create.
- The **inverse view** property — e.g., `oslc_rm:implementedBy` on `RequirementShape` — declares the property constraint but **omits** `oslc:inversePropertyLabel`. The absence signals that this declaration is a view, not a writable forward link; clients should not POST or PUT triples using this predicate.

Shape authors and ShapeChecker can use this convention to flag asymmetric link pairs: every linkable property should declare `oslc:inversePropertyLabel` unless it is deliberately a view onto a triple owned elsewhere.

A group of servers that stores a link on the other side — RM storing `oslc_rm:validatedBy` for test-driven development, say — declares that in its own shapes. The RM shape puts `oslc:inversePropertyLabel` on `oslc_rm:validatedBy`, and the QM shape omits it on `oslc_qm:validatesRequirement`. Clients discover the choice instead of assuming the profile's default (see Open Question 5).

## Usage example

A `VisionShape` in an OMG BMM vocabulary:

```turtle
@prefix oslc: <http://open-services.net/ns/core#> .
@prefix bmm: <http://www.omg.org/spec/BMM#> .
@prefix dcterms: <http://purl.org/dc/terms/> .

<#VisionShape>
  a oslc:ResourceShape ;
  oslc:describes bmm:Vision ;
  dcterms:title "Vision" ;
  oslc:property <#p-amplifiedBy> , <#p-madeOperativeBy> .

<#p-amplifiedBy>
  a oslc:Property ;
  oslc:name "amplifiedBy" ;
  oslc:propertyDefinition bmm:amplifiedBy ;
  dcterms:description "A Goal that amplifies this Vision." ;
  oslc:occurs oslc:Zero-or-many ;
  oslc:valueType oslc:Resource ;
  oslc:representation oslc:Reference ;
  oslc:inversePropertyLabel "Amplifies" .
```

A client displaying the Goal that amplifies this Vision sees the outgoing relationship labeled `"amplifiedBy"` (from the Goal's own shape). A client displaying the Vision sees the incoming relationship labeled `"Amplifies"` (from the forward shape's `oslc:inversePropertyLabel`). The storage is a single triple `<goal> bmm:amplifiedBy <vision> .`; both views are derived from it.

## Client behavior

### Discovery

A client populates a shape cache by:

1. Fetching the OSLC Service Provider Catalog.
2. For each ServiceProvider, fetching its CreationFactories.
3. For each CreationFactory with an `oslc:resourceShape`, fetching the shape document.
4. Parsing each `oslc:Property` node and recording: `predicateURI → inversePropertyLabel`.

### Rendering incoming links

Given a target resource URI and an incoming triple `<source> <predicate> <target> .`, the client looks up `predicate` across all cached shapes:

- If a matching property has `oslc:inversePropertyLabel`, render that as the relationship label.
- Otherwise, if the client can resolve the predicate's vocabulary and the vocabulary declares `oslc:inverseLabel` on the predicate, render that.
- If neither declares an inverse label, see the fallback below.

The client never needs to write the inverse triple; it is not stored, and treating it as stored would create inconsistency. Ownership is read from the shape only; a vocabulary's `oslc:inverseLabel` supplies wording, not ownership.

### Recommended fallback rendering (informal — implementations should but need not)

When a forward property has no inverse label in its shape or its vocabulary but the client still wants to surface the link as an incoming relationship, the recommended approach has two parts:

1. **Visual direction cue.** Render incoming links with a direction indicator that does not depend on the label text — italicize the row, prefix it with an arrow icon (`←`), use a distinct color, or place it in an "Incoming" section. This is what `oslc-browser` does today: incoming-link rows are italicized, and the Explorer graph italicizes incoming edge labels.
2. **Plain-text fallback for non-styled contexts** (LDM JSON serialization, CSV export, accessibility readers). Use the SPARQL property-path inverse-operator convention: prefix the forward predicate's `oslc:name` with `^`. For example, `^implementsRequirement` clearly denotes "the inverse direction of `implementsRequirement`" for SPARQL-aware consumers and is unmistakable in plain text.

These are guidance, not requirements. Implementations may choose other conventions provided they distinguish inverse rendering from forward rendering. The point is that the absence of an inverse label should never silently look like a forward link.

### Source-side cache seeding

The inverse metadata for an incoming predicate lives on the *source-side* shape (e.g., `bmm:channelsEffortsToward` is declared on `StrategyShape`). If a client only fetched the target's own shape (`VisionShape`), the cache would miss on the incoming predicate. Clients must seed the cache broadly — for example, by walking the ServiceProvider's CreationFactories at connection time — so the shapes that could declare incoming predicates are all present.

`oslc-browser`'s `useOslcClient.seedShapesFromServiceProvider` implements this pattern.

## Relationship to OSLC Link Discovery Management (LDM)

The LDM protocol returns raw triples — it does not carry labels. The client is responsible for labeling. Inverse shape metadata is what makes LDM results renderable without client-side hardcoding.

A minimally conformant LDM response:

```turtle
<source1> <predicate1> <target> .
<source2> <predicate2> <target> .
```

is rendered by a shape-aware client as:

| Relationship | Source |
|---|---|
| *(inverse label of predicate1, or `^localname` fallback)* | *(title of source1)* |
| *(inverse label of predicate2, or `^localname` fallback)* | *(title of source2)* |

## Contrast with hardcoded inverse tables

`oslc-client/LDMClient.js` carries a `INVERSE_LINK_TYPES` map of the form:

```javascript
const INVERSE_LINK_TYPES = {
  'http://open-services.net/ns/rm#validatedBy': 'validates',
  'http://open-services.net/ns/qm#validatesRequirement': 'validatedBy',
  // ... and so on for the standard OSLC RM/QM/CM link types
};
```

This is serviceable for the fixed set of OSLC standard link types but breaks down for any domain-specific vocabulary:

- A new BMM deployment would require a client rebuild.
- A new customer vocabulary would require client customization.
- A shared server with multiple tenant vocabularies would require runtime table merging.

The shape-extension approach makes the server's vocabulary authoritative and eliminates the client-side coordination burden entirely.

## Forward compatibility

Clients that do not understand `oslc:inversePropertyLabel` ignore it — it's an extra triple on the property node. The shape remains conformant OSLC ResourceShape 3.0 from a legacy client's perspective.

Servers that don't declare the extension continue to work with shape-aware clients; the clients fall back to the conventions described above.

## Open questions for OSLC-OP

1. Should `oslc:inversePropertyLabel` support language tags for internationalization (`rdfs:Literal` rather than `xsd:string`)?
2. Should a companion property `oslc:inversePropertyDescription` carry a longer text for tooltips?
3. Should this extension be formalized in concert with the OSLC Linking Profile so the absence-of-`inversePropertyLabel`-as-view-marker becomes a normative rule?
4. **Explicit or implied ownership?** The presence of the label marks the owned direction only because every owned link property is required to carry one. An explicit marker would keep the two facts apart: a boolean on the constraint, as Resource Shape 2.0's `ext:isInverseProperty` was for the view side. Is the implied form enough?
5. **Declared ownership and the Linking Profile.** The Config and Full profiles say servers MUST store each primary predicate on the owner-domain side given in the table. If a group of servers stores `oslc_rm:validatedBy` on the RM side, for test-driven development, and declares that in its shapes, does it still conform? Should the profile accept ownership declared in shapes as an alternative to the table?

Current oslc4js implementations take the simplest answer (plain `xsd:string`, no description, link-ownership convention only) to keep the minimum viable extension small. These questions can be revisited during OSLC-OP review.

---

## Part 2 — Type icons on resource shapes

A new property on `oslc:ResourceShape`:

| Property | Range | Purpose |
|---|---|---|
| `oslc:icon` | URI | URL of an icon (typically SVG) representing this resource type. |

This lets a `ResourceShape` advertise an icon glyph alongside its `dcterms:title` so clients can show a consistent visual cue for each resource type — in column browsers, creation dialogs, dependency diagrams, hover previews, anywhere a resource type appears.

### Property definition

```turtle
@prefix oslc: <http://open-services.net/ns/core#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

# OSLC Core 3.0 already defines oslc:icon, with no rdfs:domain, because oslc:Compact uses it.
# This proposal extends its comment only. Declaring rdfs:domain oslc:ResourceShape would make
# every oslc:Compact that carries an icon an inferred oslc:ResourceShape.
oslc:icon a rdf:Property ;
  rdfs:isDefinedBy oslc: ;
  rdfs:label "icon" ;
  rdfs:comment "URI of an image applicable to the resource. When declared on an oslc:ResourceShape, the icon represents the type the shape describes; servers MAY include this URI in the oslc:Compact representation of any resource whose oslc:instanceShape references the shape." .
```

`oslc:icon` is optional and has cardinality `zero-or-one` per ResourceShape.

### Note on the existing `oslc:icon` on Compact

OSLC Core already defines `oslc:icon` on `oslc:Compact` (the resource preview representation). That occurrence is *per resource* and was historically populated either by the server hand-coding logic or left empty. This extension proposes the **same property name** on `oslc:ResourceShape` — making the type-level icon declaration first-class, and giving Compact a deterministic source: read it from the resource's `oslc:instanceShape`. The property URI is identical. Core declares no `rdfs:domain` for it, so the vocabulary needs no change beyond its comment; what is proposed is its use on `oslc:ResourceShape`.

### Motivation

Today, clients that want type icons (e.g., DOORS Next showing a Requirement glyph, ETM showing a Test Case glyph) hardcode them in their UI code, keyed by resource type URI. That's the same coordination problem that `oslc:inversePropertyLabel` addresses for relationship names: every new domain requires a client change, and a shared client across multiple servers needs runtime icon-table merging.

Letting the shape declare the icon URL inverts the coupling: the server (or the domain vocabulary author) chooses the icon, the client reads it via the standard ResourceShape contract.

### Usage example

The BMM Vision shape:

```turtle
@prefix oslc: <http://open-services.net/ns/core#> .
@prefix bmm: <http://www.omg.org/spec/BMM#> .
@prefix dcterms: <http://purl.org/dc/terms/> .

<#VisionShape>
  a oslc:ResourceShape ;
  oslc:describes bmm:Vision ;
  dcterms:title "Vision" ;
  oslc:icon </icons/vision.svg> ;
  oslc:property <#p-amplifiedBy> , <#p-madeOperativeBy> .
```

The icon URL is resolved against the shape document's base URI per RDF rules, so a relative `</icons/vision.svg>` resolves to `http://server/icons/vision.svg` when the shape document is served from that server. Absolute URIs are equally valid for cases where the icon library lives elsewhere.

### Server behavior

A server SHOULD include the icon URL in any `oslc:Compact` representation it generates for a resource whose `oslc:instanceShape` references a shape declaring `oslc:icon`. The Compact's existing `oslc:icon` triple — historically rare in practice — gains a deterministic source.

Pseudocode:

```
when generating Compact for resource R:
  let shapeURI = R[oslc:instanceShape]
  if shapeURI:
    let icon = fetch(shapeURI)[oslc:icon]
    if icon: emit  R oslc:icon <icon>  in the Compact
```

This is what `oslc-service`'s Compact handler does (see `compact.ts`). The shape lookup is cached so the cost is one fetch per shape per server lifetime.

### Client behavior

A client receiving an `oslc:Compact` with `oslc:icon` MAY render the icon next to the resource's title, in dialogs, in diagram nodes, etc. A client that wants to show icons for resource types it has never seen before fetches the type's `ResourceShape` (from the catalog, via `oslc:resourceShape` on a creation factory) and reads `oslc:icon` directly.

### Format guidance

The URI's referent SHOULD be a small, square, monochrome-friendly image. SVG is preferred (scales for retina, recolorable via CSS `currentColor`). The size hint is 24×24, matching most icon libraries' native size.

oslc4js bundles 14 Material Design Icons (outlined variant) under `bmm-server/public/icons/`, one per BMM class with a creation factory.

### Forward compatibility

Clients that don't understand `oslc:icon` on the shape ignore the triple — it's an extra property on the shape node. The shape remains a conformant OSLC ResourceShape 3.0 resource. Servers that don't declare it produce Compact representations without the per-resource icon, which is the existing behavior.

### Open questions for OSLC-OP

1. Should there be `oslc:smallIcon` and `oslc:largeIcon` for size variants, paralleling `oslc:smallPreview` / `oslc:largePreview`?
2. Should `oslc:icon` accept multiple values for theming (light/dark, color variants)?
3. Should the property also be allowed directly on `oslc:CreationFactory` so creation dialogs can show the icon without first resolving the shape?
4. Should `oslc:icon` also be a property of `oslc:Property` to have icons for link types?

The minimum viable extension is a single optional URL on the shape, mirroring existing patterns. Variants and overrides can be layered later without breaking conformance.

---

## Part 3 — Resource shape inheritance

A new property on `oslc:ResourceShape`:

| Property | Range | Purpose |
|---|---|---|
| `oslc:superShape` | `oslc:ResourceShape` | A resource shape whose property constraints this shape inherits. Multiple values are allowed (multiple inheritance). |

The name mirrors `jrs:superShape`, which IBM Engineering Lifecycle Management (ELM) uses in Lifecycle Query Engine (LQE) and Report Builder (RB) to express shape inheritance for report-editor type hierarchies. Adopting the same form under the `oslc:` namespace keeps tooling consistent.

### Motivation

OSLC vocabularies use `rdfs:subClassOf` to express class hierarchies (e.g., `bmm:Goal rdfs:subClassOf bmm:DesiredResult`). But there is no corresponding mechanism in OSLC Core ResourceShapes — every concrete shape must enumerate every property it allows, including those that conceptually belong to a parent class. For domains with substantial class hierarchies (BMM has six abstract supertypes covering 14 concrete classes; SSE V-model vocabularies have similar shape), this causes large amounts of duplication and drift between conceptually-related shapes.

`oslc:superShape` lets a shape declare it extends one or more parents, and a conforming server/client resolves the chain at parse time to produce the effective constraint set.

### Why not derive inheritance from `rdfs:subClassOf`?

A natural objection: the vocabulary already expresses the class hierarchy via `rdfs:subClassOf`, so couldn't a validator discover which properties to inherit from that, making `oslc:superShape` redundant? In the simplest deployments — one shape per class, and every shape describing a class — the two would indeed produce the same result, and carrying both would be duplicative. But `oslc:superShape` is strictly more expressive, and the apparent redundancy disappears in exactly the cases this extension is designed to serve:

- **It resolves to a specific shape, not a class.** `rdfs:subClassOf` yields a parent *class* URI, but inheritance needs the parent *shape*. There is no ecosystem-wide index from class to shape, so deriving the shape would require having already loaded every candidate shape and searching by `oslc:describes`. `oslc:superShape` is a directly dereferenceable pointer to the shape itself — the same mechanism "Cross-document resolution" relies on.
- **It supports mixin shapes that describe no class.** A super shape MAY omit `oslc:describes` and act as a pure constraint bundle (e.g., a Dublin Core metadata mixin) shared across otherwise-unrelated shapes. There is no `rdfs:subClassOf` edge to derive from in that case; only a shape-level reference can express it.
- **It disambiguates when a class has multiple shapes.** A single class may have several shapes for different ServiceProviders, creation factories, or API contracts. `rdfs:subClassOf` cannot say which of them to inherit; `oslc:superShape` names the exact one.
- **It keeps shape parsing decoupled from the vocabulary.** Making `rdfs:subClassOf` the inheritance signal would force every shape parser to resolve and reason over vocabulary documents — precisely the coupling the "SHOULD, not MUST" consistency rule (see "Relationship to `rdfs:subClassOf`") deliberately avoids.

The two mechanisms live in different layers and complement rather than compete: `rdfs:subClassOf` is class-hierarchy semantics in the **vocabulary**; `oslc:superShape` is constraint inheritance in the **shape**. Their relationship, and the recommendation to keep the described classes consistent, is detailed in "Relationship to `rdfs:subClassOf`" below. This mirrors `jrs:superShape` in IBM ELM, which likewise expresses inheritance at the shape level rather than deriving it from the class hierarchy.

### Two orthogonal concerns: when to flatten, and what to publish

Two further questions must be answered independently of whether `oslc:superShape` exists — they concern the *plumbing* of inheritance, not its *signal*, so they are recorded here rather than being lost:

1. **When is the inherited constraint set materialized?** Three points are available, and they compose rather than exclude one another:
   - author DRY with `oslc:superShape`, then **publish flattened** Turtle so the served shape is self-contained and legacy clients need not resolve the chain (recommended — see Open Question 1);
   - flatten at server read-time, before validating instances against the effective shape;
   - flatten at client parse-time (the consumer behavior specified under "Client behavior").

   The recommended default — author with `oslc:superShape`, publish flattened — yields DRY source *and* self-contained wire artifacts. This is what dissolves any genuine duplication concern: authors never hand-maintain both `oslc:superShape` and a flattened property list; the flattened form is generated, not authored.
2. **What do the human-readable `*-Shapes.html` files show?** Either the full effective (flattened) constraint set, or only the properties the subclass adds with a link to the parent. Recommendation: show the full effective set so a reader sees the complete contract an instance must satisfy, with inherited rows visually marked and attributed to their originating shape.

These are authoring/publishing guidelines, not part of the normative property semantics.

### Property definition

```turtle
@prefix oslc: <http://open-services.net/ns/core#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

oslc:superShape a rdf:Property ;
  rdfs:label "super shape" ;
  rdfs:comment "A higher-level oslc:ResourceShape that this shape inherits property constraints from. Multiple values express multiple inheritance. The effective constraint set for the subshape is the conjunction of the subshape's own constraints with the constraints inherited from every reachable super shape; an instance must satisfy all of them. A conjunction with no satisfying values (e.g., contradictory cardinality or disjoint value types) is unsatisfiable and is a shape authoring error." ;
  rdfs:domain oslc:ResourceShape ;
  rdfs:range oslc:ResourceShape .
```

`oslc:superShape` is optional and has cardinality `zero-or-many`. Order of `oslc:superShape` values is not semantically significant for constraint resolution (conjunction is commutative); ordering may still be used by tooling for display purposes.

### Semantics

`oslc:superShape` expresses IS-A in the shape: an instance of the subshape's `oslc:describes` class must satisfy the subshape's *own* constraints AND every constraint inherited from any reachable super shape, transitively. The effective constraint set is therefore the **conjunction** of all contributing constraints, matched on `oslc:propertyDefinition`.

When a shape declares one or more `oslc:superShape` references:

1. **Property collection.** Every `oslc:property` constraint declared on any reachable super shape, transitively, contributes to the subshape's effective constraint set. The subshape's own `oslc:property` declarations also contribute.
2. **Per-property conjunction.** For each distinct `oslc:propertyDefinition` that appears in two or more contributions, the effective constraint is the conjunction of all contributing constraints (see "Per-constraint-type conjunction rules" below). The subshape's own constraints participate on equal footing with inherited ones — they tighten, never override.
3. **Unsatisfiability is an authoring error.** A conjunction whose constraints have no overlapping satisfying values (for example, two contributors require disjoint `oslc:valueType` values, or one requires `oslc:readOnly true` while another requires `false`) is unsatisfiable. Conforming parsers MUST reject an unsatisfiable shape with an error that names every contributing shape and the conflicting constraint, modeled on LQE's UI affordance (a conflict marker that names the offending source) but enforced as a hard error rather than a soft warning, because the use case is authoring not reporting.
4. **Cycle detection.** A shape that participates in a `oslc:superShape` cycle (`A → B → A`, or longer) is invalid. Conforming parsers MUST detect cycles and report an error rather than enter an infinite loop.
5. **Identity attributes are NOT inherited.** `oslc:describes`, `dcterms:title`, `dcterms:description`, and `oslc:icon` identify the subshape itself and are NOT pulled from super shapes.

### Per-constraint-type conjunction rules

Conjunction is defined per constraint type. The table below specifies, for each OSLC ResourceShape property that may appear on `oslc:property` nodes, how multiple contributing values combine. Where a row says "contradiction," the shape is unsatisfiable and the parser MUST raise an authoring error.

| Constraint | Conjunction rule | Contradiction case |
|---|---|---|
| `oslc:occurs` | Intersect the integer interval `[lower, upper]` of each contributor, where the four OSLC cardinalities map to `Exactly-one → [1,1]`, `Zero-or-one → [0,1]`, `One-or-many → [1,∞]`, `Zero-or-many → [0,∞]`. Effective interval = `[max(lower_i), min(upper_i)]`. The interval is then mapped back to the most restrictive of the four named cardinalities that exactly matches it. | None among the four named OSLC cardinalities — every pair has a non-empty intersection. (A future extension introducing bounded cardinalities like exactly-2 could produce contradictions.) |
| `oslc:valueType` | Intersection. If all contributors agree, that type. If one is a subtype of the others under `xsd:`/RDF subtyping, the most specific wins. | Two distinct, non-subsumed types (e.g., `xsd:string` ∩ `xsd:integer`, or `xsd:string` ∩ `oslc:Resource`). |
| `oslc:range` | Intersection of allowed classes. If one is a subclass of the other (via `rdfs:subClassOf`), the more specific class wins. If neither subsumes the other, both must be retained as alternatives only when the surrounding semantics permit; otherwise the contributors are disjoint. | Disjoint sibling classes with no common subclass (e.g., `bmm:Goal` ∩ `bmm:Mission`). |
| `oslc:representation` | All contributors MUST agree on the same value. | `oslc:Reference` vs `oslc:Inline` vs `oslc:Either` mismatch. |
| `oslc:allowedValue` / `oslc:allowedValues` | Set intersection of the enumerated values. | Empty intersection. |
| `oslc:readOnly` | Logical OR — if any contributor says `true`, the effective value is `true`. (Tightening to read-only is always permitted; the subshape cannot reopen what a parent has frozen.) | None — OR is total over booleans. |
| `oslc:hidden` | Logical OR. | None. |
| `oslc:name` | All contributors MUST agree on the same name. | Different `oslc:name` values bound to the same `oslc:propertyDefinition`. |
| `dcterms:description` | Subshape's description wins for display purposes; super descriptions remain available through introspection. Descriptions do not constrain values. | None. |
| `oslc:inversePropertyLabel` | Subshape's label wins for display; super labels remain available through introspection. Labels do not constrain values. | None. |
| `oslc:icon` (on the shape, not on `oslc:property`) | Identity attribute; not inherited (see "Identity attributes" above). | N/A. |

A constraint not mentioned in this table is conjoined by direct equality (all contributors MUST agree) and is otherwise a contradiction. New constraint types added by future OSLC extensions SHOULD specify their own conjunction rule in the same form.

### Tightening, not loosening — restated under conjunction

Under conjunctive semantics, a subshape constraint can only further restrict an inherited constraint; it can never relax one. A subshape attempting to "loosen" an inherited constraint will produce one of two outcomes depending on the constraint type:

- **Strict-equality types** (`oslc:representation`, `oslc:name`): loosening is a contradiction and parsing fails.
- **Interval/intersection types** (`oslc:occurs`, `oslc:valueType`, `oslc:range`, `oslc:allowedValue`): the subshape's wider value is ignored — the inherited narrower value dominates the intersection.
- **OR-aggregated types** (`oslc:readOnly`, `oslc:hidden`): the subshape cannot override a parent's `true` with `false`; logical OR makes the parent's `true` dominant.

This is a behavioral guarantee, not advisory guidance. Implementations need not warn on attempted loosening; the conjunction rules themselves enforce the parent's contract.

### Usage example

A BMM-style hierarchy where `GoalShape` and `ObjectiveShape` share the same OSLC AM base properties via a common super shape:

```turtle
@prefix oslc: <http://open-services.net/ns/core#> .
@prefix bmm: <http://www.omg.org/spec/BMM#> .
@prefix dcterms: <http://purl.org/dc/terms/> .

<#MotivationalElementShape>
  a oslc:ResourceShape ;
  oslc:describes bmm:MotivationalElement ;
  dcterms:title "Motivational Element (base)" ;
  dcterms:description "Shared OSLC AM properties for every BMM motivational element. Not instantiable on its own." ;
  oslc:property <#p-title> , <#p-description> , <#p-creator> , <#p-created> , <#p-modified> , <#p-instanceShape> .

<#GoalShape>
  a oslc:ResourceShape ;
  oslc:describes bmm:Goal ;
  dcterms:title "Goal" ;
  oslc:superShape <#MotivationalElementShape> ;
  oslc:property <#p-amplifiedBy> , <#p-quantifiedBy> .

<#ObjectiveShape>
  a oslc:ResourceShape ;
  oslc:describes bmm:Objective ;
  dcterms:title "Objective" ;
  oslc:superShape <#MotivationalElementShape> ;
  oslc:property <#p-quantifies> , <#p-measureOfProgress> .
```

After parsing, `GoalShape`'s effective constraint set is the union: `<#p-title> , <#p-description> , <#p-creator> , <#p-created> , <#p-modified> , <#p-instanceShape> , <#p-amplifiedBy> , <#p-quantifiedBy>`. Same for `ObjectiveShape` with its own additions.

Refactoring an existing flat-shape vocabulary to use `oslc:superShape` is a purely declarative change: the on-disk shape files become much smaller and easier to maintain; the on-wire effective shapes (as seen by consuming clients) are identical.

### Cross-document usage example

The example above shows inheritance within a single shape document. A more realistic OSLC deployment splits the inheritance chain across documents: a common OSLC AM resource shape lives once, and multiple domain shape files (BMM, MRM, SSE, …) inherit from it. OSLC AM 3.0 already publishes such a base: `:ResourceShape`, describing `oslc_am:Resource`, in the shapes document served at `http://open-services.net/ns/am/shapes/3.0` (property list abridged):

```turtle
@prefix oslc_am: <http://open-services.net/ns/am#> .
@prefix oslc: <http://open-services.net/ns/core#> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix : <http://open-services.net/ns/am/shapes/3.0#> .

:ResourceShape
  a oslc:ResourceShape ;
  oslc:describes oslc_am:Resource ;
  dcterms:title "Resource" ;
  oslc:property :type , :identifier , :title , :description , :creator , :created , :modified ,
    :instanceShape , :derives , :elaborates , :refine , :satisfy , :trace .
```

And in the BMM domain's `BMM-Shapes.ttl`, served from a separate document:

```turtle
@prefix oslc: <http://open-services.net/ns/core#> .
@prefix oslc_am: <http://open-services.net/ns/am#> .
@prefix bmm: <http://www.omg.org/spec/BMM#> .
@prefix dcterms: <http://purl.org/dc/terms/> .

<#GoalShape>
  a oslc:ResourceShape ;
  oslc:describes bmm:Goal ;
  dcterms:title "Goal" ;
  oslc:superShape <http://open-services.net/ns/am/shapes/3.0#ResourceShape> ;
  oslc:property <#p-amplifiedBy> , <#p-quantifiedBy> .
```

When a conforming parser reads `BMM-Shapes.ttl` and encounters the `oslc:superShape <http://open-services.net/ns/am/shapes/3.0#ResourceShape>` reference, it dereferences the URI's document part via HTTP (per linked-data convention; see "Cross-document resolution" below), locates the `:ResourceShape` node in the returned RDF, and conjoins those constraints with `GoalShape`'s own. `MRM-Shapes.ttl` does the same for its own resource shapes; both domains thereby share a single source of truth for AM resource metadata.

### Client behavior

A conforming consumer (shape parser, browser, MCP shape-output renderer):

1. Reads the shape document.
2. For each shape with one or more `oslc:superShape` references, walks the chain depth-first, collecting every contributing `oslc:property` constraint, transitively.
3. Detects cycles and reports an error rather than infinite-looping.
4. Groups contributing constraints by `oslc:propertyDefinition` and computes the conjunctive effective constraint per the rules in "Per-constraint-type conjunction rules" above.
5. Raises an authoring error if any effective constraint is unsatisfiable, naming every contributing shape and the conflicting constraint type.
6. Presents the flattened (conjoined) constraint set to downstream code as the shape's effective properties.

The shape document itself MAY preserve the original `oslc:superShape` triples for round-tripping and display purposes. Consumers MUST treat the flattened constraint set as authoritative for validation.

### Cross-document resolution

`oslc:superShape` references commonly cross shape-document boundaries. This is the primary motivation for the extension: reusing constraint sets across domain shape files, not just within one. For example, both MRM and BMM `oslc:ResourceShape` definitions may inherit a common base shape (the AM 3.0 `:ResourceShape` above, say) defined once in an OSLC Architecture Management shape document, so that the shared `dcterms:title` / `dcterms:description` / `dcterms:creator` / `oslc:instanceShape` constraints live in one place and both domains track changes to them automatically.

Conforming parsers MUST resolve cross-document `oslc:superShape` references. The resolution algorithm follows linked-data discipline — the URI is the source of truth and is dereferenceable at the namespace authority that controls it:

1. **Same-document parent.** If the URI's document part (the URI minus its fragment) matches the shape document being parsed, the parent is read directly from the in-memory graph.
2. **Cross-document parent.** If the URI's document part differs, the parser dereferences the URI's document part via HTTP GET with `Accept: text/turtle, application/rdf+xml` (per OSLC discovery conventions), parses the returned RDF, and locates the `oslc:ResourceShape` node at the requested fragment.
3. **Namespace-authority hosting.** The namespace authority that controls the URI is responsible for serving a resolvable RDF representation of the referenced shape document. For OSLC-OP's own domains this is partly in place. As of December 2026, open-services.net serves the 3.0 shapes for Core, AM and CM at `http://open-services.net/ns/{core,am,cm}/shapes/3.0`; RM and QM serve only their 2.1 shapes (`…/shapes/2.1`), and Configuration Management serves no shapes document. Other authorities are in the same position: OMG, ISO and W3C mint namespaces for their specifications, but not all of them resolve — `http://www.omg.org/spec/BMM` does not ([oslc-op/oslc-specs#644](https://github.com/oslc-op/oslc-specs/issues/644)). `oslc:superShape` resolution needs no new infrastructure, since it is one more linked-data dereference, but a domain can inherit only from a base shape that its authority actually serves (see Open Question 4).
4. **Local caching and offline operation.** Implementations MAY cache resolved shape documents locally (in memory, on disk, or as bundled assets) to avoid repeated network requests, support air-gapped deployments, and pin to known-good shape versions. A local cache is an optimization over the canonical namespace-authority dereference, not a substitute for it. On cache miss, the parser MUST fall back to HTTP. Servers that ship with cached shape documents SHOULD document which versions are cached and provide a refresh mechanism.
5. **Cycle detection spans documents.** Cycles MUST be detected across the full reachable graph of `oslc:superShape` references regardless of document boundaries, not just within a single document.
6. **Unresolved parents are an error.** If a `oslc:superShape` URI cannot be resolved (HTTP 404, dereference failure, missing fragment in the fetched document, network error with no cached copy and offline mode required), the subshape is unparseable and the parser MUST raise an error naming the unresolved URI. The subshape MUST NOT be returned as if it had no parent — that would silently produce a constraint set missing inherited contracts.

The conjunctive semantics specified above apply uniformly to inherited constraints regardless of which document each contributing super shape lives in. A shape that inherits from a hosted `oslc_am:ResourceShape` and from a domain-specific base shape sees the conjunction of constraints from both.

### Conjunction beyond inheritance: multiple shapes on one class

`oslc:superShape` is one way to combine constraint sets, but it is not the only way. The same conjunctive semantics apply to a more general scenario: **multiple `oslc:ResourceShape` definitions applied to the same vocabulary class within a single validation context.**

Concretely, an OSLC server validating a new resource may apply several shapes to one class simultaneously — for example, a profile-level base shape (a hosted OSLC AM `ResourceShape` carrying Dublin Core metadata constraints) AND a domain-specific shape (the server's `bmm:GoalShape`) — without either shape declaring `oslc:superShape` on the other. The effective constraint set the instance must satisfy is the conjunction of all applied shapes' constraints, computed by the same per-constraint-type rules above. A shape parser MAY accept a list of shape URIs and produce the conjoined effective shape in exactly the same way it produces a flattened `oslc:superShape` chain — the conjunction operator is the same operation regardless of how the contributing shapes were collected.

| | Naming | Composition mechanism | Effective constraints |
|---|---|---|---|
| Authored inheritance | `<#Sub> oslc:superShape <#Super>` | declared in the shape document by the shape author | conjunction (per the rules table above) |
| Ad-hoc multi-shape application | "validate against `<#A>` and `<#B>`" simultaneously | declared by the server's runtime configuration, not the shapes themselves | conjunction (identical operator, identical result) |

`oslc:superShape` is therefore a **convenience for naming a recurring conjunction**; the conjunction itself is what carries the semantics. This generalization is what makes the model composable: a server that builds an effective shape from multiple sources — an authored inheritance chain plus an ad-hoc additional shape contributed by a domain policy layer, say — applies the conjunction operators uniformly to all contributors.

This pattern is **uncommon in current OSLC server practice** — most servers pick one canonical shape per resource type, and applying several shapes to the same class is rare. But the model supports it cleanly, and a future OSLC server architecture that composes shapes from multiple sources (profile + domain + policy + per-tenant overlay, for example) would use exactly the conjunction operators specified here. Notably, this is **not** the same operation as cross-context merging described next; the difference is whether the contributors are reconciled inside one validation context (conjunctive, errors on contradiction) or across separate contexts (LQE-style merge, union with UI flagging).

### Relationship to cross-context shape merging

Authored inheritance (`oslc:superShape`) and ad-hoc multi-shape application (the previous section) both operate within a **single validation context** — a single OSLC server enforcing a single effective shape on instances of a class. Their conjunctive semantics treat conflicts as authoring errors; the contributing parties must reconcile them before instances can be validated.

A third operation, **cross-context shape merging**, addresses a different need: combining shapes that constrain the same class but originate in different *contexts* — different ServiceProviders, different ELM project areas, different OSLC Configuration Management configurations — for the purpose of federated reporting across those contexts. The consumer is a cross-project query, not a creation-factory validator. An analyst wants one report that runs against several project areas whose type systems have drifted apart, and would prefer the report to remain usable rather than fail.

IBM ELM's Lifecycle Query Engine performs this operation system-internally by injecting `merge:mergeShape` edges keyed on deterministic merged URIs of the form `https://jazz.net/ns/lqe/merge/gensym/<domain>/<shapeName>`, unioning the contributing shapes' property sets, and surfacing per-property conflicts in the Report Builder UI (a question-mark icon with hover text that names the offending project area, plus a warning that "your report might return unexpected results"). LQE's algorithm is documented in [jazz.net article 91481, "A look inside LQE and Report Builder"](https://jazz.net/library/article/91481).

The three operations differ along three axes — consumer, conflict semantics, and authoring mechanism — and each axis is what makes the operation fit its use case:

| Operation | Consumer | Conflict semantics | Author-controlled? |
|---|---|---|---|
| Authored inheritance (`oslc:superShape`) | Server-side validation (creation factories, conformance) | Conjunction with hard rejection on contradiction | Yes — explicit in the shape document |
| Ad-hoc multi-shape application | Server-side validation (same context) | Conjunction with hard rejection on contradiction | Yes — explicit in the server runtime configuration |
| Cross-context merging (`merge:mergeShape`, LQE) | Federated reporting / cross-project query | Union of properties with UI flagging on per-property conflicts | No — system-injected automatically |

The distinction matters for the design of `oslc:superShape`: by scoping it (and its sibling, ad-hoc multi-shape application) to single-context conjunction, the semantics stay deterministic, conflicts are authoring errors with clear remediation paths, and the spec does not need to specify reporting-time UX. Cross-context merging is out of scope for v1; a separate future OSLC-OP extension — perhaps formalizing `oslc:mergeShape` parallel to LQE's `merge:mergeShape` — would address it with semantics matched to its different consumer.

This extension specifies only the single-context conjunctive operations. Cross-context shape merging is called out as an open question for future OSLC-OP work.

### Forward compatibility

Clients that do not understand `oslc:superShape` ignore it — it's an extra triple on the shape node. The subshape they see contains only its own directly-declared properties, missing the inherited ones. This is the same forward-compatibility property as every other extension in this document. Servers MAY mitigate by serving a flattened shape representation by default for clients without an opt-in header.

### Relationship to `rdfs:subClassOf`

`rdfs:subClassOf` expresses class-hierarchy semantics in the **vocabulary**. `oslc:superShape` expresses constraint-inheritance in the **shape**. Under the conjunctive semantics specified above the two are not independent: if `ShapeA oslc:superShape ShapeB`, then an instance satisfying `ShapeA` also satisfies every constraint of `ShapeB` — i.e., that instance is a valid instance of whatever class `ShapeB` describes. This is IS-A at the shape level, and the corresponding vocabulary expression is `rdfs:subClassOf` on the described classes.

**Consistency recommendation.** When a subshape declares `oslc:superShape <SuperShape>` and both shapes declare `oslc:describes`, the subshape's described class SHOULD be related to the super shape's described class by `rdfs:subClassOf` (directly or transitively) in the vocabulary that defines them. Concretely, given:

```turtle
<SubShape>   a oslc:ResourceShape ; oslc:describes :Sub   ; oslc:superShape <SuperShape> .
<SuperShape> a oslc:ResourceShape ; oslc:describes :Super .
```

the vocabulary SHOULD include `:Sub rdfs:subClassOf :Super` (or a chain that reaches `:Super`). Two reasons:

1. **Reasoner consistency.** A reasoner over the vocabulary will conclude that a `:Sub` instance is a `:Super` instance only if `rdfs:subClassOf` is asserted. The shape-level conjunctive IS-A is invisible to a pure-vocabulary reasoner, so without the corresponding `rdfs:subClassOf`, the two layers contradict each other.
2. **Self-documentation.** A consumer reading the vocabulary alone (without the shapes) should see the same class hierarchy that the shapes imply. Authoring tools and aaki-define skills can carry both inheritance views in one mental model only if they agree.

**SHOULD, not MUST.** Two reasons not to make this a hard requirement:

1. **Cross-document authoring.** Vocabulary and shape documents are often separate (BMM today: `BMM.ttl` vs `BMM-Shapes.ttl`). Validating consistency at shape-parse time would couple shape parsing to vocabulary resolution, complicating implementations and producing parse failures whose root cause lies in a different document. Validators MAY check consistency when both documents are available; they MUST NOT block shape parsing when only the shapes document is in hand.
2. **Mixin shapes.** A super shape MAY omit `oslc:describes` to act as a pure constraint mixin — a named bundle of property constraints shared across many otherwise-unrelated shapes (e.g., a "metadata-fields-mixin" providing dublin core terms with no class-level claim). Subshapes that inherit from such a mixin have no `rdfs:subClassOf` obligation, because the mixin makes no class-level claim to be consistent with.

**Tooling guidance.** Validators and authoring skills SHOULD warn (not error) on missing or inconsistent `rdfs:subClassOf` declarations when both shapes declare `oslc:describes` and the vocabulary is available to the validator. ShapeChecker-style tools that have access to the vocabulary RDF are the natural place for this check.

### Open questions for OSLC-OP

1. **Flattened representation negotiation.** Should servers be required to advertise the flattened (conjoined) shape representation under a content-type or query parameter, so legacy clients that don't understand `oslc:superShape` see effective constraints without resolving the inheritance chain themselves?
2. **Per-constraint-type conjunction completeness.** Is the conjunction table above complete enough, or do specific OSLC profiles (RM, CM, QM, AM, AAKI/BMM) introduce constraint types — e.g., shape-specific or domain-specific predicates — that need their own conjunction rules?
3. **Cross-context shape merging.** Should a future OSLC-OP extension specify cross-context shape merging (multiple shapes from different ServiceProviders, project areas, or OSLC configurations constraining the same class)? IBM ELM's `merge:mergeShape` and the deterministic merged-URI convention documented in [jazz.net article 91481](https://jazz.net/library/article/91481) are precedents worth formalizing under the `oslc:` namespace. Such an extension would address federated reporting, whose conflict semantics (union with UI surfacing) differ from the validation semantics of `oslc:superShape` and therefore warrant a separate property.

4. **Base-shape hosting.** Should OSLC-OP commit to serving every domain's shapes at a stable, versioned URI under its namespace, as Core, AM and CM already do at `…/shapes/3.0`? Until RM, QM and Configuration Management do the same, a domain extension cannot name their base shapes in `oslc:superShape` and have the reference resolve.

How an `oslc:superShape` reference resolves is not an open question: linked-data discipline answers it, and the URI dereferences at the namespace authority that controls it. Whether that authority serves the document is open, and is question 4.

The current implementation takes the simplest answers to questions 1–3 (no special media-type negotiation, the conjunction table above as the v1 surface, cross-context merging out of scope) to keep the minimum viable extension small. These questions can be revisited during OSLC-OP review.
