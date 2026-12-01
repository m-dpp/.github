![mDPP](../banner.png)


# Molecular Digital Product Passport (mDPP)

This is a research project exploring **verifiable textile Digital Product Passports**, where the
fibre composition a manufacturer *declares* can be checked against what a laboratory
*molecularly analyses*. The gap between **declared** and **evidenced** composition is the
project's core contribution.

Developed at the Hogeschool van Amsterdam (Fashion Technology + Responsible AI Lab), with
HAN (molecular laboratory) and industry partners.

## The system in a nutshell

mDPP is built as **independent, composable services**, so that the molecular verification
layer can attach to *any* compliant DPP rather than being locked to one implementation.
Three of them are applications; two are shared infrastructure.

| Repository | Role |
|---|---|
| **[dpp-app](https://github.com/m-dpp/dpp-app)** | A **reference implementation** of a Digital Product Passport (textiles). Holds product identity and generic attributes. Deliberately agnostic of composition: it is *a* reference DPP used to demonstrate how the mDPP system can be integrated. |
| **[mdpp-app](https://github.com/m-dpp/m-dpp-app)** | The **molecular extension** — the project's actual contribution. Composition claims (declared vs. analysed), laboratory tests, the fibre taxonomy, and the declared-vs-evidenced comparison. Designed to extend any compliant DPP by referencing products via their GS1 identifier. |
| **[passport-app](https://github.com/m-dpp/passport-app)** | The **public viewer**. Resolves a scanned identifier, merges DPP + mDPP data and verified claims, and renders an audience-appropriate passport. |
| **[m-dpp-identity](https://github.com/m-dpp/m-dpp-identity)** | The **shared identity service**. Organisations, the people who act for them, the memberships linking the two, and the roles an organisation holds. Backend only: every service resolves each request's principal here, and its admin screens are shared components rendered by the applications. |
| **[m-dpp-common](https://github.com/m-dpp/m-dpp-common)** | The **shared library** — not an application. GS1 identifier validation, database plumbing, the access-control engine, the identity client, and the admin UI components (design system, attribute editor, organisation and user management) that every service renders identically. It imports no application and stays entity-agnostic. |

The separation is intentional: `dpp-app` stays generic, `mdpp-app` is the reusable molecular
layer, and `passport-app` is the audience-facing surface. A convenience *facade* (one call
that fans out to both services by namespace) is planned as a later stage.

Services share standards and the shared library, and otherwise **do not call one another at
runtime** — `mdpp-app` holds no client, URL or configuration naming `dpp-app`, which is what
lets it attach to a third party's passport. There is one deliberate exception: both
applications call `m-dpp-identity`. It is *infrastructure*, in the same category as the
database or an identity provider, and depending on it does not make either application depend
on the other.

### Why identity is a service of its own

It is the one thing every service needs and none of them owns. Each application used to keep
its own copy of the organisations and users, kept in step by hand. The same company existed
twice under two different internal identifiers; a person authorised in one service could be
silently anonymous in the other, and the symptom — a perfectly valid manufacturer finding that
declaring was refused — pointed at the wrong cause entirely.

Consolidating it gives **one organisation identifier, system-wide**: a membership grants access
in every service at once, an operator identifier on a product means the same thing as the one
on a laboratory test, and switching which organisation you act for switches it everywhere.

## How we model granularity

A textile passport must be expressible at several levels of specificity. We follow the
GS1 / ESPR identity ladder as a strict single-parent tree:

```
Model      — the design           (GS1 GMN, AI 8013)
  └ Variant   — a sellable SKU     (GTIN, AI 01)          model + colour + size
      └ Batch     — a production lot (GTIN + lot, AI 10)
          └ Item      — one physical garment (GTIN + serial, AI 21 = SGTIN)
```

Each level is identified the way GS1 and the ESPR prescribe:

- **Variant → GTIN.** The GTIN is the *Unique Product Identifier (UPI)*; a sellable trade
  item. Colour/size differences each get their own GTIN.
- **Batch → GTIN + lot (AI 10)** and **Item → GTIN + serial (AI 21)**. Batch and serial are
  *qualifiers of the GTIN*, not standalone identifiers; a lot number is only unique within
  its GTIN.
- **Economic operator → Party GLN (UOI, AI 417)** and **facility → Location GLN (UFI, AI 414)**
  — two distinct identifiers, kept as separate properties even though both are GLNs by format.

### Why an explicit four-level tree (and how it relates to the standards)

The ESPR (Art. 9(2)d) states a passport may be established at **model, batch, or item** level.
The **GS1-in-Europe** guidance (*GS1 Standards enabling the EU DPP*, v2.2) maps these to
GTIN / GTIN+lot / GTIN+serial and endorses expressing them as a **GS1 Digital Link** structured
path (`/01/{gtin}/10/{lot}/21/{serial}`).

The **CIRPASS-2 EU DPP Core Ontology** models granularity more loosely, at least at the time of writing: a single `Product`
class with a three-valued `granularity` tag (`model` / `batch` / `item`), and *no* dedicated
lot or serial properties. It deliberately defers the per-level identifier rules to the future
delegated acts and to implementers.

We model the ladder **explicitly** but store it as a **single `Product` entity**, whose level
is *derived from the GS1 identifier* rather than declared alongside it. A path containing
`/10/` is a batch; one containing `/21/` is an item; the structure of the identifier is what
makes it so.

This began as four distinct entities, one per level, and the collapse to one was a deliberate
correction. Keeping the level *derivable* retains the validation the four-entity design was
meant to buy — "a batch must have a lot" holds by construction, because a lot is what makes it
a batch — while removing four near-duplicate tables and the problems that came with them
(polymorphic references, access rules fragmented per level, and inheritance rules that stopped
applying when an attribute was inherited across a level boundary).

The result sits closer to CIRPASS-2 than our first design did, and goes one step further: a
stored `granularity` tag is redundant when the identifier already carries it, and a redundant
field is a field that can disagree with the truth. For interoperability each level still maps
onto the CIRPASS-2 `Product` + `granularity` representation at the serialization boundary,
reusing the standard's `GTIN` term and extending with `mdpp:` terms (`lot`, `serial`) only
where the core has genuine gaps.

Semantics are expressed in **JSON-LD** (anchored to schema.org + GS1 Web Vocabulary + the
CIRPASS-2 `eudpp` vocabulary), with an approach inspired by the **SHACL** shapes for validation, that is the direction the DPP
semantic community is converging on.

## The inheritance mechanism

Data in the tree resolves **upward**: an attribute not defined at a given level is inherited
from its parent. This follows the GS1 principle of **"inheritance preferred over duplication"**
(*GS1 Standards enabling the EU DPP*, §5.1) — everything true at the model level is true of its
variants, batches, and items, and need not be repeated.

Concretely:

- Each level stores **only its own attributes** (deltas) — never the inherited ones.
- Effective attributes are **resolved on read** by walking up the parent chain
  (Item → Batch → Variant → Model), **nearest-defined wins**.
- Resolution is **override-only**: the nearest level that defines an attribute supplies its
  value, full stop. We deliberately do **not** accumulate/merge values across levels. This is a
  simplification appropriate to the MVP. If additive data is genuinely needed, it is the
  responsibility of the data author to assert it at the right level. Accumulation may return
  later for specific cases such as lifecycle events.
- Two states are implemented: **value present** (use it) and **absent** (keep walking up). A
  third — **explicitly not-applicable**, blocking an inherited value from above — is designed
  but deliberately deferred: it requires storing a tombstone rather than simply omitting a key,
  and no demonstrator case has yet needed it.

Technically this is **not object-oriented class inheritance** — the four levels are not classes
extending one another. They are rows in a single table linked by a self-referencing parent, and
"inheritance" is a runtime walk up those links (a delegation, chain-of-responsibility pattern,
closer to how CSS resolves a property up the DOM than to `class B extends A`). The link is
*structural* — "part of" — and never a way to reuse attributes between unrelated products.

## Access control (roles & attribute-level visibility)

Not every actor should see, or edit every field of a passport. Access control operates in
**two layers**:

1. **Resource-level gate** — can a given role perform an operation (`list` / `read` /
   `create` / `update` / `delete`) on a resource type at all. Each service governs its own:
   `products` in the reference DPP; `declarations`, `tests` and `fibre_nodes` in the molecular
   extension; `organisations` and `subjects` in the identity service.
2. **Attribute-level filter** — within an allowed response, which individual `attrs` keys are
   readable or writable for that role. Unreadable keys are stripped from responses; a write
   naming a key the role may not write is **rejected**, never silently trimmed — returning
   success for a write that did not happen is worse than refusing it.

Roles extend the **JRC five-tier** model — `public`, `end_user_professional`, `recycler`
(end-of-life operator), `supply_chain_professional`, `authority` — with the two the domain
needs (`economic_operator`, `laboratory`) and one for administering the platform (`platform_admin`). This mirrors the
public-vs-restricted split the GS1-in-Europe guidance describes: product descriptions open to
all, commercially sensitive data restricted, and keeps roles as **configuration** — stored
records, addable at runtime — so they adapt as the EU access model (CEN/CENELEC JTC 24) is
finalised.

A role belongs to an **organisation**, not to a person: an organisation's nature *is* its roles,
so a laboratory is simply an organisation holding `laboratory`. A person may act for several
organisations and holds exactly one organisation's authority at a time; roles are never merged
across them, because a principal that existed in no organisation could write in one party's
name using a role it held only in another.

Permissions are managed through a shared **admin interface** (a role × operation matrix, and a
per-attribute read/write matrix), with attribute keys discovered dynamically from the data.

> **Development notes.** Authentication is not yet real: the subject is read from a request
> header rather than a validated token, and replacing that is a single dependency in each
> service. What it resolves *to* is already the production path — subject, membership,
> organisation, roles — and an unauthenticated request resolves to `public`, **never** to a
> privileged default. Signing in and the permission model are therefore honest today; only the
> proof of identity is stubbed (see roadmap).

## Standards & documents this design draws on

- **ESPR** — Regulation (EU) 2024/1781 (esp. Art. 9(2)d on granularity).
- **EU 1007/2011** — Textile Labelling Regulation (legal fibre names).
- **GS1 in Europe** — *GS1 Standards enabling the EU digital product passport*, v2.2 (UPI/UOI/UFI,
  Digital Link, inheritance-over-duplication).
- **CIRPASS-2** — EU DPP Core Ontology (`w3id.org/eudpp`), Product & DPP module.
- **AAS/RDF Interoperability Approaches for DPP** — cross-project white paper (SHACL/JSON-LD
  direction of the community).

## Status & roadmap

Research prototype in active development toward an MVP demonstrator. Interfaces and schemas are
evolving and not yet stable.

**Implemented:**

- the **reference DPP** identity ladder (model → variant → batch → item) with attribute
  inheritance, product ownership and transfer;
- the **molecular extension** — versioned composition declarations, laboratory tests with
  pull-via-ticket result ingestion, the fibre taxonomy, and the **declared-vs-evidenced
  comparison** that is the project's contribution: per declared fibre, the legal fibre name,
  how specifically the analysis resolved it, and the quantity gap against a tolerance
  inherited through the taxonomy;
- the **shared identity service** — organisations, people, memberships and roles in one place,
  with an audit trail of who was granted what;
- **role-based access control** at both levels, with admin interfaces for all of it.

**Next steps:**

- **Laboratory integration** — connect the molecular extension to the API HAN developed, to
  retrieve real test results and query references, and to commission tests online once the
  data is available. A simulated laboratory exercises the full flow in the meantime.
- **Authentication** — sign-in through OpenID Connect (Keycloak; aligned with the OAuth2/OIDC
  foundation the EU Digital Identity framework builds on) is implemented on the development
  branch: the access token is the only identity source and the development identity header is
  gone. What remains is bringing it to the pilot server, where it is not deployed yet.
- **Certified claims** — signing laboratory and manufacturer claims as verifiable credentials
  (integrity + non-repudiation), with hash-anchoring as an optional trust layer. The identity
  service already stores each organisation's public keys, rotated rather than replaced so that
  a signature stays verifiable after the key that made it is retired.
- **The public viewer** — `passport-app`: scan an identifier, merge the passport with its
  molecular evidence, and render it for the audience reading it. The management interfaces for
  manufacturers, laboratories and administrators are in place; the audience-facing surface is
  the remaining one.
