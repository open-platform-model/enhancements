# Cut requirements: 0021

The old requirements that 0021 does not carry as a requirement of its own. Each line is one old requirement with its old text. The first line is a tombstone: the old entry kept the number so that citations resolve, and the behaviour was removed when the raw Kubernetes catalog was retired on 2026-10-02. The two D10 lines were cut on 2026-12-22, when one branch for each major, cut by hand, replaced the branch for each minor and its cut action. No new requirement carries any of them.

A line starts with the old id, `0021:Dn:Rn`. The migration map points here by that id. The old text of the whole entry stays in git at commit `18705155d2c7312029132c30d2b106ca59e57125` of `enhancements` (path `0021/`).

- 0021:D8:R5 (cut): Removed (catalog retired 2026-10-02). The number stays so citations resolve. Note: tombstone, with no behaviour to carry.
- 0021:D10:R10 (cut): No `release/*` branch is cut in an in-scope repository until the cut action, release workflows that run on `release/**` and pull-request checks on `release/**` exist there, proven in the sandbox repository, including a cut from a tag that predates them and the case where `main` and a branch would compute the same version. Note: the first real patch release from a branch is the proof.
- 0021:D10:R12 (cut): A cut that fails part-way never strands its release branch: either no branch was created, or a re-run of the cut action finds the branch at the cut tag's commit and completes the cut. Note: a cut by hand creates one branch in one step.
