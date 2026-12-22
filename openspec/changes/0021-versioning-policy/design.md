# 0021 design: OPM Versioning Policy

## How it works

```mermaid
flowchart LR
    cls["Artifact class"] --> surface["Its one named surface"]
    surface --> change["A change to the surface"]
    change --> bump["Breaking: major. Additive: minor. Fix: patch. Invisible: no release"]
    bump --> layer["Enforcement layer: convention, claim, gate or aid"]
```

Every class runs the same path. It names one surface a consumer may rely on. A change to that surface is classified once into a bump, by the ordinary SemVer table. What differs between classes is only the surface and how far the rule is enforced.

## Design

### One policy covers every published artifact

The policy covers every class a consumer can pin: the core schema, the catalog build, the catalog contract, the transformer, the module, the CLI template, the tooling train of kernel library, CLI and controller, the CRDs and the documentation. Each class answers five questions: what carries the version, what the surface is, what moves which number, what pre-stable means, and which enforcement layer applies. A class with an unanswered question is an open question here, not a class the policy ignores.

Out of scope: the test fixture fleets, the CLI's Go packages, and platforms until something publishes one. The controller install manifest is no class: it is a render of the controller module. The wire contracts between actors (the version ceiling, the CRD constants the CLI mirrors, the inventory digest, the label vocabulary) sit under the CRD class and are held by parity checks.

### A module's surface is its config schema

An instance is values unified against the module's config schema, and nothing else an instance authors reaches the module. So compatibility is subsumption: a release is non-breaking when it accepts every value the previous release accepted. Fewer values is a major. A strict superset (an optional field, a default, a looser constraint) is a minor. The same set is a patch. The bump is the maximum class across the schema, and a new required field is breaking. The schema is OpenAPIv3-shaped, so two releases compare mechanically. Stateful identity as a second surface, and how a default change counts, are open questions that complete this rule.

### Settled rules are copied word for word

Where an accepted entry or a repo document already decided a versioning rule, the policy carries it unedited under a line naming its source: enhancements 0010 and 0011, the commit-type tables of core and catalog_opm, the module major rule and the core schema-release spec. Enhancement 0020 is cited, not copied, while it is a draft. A copy is refreshed only when its source changes. The reader gets one complete page, and the argument stays where it was made. The text now lives in `evidence/policy/`.

### An alpha contract is encouraged to bump

An alpha contract promises nothing, and its publish gate stays off. The policy encourages an author who breaks one to bump the alpha number instead of reshaping the key in place. The bump is a courtesy at the convention layer. No gate refuses an in-place alpha break.

### A transformer serves a level by naming it

A transformer binds to exact contract keys, and a key embeds its level. So a transformer that serves several levels declares one registration per level, all sharing one body. The match path stays exact-key. When two levels differ in shape, each registration carries a projection into a canonical shape, and a level without a projection is not served. The catalog states which levels each transformer serves. This needs no schema change and no kernel change.

### A beta line promises a path to GA

A `-beta.N` line is pre-stable with a stronger promise than alpha. It is on the path to GA. A break is allowed only as a declared change with a migration note in the changelog. It advances the counter and never moves the module path to a new major. The prerelease lines are core on the v2 line, the kernel library, the CLI and the controller. Stable lines keep the stable table, so a break there is a new major, even when a dependency's beta break caused it. A core beta break that would force a major on a stable catalog line needs owner sign-off first. A beta release line is not a beta contract level. The two axes are independent.

### GA has written exit criteria

A beta line drops its suffix only when every exit criterion holds or carries a recorded waiver, except the one that is a guideline. The criteria are things a consumer can check from outside: the announced breaking change (enhancement 0013) is delivered; draft entries that would break a GA line are named; the controller's CRD version is decided; "latest" resolves to GA; no new pin names a prerelease of a GA line; templates and the quickstart are republished; GA releases are cut in dependency order (core, library, controller, the controller module's first v1, CLI); and a repository can cut a release branch before its line goes GA. For the first GA the controller serves `v1alpha1` with no conversion.

### The kernel library has an API-quality bar

GA freezes the library's exported API, so four criteria apply first. Render output is plain data, not a live CUE value. A caller tells each fetch or resolution failure by type, not by message text. The main specs pass strict validation, and the documents match the code. Three quiet betas in a row are evidence the API has settled, but that one is a guideline: the owner judges.

### A waiver sets one rule aside for one release

A GA exit criterion and the stable table bind every release. The owner may set one of them aside for one named release by a waiver: a dated decision, recorded here and on the policy page, that names the rule and gives the reason. The rule keeps its text and binds every later release. The owner chose this on 2026-12-12 over rewriting the rules to fit the first GA.

The first GA is 1.0.0 of the kernel library, the CLI and the controller, on core 1.2.0. It is a minimal release of today's model, and the owner decided these points for it on 2026-12-11:

- **Waiver of "A stable line breaks as a new major".** Core 1.2.0 carries the schemas of the core beta line, so it breaks core 1.1.0 under a minor number. A GA release cannot pin a prerelease, and core 2.0.0 stays free for the next change of the model. The owner first accepted this in October 2026.
- **What that waiver leaves behind.** The retired version 1 catalog line and the version 1 module fleet stay on core 1.1.0 and get no release for core 1.2.0. The catalog and the fleet on the main branches replace them.
- **Waiver of "A GA line can release from the branch of its major".** The release path of a major branch is built after 1.0.0, before the first breaking change for the next major lands on a main branch. A minimal release does not wait for a path it does not use, and until that change lands a fix for 1.x ships from the main branch.
- **Waiver of "The announced breaking change lands before GA".** The undelivered part of enhancement 0013 waits for the next major, because the first GA holds today's model only.
- **The list for "Draft entries that would break GA are named".** Enhancements 0013, 0017 and 0026 are the draft entries marked breaking. The breaking part of each waits for the next major of the lines it breaks.
- **A tag pin of the shared documentation workflow.** A repository names that workflow by release tag. The immutable-tag rulesets cover the repository that publishes it, so the tag is a fixed ref, and each repository records an exception where a scanner asks for a commit SHA.

### The CLI ceiling compares MAJOR.MINOR

The CLI refuses a controller only when its `MAJOR.MINOR` is above the CLI's own, and ignores patch and prerelease. Each binary then releases patches and beta counters alone. A guard keeps this safe: no controller release needs a CLI newer than the newest released CLI. Installing the controller replaces it rather than drives it, so the running controller never refuses install. Install checks the controller version the module names instead. This amends the full-version ceiling of enhancement 0006. No seed of that behaviour exists, because the repos already state the shipped rule. The requirements are ADDED, and the history of the behaviour starts here.

### Release tags are immutable

No tag in a releasing organization repo is moved, deleted or re-created. A wrong release is fixed by the next version. A Go module retracts the bad one from its highest line. A version-named registry tag always names the content first pushed under it. Floating aliases (`latest`, per-PR and per-commit tags) may move. The module fleet is excluded for now. Three organization rulesets carry the guarantee for every actor: no tag update or deletion, with an empty bypass list; tag creation only by the release app; no deletion or force-push of a major branch. The CLI and the controller get immutable releases only after their draft-first flow ships a real release.

The documentation site pins sources per site version, which is the reason for the rule. Once the CLI has tagged a site version, every source ref is a tag or a full commit SHA, and a pin moves only by a reviewed commit.

### A major that main has left gets one long-lived branch

Each repository has at most one branch for each major, named `v<major>`: `v1` in core, the library, the CLI and the controller, and `v4` in the catalog. The branch releases patches and minors of its major, and `main` releases only a major that has no branch. A check refuses the other case on the release pull request and before the tag, so two lines never compute one version. The branch is cut by hand, once, just before the first breaking change for the next major lands on `main`, or earlier when a repository needs it. It has the protection of `main`, changes only by pull request and is never deleted. A fix lands on `main` first and then on the branch.

`latest` and the GitHub Latest flag belong to the highest final version. A patch of the older major holds them while the next major is a prerelease, and loses them when the next major is final.

This replaces a lazy branch for each minor, cut by an automated action and proven in a sandbox repository (owner decisions of 2026-12-13 and 2026-12-22). A cut happens about once for each repository and major, so an action does not pay for its upkeep, and the first real patch release from a branch is the proof.

### The controller installs from a registry module

The controller ships as an OPM module published from its own repository. The CLI resolves a version from a registry, renders it and applies it as a CLI-owned instance. The controller never reconciles the instance that deploys it, so re-running the CLI is always the recovery path. The CLI embeds no manifest, and an air-gapped cluster uses a registry mirror. The module has its own train: path major `v0` until the controller reaches GA, one controller version per module version, named by tag and digest. Each CLI release names one default module version. This amends six decisions of enhancement 0006 (the embedded manifest, the noun-first group, the namespace-preserving uninstall and the instance ownership rules). As for the ceiling, no seed exists and the requirements are ADDED.

### Enforcement is layered

Each rule reaches one of four layers. Convention writes the rule down. A claim is a change that states its own bump. A gate refuses an under-claimed bump at publish. An aid is a check anyone may run. Catalogs reach all four. Modules reach the first two plus a gate that compares nothing yet. Core and the Go artifacts reach the first two. The module gate is scaffolded, not decided. A pilot of the catalog walk applied to the config schema classified every case in the module table, and it called a default change breaking.

## Risks

- **Authors route around the major.** An old field kept but ignored passes unification. The policy names it a break.
- **The config rule reads as the whole rule.** A volume rename can ship as a patch, so the stateful-identity question blocks accept.
- **Subsumption surprises an author.** A refusal names the field and the direction.
- **A publish outside the CLI carries no verified promise.** The policy says so in the catalog rule's words.
- **An immutable release burns a version on a mistake.** The cost is one number.
- **A tag rule is only as strong as its bypass list.** Only organization owners edit a ruleset, and the edit is audited.
- **Two lines release one version.** The cut action and the main release path both refuse that case.
- **Waivers become a habit.** Each one is dated, covers one release and is published with the policy.

## Considered and rejected

- Considered a module-only entry; rejected because the gaps are between classes.
- Considered per-repo notes only; rejected because they reach workspace contributors only.
- Considered the whole rendered output as the module surface; rejected as the sole surface because it moves with every platform change.
- Considered the component set as the surface; rejected because components are internal to the module.
- Considered paraphrase by reference to the source entries; rejected because a policy page must be complete on its own.
- Considered superseding the 0010 and 0011 rules into this entry; rejected because other repos cite their numbers.
- Considered gating alpha breaks; rejected because it empties the label.
- Considered an any-of form in required resources; rejected because it needs a schema change and a second matching rule.
- Considered a matcher fallback from a missing level; rejected because a miss becomes ambiguous.
- Considered additive-only from the first beta; rejected because a breaking change lands during beta.
- Considered a beta break crossing a module major; rejected because it resets the path to GA.
- Considered a GA exit checklist tracked in this entry; rejected because an entry stores rules, not progress.
- Considered rewriting the rules to fit the first GA; rejected because the weaker rules would bind every later release.
- Considered keeping the full-version ceiling; rejected because counters restart at beta.1.
- Considered letting the ceiling refuse install; rejected because install is the recovery path.
- Considered moving tags to repair a release; rejected because pins and caches hold the first content.
- Considered ruleset bypass for admins; rejected because bypass is per ruleset and tooling carries the token.
- Considered immutable releases for every repo at once; rejected because the CLI and controller attach assets late.
- Considered a docs branch per fixed version; rejected because it froze every docs topic branch.
- Considered a release branch at every release; rejected because most minors never need one.
- Considered a branch for each released minor; rejected because the fixes of an older major go to its newest minor, and each more branch is one more place where a fix must land.
- Considered keeping the embedded controller manifest; rejected because the controller would be the one workload not deployed as a module.
- Considered embedding the module in the CLI; rejected because it brings back a second copy per release.
- Considered versioning the module with the controller; rejected because the image digest does not exist at commit time.
- Considered a `1.0.0-beta.N` line for the module; rejected because it looks coupled to the controller.
