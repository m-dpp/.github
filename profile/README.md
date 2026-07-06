![mDPP](img/header-image.png)


# Molecular Digital Product Passport (mDPP)

This is a research project exploring **verifiable textile Digital Product Passports**, where the
fibre composition a manufacturer *declares* can be checked against what a laboratory
*molecularly analyses*. The gap between **declared** and **evidenced** composition is the
project's core contribution.

Developed at the Hogeschool van Amsterdam (Fashion Technology + Responsible AI Lab), with
HAN (molecular laboratory) and industry partners.

## The system in a nutshell

mDPP is built as **three independent, composable services**, so that the molecular
verification layer can attach to *any* compliant DPP rather than being locked to one
implementation:

| Repository | Role | |
|---|---|---|
| **[dpp-app](#)** | A **reference implementation** of a Digital Product Passport (textiles). Holds product identity and generic attributes. Deliberately agnostic of composition: it is *a* worked DPP for the extension to attach to, **not** a canonical "core". | [*(link)*](https://github.com/m-dpp/dpp-app) |
| **[mdpp-app](#)** | The **molecular extension** — the project's actual contribution. Composition claims (declared vs. analysed), laboratory tests, the fibre taxonomy, and the declared-vs-evidenced comparison. Designed to extend any compliant DPP by referencing products via their GS1 identifier. | [*(link)*](https://github.com/m-dpp/m-dpp-app) |
| **[passport-app](#)** | The **public viewer**. Resolves a scanned identifier, merges DPP + mDPP data and verified claims, and renders an audience-appropriate passport. | [*(link)*](https://github.com/m-dpp/passport-app) |

The separation is intentional: `dpp-app` stays generic, `mdpp-app` is the reusable
molecular layer, and `passport-app` is the audience-facing surface. A convenience *facade*
(one call that fans out to both services by namespace) is planned as a later, additive layer
— the services never depend on each other directly.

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

- **Variant → GTIN.** The GTIN is the *Unique Product Identifier (UPI)* — a sellable trade
  item. Colour/size differences each get their own GTIN.
- **Batch → GTIN + lot (AI 10)** and **Item → GTIN + serial (AI 21)**. Batch and serial are
  *qualifiers of the GTIN*, not standalone identifiers — a lot number is only unique within
  its GTIN.
- **Economic operator → Party GLN (UOI, AI 417)** and **facility → Location GLN (UFI, AI 414)**
  — two distinct identifiers, kept as separate properties even though both are GLNs by format.

### Why an explicit four-level tree (and how it relates to the standards)

The ESPR (Art. 9(2)d) states a passport may be established at **model, batch, or item** level.
The **GS1-in-Europe** guidance (*GS1 Standards enabling the EU DPP*, v2.2) maps these to
GTIN / GTIN+lot / GTIN+serial and endorses expressing them as a **GS1 Digital Link** structured
path (`/01/{gtin}/10/{lot}/21/{serial}`).

The **CIRPASS-2 EU DPP Core Ontology** models granularity more loosely: a single `Product`
class with a three-valued `granularity` tag (`model` / `batch` / `item`), and *no* dedicated
lot or serial properties. It deliberately defers the per-level identifier rules to the future
delegated acts and to implementers.

We take the **more explicit path**: four distinct entities, each with its *required* identifier
and its own attributes. This is a conscious implementation-layer specialisation of the space
the core ontology leaves open: it lets us validate ("a batch must have a lot", "an item must
have a serial") rather than merely declare a level. For interoperability, each of our levels
maps onto the CIRPASS-2 `Product` + `granularity` representation at the serialization boundary,
reusing the standard's `GTIN` term and extending with `mdpp:` terms (`lot`, `serial`, the four
classes) only where the core has genuine gaps.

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
- A three-state model is retained: **value present** (use it) / **absent** (keep walking up) /
  **explicitly not-applicable** (stop, no value: blocks an inherited value from above).

Technically this is **not object-oriented class inheritance** — Model/Variant/Batch/Item are
not classes extending one another. They are row-level instances linked by foreign keys, and
"inheritance" is a runtime walk up those links (a delegation, chain-of-responsibility pattern,
closer to how CSS resolves a property up the DOM than to `class B extends A`).

## Access control (roles & attribute-level visibility)

Not every actor should see, or edit every field of a passport. Access control operates in
**two layers**:

1. **Resource-level gate** — can a given role perform an operation (`list` / `read` /
   `create` / `update` / `delete`) on a resource type (`models`, `variants`, `batches`,
   `items`, `operators`) at all.
2. **Attribute-level filter** — within an allowed response, which individual `attrs` keys are
   readable or writable for that role. Unreadable keys are stripped from responses; unwritable
   keys are stripped from write payloads before persistence.

Roles follow the **JRC five-tier** model: `public`, `end_user_professional`, `recycler`
(end-of-life operator), `supply_chain_professional`, and `authority`. This mirrors the
public-vs-restricted split the GS1-in-Europe guidance describes: product descriptions open to
all, commercially sensitive data restricted, and keeps roles as **configuration**, so they
adapt as the EU access model (CEN/CENELEC JTC 24) is finalised.

Permissions are managed through an **admin dashboard** (a role × operation matrix, and a
per-attribute read/write matrix), with attribute keys discovered dynamically from the data.

> **Development notes.** The current build uses a *default-allow* policy and a stubbed
> authenticator (role read from a request header, defaulting to a privileged role when absent).
> These are deliberate conveniences for the prototype phase, production will move to
> *default-deny* and real authentication (see roadmap).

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

**Implemented:** the reference DPP identity tree (Model → Variant → Batch → Item) with
inheritance, and role-based access control (resource-level + attribute-level).

**Next steps:**

- **mDPP** — the molecular extension: composition claims (declared vs. analysed), the fibre
  taxonomy, laboratory tests, and the declared-vs-evidenced comparison. It includes the integration with the API HAN developed, aiming at get test results, querying references, and conduct an online tests when data is available.
- **Authentication** — replace the development auth stub with real OIDC / JWT-based
  authentication (aligned with the OAuth2/OIDC foundation the EU Digital Identity framework
  builds on), and move access control to a default-deny posture.
- **Certified claims** — signing laboratory and manufacturer claims as verifiable credentials
  (integrity + non-repudiation), with hash-anchoring as an optional trust layer.
- **User interface** — data-entry and management UIs for manufacturers and recyclers, and the
  public passport viewer.
