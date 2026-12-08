# Access grant findings from the ITServiceDesk SHIPS release

Packaging the IT Service Desk example as a SHIPS release (`ships-package-library`, `packages/ITServiceDesk`) surfaced permission problems in what the Teradata binding renders and in the standards behind it. Each finding below names the standard that needs to change. The package works around them; the standards and bindings do not yet.

The house rule the release applied: **grants are made at container level only. Object-level grants are not acceptable.** SHIPS inspect enforces this as `object_level_grant`, and the rendered build raised 38 of them.

---

## Summary

| # | Finding | Standard to change |
|---|---|---|
| 1 | The standards do not decide container-level against object-level grants | `object-placement.md` §7, `access-layer.md` §5 |
| 2 | Agent write-back is granted per module, which forces object grants or over-grants | `access-layer.md` §3, §4, §5; `memory.md`; `observability.md` |
| 3 | §3.1 lists design decisions among what agents append | `access-layer.md` §3.1 |
| 4 | Consumers are granted module views that the access container already exposes | `access-layer.md` §1, §5 (binding) |
| 5 | Consumer views placed outside the access container | `observability.md` §5, `object-placement.md` |
| 6 | Procedures granted one by one | `access-layer.md` §5, `search.md` |
| 7 | Runtime Memory is readable across identities | `access-layer.md` §5.1 |
| 8 | Containers are created with no parent | `ORGANISATION_PROFILE.md`, `object-placement.md` |

---

## 1. Container-level grants are not mandated

`object-placement.md` §7 asks a placement implementation to say "container-level vs object-level and which is preferred", which leaves the choice open. `access-layer.md` §1 says consumers are granted "the container(s)", but the grant matrix (§5) is phrased per module, and the binding fills the gap with object grants.

**Change:** state as a standard rule that every grant to an access tier is made on a container, and that object-level grants to a tier are prohibited. Implied grants (Phase 1.5a) are already container-level and stay so. A requirement that can only be met with an object grant is a placement defect: fix the placement so the objects share a container.

## 2. Write-back per module cannot be granted at container level

The grant matrix gives `ROLE_AGENT` "Memory: write-back" and "Observability: write-back". The writable entities share their containers with entities agents must not change:

| Container | Agents must write | Agents must not write |
|---|---|---|
| Memory | `AgentSession`, `AgentInteraction`, `LearnedStrategy`, `UserPreference`, `DiscoveredPattern` | `DesignDecision`, `BusinessGlossary`, `QueryCookbook`, `ModuleRegistry`, `ChangeLog`, `ImplementationNote` (versioned, `INV-MEMORY-005`) |
| Observability | `AgentOutcome` | `DataQualityMetric`, `DataLineage`, `LineageRun`, `ValidationRun`, `ValidationArea`, `ModelPerformance`, `ChangeEvent`: the trust evidence |

So the binding has two options, and both are wrong. Object grants on each writable table break finding 1. A container-level write grant lets an agent rewrite curated memory and forge the evidence the trust map is computed from.

Write-back also contradicts §1 and the §6 checklist ("never base-table container"), since an append has to reach a table.

**Change:** introduce an agent write-back container: a placement role that holds every entity an access tier may write (Memory's runtime facet and `AgentOutcome`). `ROLE_AGENT` gets container-level write on it and nothing else writable. The grant matrix replaces the two module write-back rows with one row for this container. `memory.md` and `observability.md` mark which entities are write-back entities, so placement can route them.

**What the release did:** a new `ITSD_WRK` database holds the six tables. `ROLE_AGENT` has `SELECT, INSERT, UPDATE ON ITSD_WRK`; the access and observability containers have `SELECT ... WITH GRANT OPTION` on it so existing views still compile. The Semantic registration (`AccessObject`, `ColumnMetadata`, `PrimaryObject`, `DataProductMap`) was re-pointed to `ITSD_WRK`.

## 3. Design decisions are not agent write-back

`access-layer.md` §3.1 point 2 says agents append "interactions, learned strategies, design decisions" to Memory. Design decisions belong to the documentation facet: the build writes them and corrections supersede (`INV-MEMORY-005`). An agent that can append them can rewrite the product's recorded rationale.

**Change:** remove "design decisions" from §3.1. If agents are meant to propose decisions, that needs a separate proposal entity in the write-back container, and a governed promotion step.

## 4. Redundant grants on module views

The binding grants `ROLE_READ` and `ROLE_AGENT` `SELECT` on module current-state views (`Ticket_Current`, `Agent_Current`, `Customer_Current`, `ModuleRegistry_Current`, `DesignDecision_Current`, `BusinessGlossary_Current`, `QueryCookbook_Current`, `ImplementationNote_Current`, `ChangeLog_Current`, `TicketFeatureSet_Current`, `ModelPrediction_Current`, `EntityEmbedding_Current`). Every one is already exposed by a consumer view in the access container, which both tiers can read. The extra grants give consumers a second route that bypasses the access layer's column contract.

**Change:** none in the standard beyond finding 1; this is a binding defect. Under `STRICT_SEPARATION` the only container a read tier is granted is the access container.

## 5. Consumer views outside the access container

`lineage_graph` and `lineage_run_latest` are registered as `CONSUMER_VIEW` but rendered into the Semantic container, so consumers needed a grant there. `TrustMap`, the other Observability discovery view, already lives in the access container.

**Change:** state that every object registered as `CONSUMER_VIEW` is placed in the access container. The release moved both views to `ITSD_ACC` and dropped the `ITSD_OBS` to `ITSD_SEM` implied grant that only they needed.

## 6. Procedures granted one by one

The two similarity procedures were granted `EXECUTE PROCEDURE` individually to both tiers.

**Change:** consumer-callable procedures live in a container that holds only consumer-callable procedures, and the tier is granted `EXECUTE` on that container. The release grants `EXECUTE PROCEDURE ON ITSD_SCH`, which is safe only because `ITSD_SCH` holds no other procedure. The standard should make that a placement rule rather than a coincidence.

## 7. Runtime Memory is readable across identities

The build reported the gap §5.1 already names: runtime entities are not restricted to the requesting identity on this platform. The new write-back container makes it explicit: `ROLE_AGENT` reads every session and interaction record, for every user.

**Change:** none to the principle. Section 5.1 should say that the write-back container from finding 2 is where the identity filter applies, and that the binding must report the gap for that container until a filtered surface exists.

## 8. Containers have no parent

Every `CREATE DATABASE` was rendered with no `FROM` clause, so the containers land under whichever user runs the deploy. The release now creates them `FROM DataProducts`, which the organisation must already have (`EXTERNAL_PARENTS`). This is not a permission finding in itself, but it decides who owns the containers and so who can grant on them.

**Change:** the organisation profile declares the parent container for a product's containers, and the binding renders it; an organisation that declares none gets a reported gap rather than a silent default.

---

## Where the work is

- Package: `ships-package-library`, branch `feat/itservicedesk-data-product`, `packages/ITServiceDesk`.
- Grant refactor script (not in either repo): `patch_itsd_grants.py`, which moves the tables, relocates the views, rewrites the DCL and adds the parent.
- Source: rendered with `tooling/bindings/render.py` from `examples/it-service-desk-data-product/design-output/design_specification.md` and `config/implementation.example.toml`, target `teradata`.
