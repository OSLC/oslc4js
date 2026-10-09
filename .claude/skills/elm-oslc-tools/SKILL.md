---
name: elm-oslc-tools
description: Use when driving IBM ELM (DOORS Next, ETM, EWM) over OSLC — through oslc-mcp-server's MCP tools, oslc-client, or plain HTTP. Covers what ELM actually does rather than what it advertises: the failures that return 200, the four different causes behind 403, licences that are invisible to discovery, per-capability query support, and the verification habits that stop a client defect being reported as a product defect.
---

# Driving IBM ELM over OSLC

ELM is a conformant OSLC provider that varies more than its advertisements admit. Most of what costs
time here **fails silently** — a filter accepted and discarded, a property accepted and dropped, a
populated project area read as empty. You will not get an error. You will get a wrong answer, and if
you report it without checking, you will report it confidently.

Measured against **ELM 7.1 SR1** in August 2026. The evidence for every claim is in
[`oslc-mcp-server/docs/elm-compatibility.md`][elm], as numbered quirks; this is the operating guidance
distilled from it. **Where the two disagree, that document wins** — it carries the transcripts.

> **Canonical copy:** `oslc4js/.claude/skills/elm-oslc-tools/`. A copy lives in
> `genoslc-aspice-server/.claude/skills/` because that is where the AAKI example content is created.
> **Edit the canonical one and re-copy.** An edit made only in the copy is lost at the next sync.

---

## The three rules that prevent most wrong answers

**1. A `2xx` is not evidence that anything happened.** ELM will accept a query parameter and ignore
it, accept a property and discard it, and answer `200` to both. Every claim you make about what a
server did needs an observation that proves the effect — not the status code.

**2. Read the whole error body, always.** A `403` from ELM has meant, in one session: a save
precondition, a missing CSRF token, a genuine permission denial, and an unassigned licence. The status
distinguishes none of them; the body names each one exactly.

**3. When your client and the server disagree, suspect your client first.** Every "ELM cannot do X"
recorded in this workspace has so far turned out to be ours: a stale service-provider URI, an
undeclared prefix, an empty POST body, a membership predicate we did not read, a partition judged
against a paged baseline. Verify a negative before reporting it — against the vendor's own
documentation if nothing else.

---

## Discovery

**Always send `OSLC-Core-Version: 2.0`.** There is no `3.0` value; OSLC Core 3.0 retains `2.0`.
Sending `3.0` makes EWM return a legacy CM service description that parses cleanly into a graph with
no `oslc:service` — **zero factories, zero tools, and no error.** It looks exactly like an application
with no capabilities. DOORS Next returns identical documents either way, which is what makes it hard
to spot. *(quirk 1)*

**Scope to named service providers; do not walk the catalog.** Each catalog on a real deployment
listed **306** service providers, one per project area, each with its own shapes to fetch. Name the
few project areas you use. *(quirk 3)*

**The catalog predicate differs per application** — `oslc_rm:rmServiceProviders`,
`oslc_qm:qmServiceProviders`, `oslc_cm:cmServiceProviders`, and the OSLC 3.0 `ns/<domain>#` forms.
Select by domain predicate, never by taking the first catalog found: ETM's `rootservices` advertises
four. Never match `oslc_config:cmServiceProviders` — that is *configuration* management, a different
catalog that a server may advertise alongside. *(quirk 2)*

**A stale service-provider URI presents as an absent capability, not an error.** Discovery fetches,
parses, finds nothing and reports zero — which reads exactly like a server that cannot be queried.
Any configuration naming project areas by id is one rebuild away from this. ETM's fifteen query
capabilities were nearly published as zero for this reason. *(quirk 6)*

**When a tool is missing or points somewhere odd, call `describe_discovery`.** It makes no requests
and reports the catalog and how it was resolved, every factory and query capability, every generated
tool name mapped to the URL it will hit, and **every shape that failed to fetch** — that last list is
usually where a missing tool is explained, because a `create_<type>` tool is only generated when its
shape is present.

**Not every missing tool is a defect.** DOORS Next generates only `create_requirement` and
`create_collection` from twelve factories; the other ten are administrative — ReqIF, attribute and
link-type definitions, type-system copy — and create no shaped OSLC resource. Likewise seven of its
eight *query* capabilities are metadata, and a `403` from those is not a query defect. *(quirk 15)*

---

## Querying

**Declare every prefix you use, on every request.** DOORS Next predefines **nothing** — not even
`dcterms` — and answers `400 … Undefined namespace prefix: dcterms`. `query_resources` now derives and
sends `oslc.prefix` automatically for well-known vocabularies; if you are issuing HTTP yourself, do it
by hand. *(quirk 15)*

**Do not assume the membership predicate.** ETM links query results by a per-type domain predicate —
`oslc_qm:testCase`, `oslc_qm:testExecutionRecord`, fifteen of them — and publishes **no `rdfs:member`
and no `ldp:contains` at all.** A Test Case query answering `200` with `oslc:totalCount 30` reads as
**zero members** to a client that only looks for the standard predicates. Its `oslc:ResponseInfo` also
hangs off a *paged URI of its own*, not the query base. `query_resources` reads membership
structurally; raw HTTP callers must too. *(quirk 13)*

**Append with `&` when the query base already has a `?`.** DOORS Next advertises bases like
`…/query?componentURI=…`. Two `?` produces a URL the server **accepts and silently mishandles**.
*(quirk 7)*

**POST-query varies by application, and an empty POST body proves nothing.** ETM and DOORS Next accept
form-encoded POST; EWM refuses with `415`. But ETM answers `415` and DNG `403` to a POST with *no
parameters*, so a method test using an empty body reports POST-query unsupported on servers that
support it. Conversely an **unparameterised** query must go as GET everywhere — there is nothing to
put in the body. *(quirk 16)*

**Ask about query features per capability, not per product.** `oslc.orderBy` is honoured by two ETM
capabilities, **ignored** by six, and refused by two — within the same application. `oslc.searchTerms`
is unsupported wherever it could be measured. Paging may return a server-configured page size while
disregarding `oslc.pageSize`: that is `ignored`, not broken, and every member is still reachable via
`oslc:nextPage`. *(quirks 11, 19)*

**Never trust a filter's status code.** Establish an unfiltered baseline count, issue a filter that
cannot match, and compare. Equal counts mean the filter did not take effect — and the check does not
depend on knowing why, which is exactly why it is worth doing.

**EWM types work items with `dcterms:type`, not `rdf:type`.** Every work item is
`rdf:type oslc_cm:ChangeRequest` and nothing narrower; Defect, Story, Task live in `dcterms:type` as a
**literal**. So `oslc.where=rdf:type=oslc_cm:Defect` matches nothing and returns `200` with an empty
result. Filter on `dcterms:type="Defect"`. This is OSLC 1.0 modelling retained for compatibility, not
a bug — check the 1.0 specifications before treating an ELM oddity as a fault. *(quirk 10)*

---

## Creating, updating, deleting

All three applications support the full cycle. The obstacles are not in the protocol.

**Settle licences and permissions before you start.** They are **invisible to discovery**: every
factory advertises, every shape fetches, every `create_*` tool generates, and the POST still fails.
Read access and write access are licensed separately.

| Symptom | Cause | Fix |
|---|---|---|
| `403` + `CRJAZ1848E … must have one of the following licenses` | Licence not assigned | An administrator assigns one of the named licences |
| `403` + `CRJAZ6053E … you need these permissions` | Role lacks the operation | An administrator grants it in the project area |
| `403` + `… add a new HTTP header with the name 'X-Jazz-CSRF-Prevent'` | CSRF token required | Send the header, below |
| `403` + `Preconditions have not been met: The 'X' attribute needs to be set` | A required property is missing | The shape declares it |

**Send `X-Jazz-CSRF-Prevent` on every mutation.** Its value is the current `JSESSIONID`. Jazz requires
it **per operation, not per application** — EWM accepted a `POST` to a creation factory without it and
refused the `DELETE` of the resource it had just created. Do not infer from a successful create that
you can skip it. It is a credential: keep it out of logs and transcripts. *(quirk 17)*

**The CSRF refusal masks the real one.** EWM delete answers `403`-CSRF first; only once the header is
supplied does it reveal `403`-permissions. A client that stops at the first `403` concludes the wrong
thing. *(quirk 17)*

**Read the error under both vocabularies.** ETM and EWM report under `oslc:message`. DOORS Next
reports under **`err:detailedMessage`** and emits no `oslc:message` at all — a client reading only the
standard one sees a `403` with an empty body and has nothing to report. *(quirk 17)*

**EWM requires `filedAgainst` on most work-item types.** `Task` is the only one creatable from shape
knowledge alone. Its thirteen allowed categories include **`Unassigned`**, which is EWM's own
advertised `oslc:defaultValue` and is **rejected on save with the same 403 as sending nothing**. Never
take the first allowed value blindly, and never take the advertised default. *(quirk 12)*

**Allowed values may live in another document.** EWM's Defect shape carries
`oslc:allowedValues rdf:resource="…/property/category/allowedValues"` and not one inline
`oslc:allowedValue`. A client that does not dereference it sees an empty list for a property that is
`Exactly-one`, skips it, and gets a precondition failure it cannot explain. *(quirk 17)*

**`oslc:readOnly` is a hint, not a rule — it is unreliable in both directions.** On one EWM work-item
shape, `oslc_cm:status` is declared `readOnly true` and a write is accepted then **discarded**, while
`oslc_cm:relatedArchitectureElement` is declared `readOnly true` and a write is accepted and
**applied**. Both answer `200`. Honouring it loses a link that would have written; ignoring it loses a
state that would not. **Only the read-back settles it.** *(quirks 18, 20)*

**To change a work-item state, name the transition — not the state.**

```
PUT <workItemURI>?_action=<workflowActionId>      # body: the resource's own representation, unchanged
```

Writing `oslc_cm:status` cannot work because a state is a *destination*, and the workflow decides
which are reachable from where; `?_action=` names an edge in the state machine. EWM does not check
that the item's properties suit the new state — that is the caller's judgement, as in the UI.

Discover the ids rather than hard-coding them: the shape's `rtc_cm:state` → `oslc:allowedValues` URIs
carry the workflow id in their path, then
`GET …/oslc/workflows/{projectArea}/actions/{workflowId}`. Task closes with `complete`, Defect with
`resolve`, Capability with `accept` — and Capability needs **eight** transitions from `Draft`.

**An unavailable transition answers `200` and does nothing**, so a close-everything loop can report
success while changing nothing — verify that the transition took. **Do not verify on
`oslc_cm:closed`.** It reads `"0"` on work items that are demonstrably closed: Task 583 is
`state.done` with a `closeDate` and a `resolvedBy` and still reports `closed: "0"`, as does a Done
defect, and the whole `approved`/`reviewed`/`verified`/`fixed` family reads `"0"` alongside it.

Verify on **`rtc_cm:state`**, corroborated by `oslc_cm:closeDate` and `oslc_cm:resolvedBy`. `state`
is workflow-specific — closure reads `Done` for Task and Defect, `Accepted` for Capability, which has
no `Done` state — so map each workflow's closed state once rather than trusting the boolean. A
workflow-specific value that is correct beats a uniform one that is not. *(quirks 22, 62)*

**This failure runs in the dangerous direction**: it reports work as not done when it is, so an
assistant gating on it declines authorised work and looks careful while doing so. It cost an AAKI
beat a properly approved write until the assistant noticed and read `state` instead.

**The same trap on the ETM side runs the other way, and that direction is worse.** A TestResult's
`isCurrent` reads `"0"` on the very result its own TestExecutionRecord names as
`oslc_qm:currentTestResult`. Read currency from the **TER**, never from the result. And note what
establishes "never passed": `rqm_qm:lastPassedTestResult` is simply **absent** from the TER, so it is
the missing property rather than any boolean that tells you a test case has never gone green. This
one reports a live failure as superseded — the comfortable reading — so it will not feel like an
error. *(quirk 63)*

This is **not** OSLC Actions: EWM advertises no `oslc:action` or `oslc:binding` on the resource or the
service provider.

**Watch the crossed titles.** `oslc_cm:status` is titled **"State"**; `rtc_cm:state` is titled
**"Status"**. Match on `oslc:propertyDefinition`, never on `dcterms:title`. There is no
`oslc_cm:state`. *(quirk 18)*

**Two tools are called `update_resource` and they have opposite semantics. Read the schema.** The
ELM one takes `{uri, properties}` and *merges* — "provided properties replace existing values;
omitted properties are unchanged". The genOSLC one takes a Turtle `body` and *replaces the whole
graph* — "properties you omit are removed". Assuming the replace semantics on the merge tool leads to
declining a safe edit; assuming the merge semantics on the replace tool destroys data. Neither
mistake announces itself.

Underneath, `oslc-client` reads a resource into an rdflib store on `OSLCResource`; edits add
assertions to that store and `putResource` serialises the whole of it. **Nothing is lost by a PUT
built that way** — the flattened key/value projection a tool shows you is a display, not the graph.
Do not reason about what a write will preserve from what a read prints.

**Read back after create, and compare in one direction only.** A server legitimately adds properties
of its own — `oslc:serviceProvider`, `oslc:instanceShape`, `dcterms:created` — so the read-back graph
is a *superset* of what you sent. Report a property you sent that did not come back; never report one
that came back and you did not send. Set equality turns every conformant annotation into a finding.

**The one exception: a property the server added that changes the link graph.** An EWM description is
**link-bearing** — bare URLs in prose are harvested into
`com.ibm.team.workitem.linktype.textualReference.textuallyReferenced`, a property you never sent.
Writing a namespace out in full to document which vocabulary a predicate belongs to produced a
work-item link pointing at a namespace document. Name vocabularies **without the scheme** in anything
EWM will store, and read back the link graph rather than only the fields you set. `dcterms:created` is
bookkeeping; an edge is a change downstream traversals will find. *(quirk 64)*

**Descriptions are stored verbatim, so pre-escaped markup stays escaped.** `&lt;br/&gt;` renders as
literal `&lt;br/&gt;`, not a line break. Send raw `<br/>` — EWM's own UI-authored descriptions carry
raw tags and a trailing `<!-- generated-from-rich-text-model-7.2-->` comment. *(quirk 64)*

**Delete responses differ in every detail** — EWM `204`, DOORS Next and ETM `200`; then `404` from EWM
and ETM, `410 Gone` from DOORS Next. All defensible, none predictable. **Treat any 2xx as success and
either 404 or 410 as gone.** *(quirk 17)*

**`dcterms:identifier` is ignored on create**, correctly — OSLC Core makes it server-assigned.

---

## Configuration context

**Settled, and it is the bad answer: a request with no `Configuration-Context` does not fail.** It is
answered against a configuration the server chooses, and nothing in the response names it. So a query
that is reporting about the wrong stream is indistinguishable from one reporting about the right one.
**Always send the context** on a configuration-enabled project area — `set_configuration_context` with
`allServers: true` for a global configuration, so every application resolves against the same thing
rather than each picking its own. *(quirk 49)*

**Scope a configuration server to the ServiceProvider, not to the area.** A CDCM configuration area
has two URIs that both resolve and both return its title:

```
.../cdcm/{space}/oslc/areas/{areaId}/service-provider     <- the ServiceProvider. Use this
.../cdcm/{space}/oslc/areas/{areaId}                      <- the details resource. The UI shows this
```

Scoped to the bare one, discovery reports `1/1 providers` with the correct title and **zero
capabilities**, and `list_configurations` says *"advertises a configuration catalog but no service
providers were discovered"* — which reads as a CDCM with no configurations rather than a missing path
segment. The catalog at `.../oslc_config/catalog` lists the correct, suffixed form for every area.
*(quirk 48)*

**Zero capabilities on a provider whose `oslc:service` is a blank node means unmeasured, not zero.**
Fixing the URI is necessary and not sufficient — the client does not walk into the blank node. The LDP
containers are reachable by `get_resource` regardless: component → `configurations` → configuration →
`contribution` / `baselines`. Note `.../areas/{areaId}/components` is a `404`, and **dereference each
`oslc_config:contribution`** rather than reading its title from the parent: the titles are whatever
the person who added the contribution typed, and one observed had its own URI as its title.

**Verify a configuration claim by comparing member sets, not counts.** Two configurations of the same
project hold the same *number* of resources by construction — that is what a branch is — so a
count-only comparison reports "identical" for populations that share not one URI. And remember what
is not versioned: **EWM work items are not configuration-managed**, so a stable work-item count across
a context change proves nothing at all.

**ELM's own `/gc` surface is a separate matter and still awkward:** `/gc/oslc/configurations` is `404`
on a server whose `/gc` is up, `/rm/oslc_config/components` returns something other than what its path
suggests, and `configurationQuery` rejects an `oslc.where` on `dcterms:title`. There, the web
component picker remains the practical route to a stream URI. *(quirk 5)*

---

## Rhapsody SE: the configuration context already tells you the branch

**Never take an RSE project or branch id from an environment variable or a script's default.**
Both are inside the configuration context you are already sending, and a second copy is a second
thing to get wrong — a staging script left on its default branch writes to the original model
rather than the run's.

The RSE configuration context has exactly one shape:

```
https://<host>/api/oslc_config/{projectId}/stream/{branchId}
```

So `get_configuration_context` on `rse` yields both ids by splitting the URI, and the SysML v2
routes take them directly:

```
GET  /api/projects/{projectId}/branches/{branchId}        the branch, and its head commit
GET  /api/projects/{projectId}/commits/{c}/changes        one record per changed element
POST /api/projects/{projectId}/commits?branchId={branchId}   authoring
```

**The OSLC stream and the SysML v2 branch are the same thing.** The OSLC AM resources you read and
the commits you write are two APIs over one model, so a read under the configuration context and a
write to the branch its URI names land in the same place. When a script takes `RSE_PROJECT` or
`RSE_BRANCH`, pass the values derived here rather than letting its default stand.

**Content needs the commit route.** OSLC AM exposes no `dcterms:description` on the RSE shapes, so
documentation text cannot be written through `update_resource` at all, and an element created over
OSLC AM produces no commit. `POST /commits` creates, updates and deletes any metaclass and produces
real version history. See `oslc-mcp-server/docs/elm-compatibility.md`, quirks 23–47.

### Authoring: two commits, and send only what you are setting

**The failure that costs a beat is sending back what you read.** A `GET` returns an element's
derived properties — `isComposite`, `isDerived`, `isEnd`, `isOrdered`, `isPortion`, `isUnique`,
`isVariation`, `direction`, `portionKind`, `aliasIds` — and on a commit **derived properties are
rejected, not ignored**. One of them fails the whole commit with

```
500  error when merging commits - Variable "$input" got invalid value { … }
```

which names the value and not the field, so it reads as *the server is broken*. An update payload
carries `@type`, `@id`, the declared names, and **only the properties being changed**. Nothing else.

**Commit 1 — create, with no `identity` on any entry.** Batch the whole subgraph: the element, its
`Documentation`, and the `OwningMembership` that will join them all go in one `change` array.

```json
{ "@type": "Commit", "description": "…",
  "change": [
    { "@type": "DataVersion", "payload": { "@type": "PartUsage",
        "declaredName": "Ambient illumination estimator", "declaredShortName": "UNIT-SF-ILLUM" } },
    { "@type": "DataVersion", "payload": { "@type": "Documentation", "body": "…" } },
    { "@type": "DataVersion", "payload": { "@type": "OwningMembership", "visibility": "public" } }
  ] }
```

**Read the new head's elements once** to learn the assigned ids — they are not in the response.

**Commit 2 — wire, with `identity` and a minimal payload on each entry.**

```json
{ "@type": "Commit", "description": "…",
  "change": [
    { "@type": "DataVersion", "identity": { "@id": "<membership>" },
      "payload": { "@type": "OwningMembership", "@id": "<membership>", "visibility": "public",
                   "owningRelatedElement": { "@id": "<element>" },
                   "ownedRelatedElement": [ { "@id": "<documentation>" } ] } },
    { "@type": "DataVersion", "identity": { "@id": "<element>" },
      "payload": { "@type": "PartUsage", "@id": "<element>",
                   "declaredName": "…", "declaredShortName": "…",
                   "ownedRelationship": [ { "@id": "<membership>" } ] } }
  ] }
```

**Three directions are required, not two.** Measured against 256 native elements on 2026-10-09:

| | `owningRelationship` |
|---|---|
| an owned **Element** — `PartUsage`, `Documentation`, `InterfaceDefinition`, `OSLCLink`, … | **always set**, pointing at the membership that owns it (Documentation 22/22, PartUsage 10/10) |
| a **Relationship** — `OwningMembership`, `FeatureMembership`, `FeatureTyping`, … | **never set**. It is owned through its own `owningRelatedElement` |
| a **root-level** Element — a top-level `Package`, an unnested `PartDefinition` | not set; it has no owner |

So wiring an owned element takes **all three**: the membership's two ends, the element's forward
`ownedRelationship`, **and the element's `owningRelationship` back at the membership**. It is a
stored property, not derived — setting it is accepted and reads back.

Set only the first two and the result reads back perfectly over the API and is **invisible in the
UI**, because the UI trusts the forward list. Omit the third and the element also differs from
every natively created one, which is the harder failure to see.

**An update MERGES; it does not replace.** A payload carrying only `@type`, `@id` and the one
property being changed leaves `declaredName`, `body` and everything else intact — verified. So a
read-before-write is never needed, and combined with the rule above the whole discipline is: **send
exactly what you are changing, and nothing else.** Sending more is not merely wasteful, it is how
a derived property gets into the payload and fails the commit.

**The containment shape RSE itself builds**, which is what to reproduce:

```
Element.ownedRelationship ──> OwningMembership (visibility: "public")
                                ├─ owningRelatedElement ──> Element
                                └─ ownedRelatedElement  ──> Documentation { body }
```

No `Annotation`. `Documentation.annotatedElement` is derived and cannot be written at all.

**Three more rejections worth knowing before they happen:** `previousCommit` and `owningProject` are
refused in the commit body — use `?branchId=` — and on an update the element id is taken from
`payload.@id`, not from `identity.@id`, though both are validated. Full detail and the measurements
behind all of this: `oslc-mcp-server/docs/elm-compatibility.md`, quirks 28–31.

**`update_resource` round-trips the whole resource.** It GETs the resource with its ETag, replaces
only the predicates you name, and PUTs the entire graph back — it does not send your properties
alone, and it does not filter to the shape. So the failure mode to expect is a property the server
returns on GET and rejects on PUT. Change one predicate at a time and read the graph back.


## Verifying, and reporting what you find

**Separate what a specification permits from what a product got wrong.** OSLC is written with many
MAYs; a server that implements none of `oslc.orderBy`, `oslc.searchTerms` or POST-query is **still
conformant**. Reporting a conformant absence as a defect wastes everyone's time and damages the
credibility of the reports that are defects. What is legitimately wrong in that case is that a client
had to discover it by experiment.

Two constructs are **not in the OSLC query syntax** and a server is entirely correct to reject them:
**disjunction** (`a="x" or b="y"`) and **wildcard** (`a="Prob*"`). Where they work, they are vendor
extensions worth knowing about and deciding deliberately whether to depend on. EWM supports wildcard.

**Distinguish "could not measure" from "does not work."** If your ground truth cannot tell two
outcomes apart — every sampled resource shares the value, too few resources to page, no term unique to
one — the answer is **inconclusive**, and it must never be reported as either a pass or a failure.
Say what a conclusive result would have looked like, so someone can check it another way.

**Keep the request that produced every claim.** A finding without its exchange is unfalsifiable, and
transcripts are what make a vendor report credible rather than an assertion. Redact `Authorization`,
`Cookie` and `X-Jazz-CSRF-Prevent` — transcripts get pasted into issues.

**Before reporting a negative, check it three ways:** that your request was well-formed (prefixes
declared, `&` not `?`, non-empty POST body), that you read the response correctly (both error
vocabularies, membership predicates, paging), and that the vendor's own documentation does not
describe the feature as present.

---

## References

- [`oslc-mcp-server/docs/elm-compatibility.md`][elm] — the evidence, as numbered quirks
- [OSLC Query 3.0](https://docs.oasis-open-projects.org/oslc-op/query/v3.0/os/oslc-query.html) —
  `QUERY-13` requires `rdfs:member` absent a declared query shape (quirk 13)
- [IBM's own ELM Python client](https://github.com/IBM/ELM-Python-Client/blob/master/elmclient/examples/OSLCQUERY.md)
  — worth checking a negative against

[elm]: ../../../oslc-mcp-server/docs/elm-compatibility.md
