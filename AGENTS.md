# AGENTS.md

> BLEA guest system use case: Amazon FSx for NetApp ONTAP enterprise file storage with data analytics and AI

## Project Overview

CDK templates for BLEA that provide enterprise file storage (FSx for ONTAP) with S3 Access Point integration for AWS analytics (Athena, Glue) and AI services (Bedrock, SageMaker). Intended for upstream contribution to `aws-samples/baseline-environment-on-aws`.

## Build & Test Commands

```bash
npm ci          # Install dependencies
npm run build   # TypeScript compilation
npm test        # Jest unit tests
npx aws-cdk synth --app 'npx ts-node bin/blea-guest-fsxn-data-analytics-sample.ts'  # CDK synth
```

## Coding Conventions

- TypeScript strict mode
- AWS CDK v2 (aws-cdk-lib)
- Jest for testing (snapshot + assertion)
- Follow BLEA existing patterns exactly
- parameter.ts for deployment configuration

## Supply-Chain Security

- All third-party Actions pinned to SHA
- gitleaks for secret detection
- zizmor for workflow security
- `.githooks/pre-commit` for local checks

## Common Pitfalls

| Pitfall | Root Cause | Solution |
|---------|-----------|----------|
| AgentCore Gateway assumed us-east-1 only | Workshop examples default to us-east-1 | **ap-northeast-1 で利用可能（検証済み 2026-07）**。CDK で Gateway + Lambda を同一リージョンに合成すること |
| `create-gateway-target` で Lambda not found | Gateway と Lambda のリージョン不一致 | 同一リージョン配置必須。クロスリージョン Lambda 呼び出しは不可 |

## Agent Output Standards

> Mirror of Kiro global steering rules. Ensures compliance even when steering is not loaded.

> CI: `.github/workflows/agent-output-audit.yml` (naming / neutrality / leak / parity) and `gitleaks.yml` (secrets).

### Naming (NetApp / AWS)

- First mention uses **Amazon FSx for NetApp ONTAP**, thereafter **FSx for ONTAP**. `FSxN` / bare `FSx` / `FSx ONTAP` are forbidden.
- **S3 Access Point**: write **"S3 Access Points"** in full. **"S3 AP" is not a short form AWS sanctions — do not use it.** Where it could be read as an Amazon S3 access point, write "FSx for ONTAP S3 Access Points". Never "FSx S3 AP". **Existing occurrences are grandfathered — do not bulk-rewrite them.**
- Do NOT propose: NetApp Workload Factory / NetApp Console / BlueXP. Use native equivalents (CloudWatch, ONTAP REST API, FabricPool, AWS DataSync, Snapshot/FlexClone/SnapMirror).
- Exception: verbatim external citation titles — annotate the line with `<!-- allow:naming -->`.

### Vendor neutrality (right-tool-for-the-job)

- No vendor-versus / superiority framing: "best", "beats X", "X より優れている", "競合ツール", "優位性", "game-changer" are prohibited.
- Present alternatives as options suited to different contexts with symmetric trade-offs (recommended option's constraints included).

### Public-output safety

- Never commit: personal names / persona names, emails, AWS account IDs, internal IPs/hostnames, support case numbers, vendor-internal ticket IDs.
- Use role-based references: "Storage Specialist lens", "Partner SA feedback", "an internal product request (tracked)".
- No process-metadata noise in public docs: "Persona Review Summary", review rounds/dates/lens counts, `R1/F2/EXT/Round` tags. Weave findings inline as role-based lens notes (`> **Topic** (Role lens): ...`); relocate provenance to `.private/` (gitignored).
- Never commit raw CloudTrail events or raw API/CLI JSON as verification evidence: the `userIdentity` block carries access-key IDs, usernames, principalId, and source IPs, plus the account ID. Record what was verified (event name, resource, result) instead. If raw output is unavoidable, strip the `userIdentity` block and the account ID first. (Incident: evidence JSON under `blea-guest-fsxn-data-analytics-sample/doc/verification-results/` carried real credentials from its first commit.)

### Bilingual docs (JA primary + EN)

- JA/EN parity: matching section structure/count and equivalent inline notes.
- When one language version is modified, apply the same change to the other in the same commit.

### Technical reference / guide docs

- Required elements: executive summary with conclusion, FAQ/common misconceptions, selection flowchart (mermaid OK), OT/IT security considerations (when applicable), staged adoption steps, Related Documents (back-links), ≥10 inline role-based lens reviews.

### Writing-style criteria

The writing-style rules the `ai-style` workflow enforces (the fail tier D1/D2/D5/D14, the
warning tier, and the manual review that outranks every count) are documented in the Hub:
https://github.com/Yoshiki0705/FSx-for-ONTAP-Adoption-Playbook/blob/main/docs/agent/writing-quality.md

### Before committing docs

```bash
gitleaks detect --config .gitleaks.toml --no-git --source .
# CI mirrors agent-output checks: .github/workflows/agent-output-audit.yml
```

## Immutability (WORM) features: never enable one on your own judgement

On 2026-08-06 a verification of a documented claim created an FSx for ONTAP SnapLock audit log volume of 128 MiB. The volume, its SVM and the whole file system could not be deleted for a minimum of six months. Privileged delete had already been set to `PERMANENTLY_DISABLED`, and the run produced no usable finding. The rule and the full gate are in the Hub: [Immutability (WORM) features](https://github.com/Yoshiki0705/FSx-for-ONTAP-Adoption-Playbook/blob/6c05716b5ee0e8dae786abdd5889c4e370b66dce/AGENTS.md#immutability-worm-features-never-enable-one-on-your-own-judgement).

- **Do not enable** SnapLock (`SnaplockConfiguration`, `AuditLogVolume`, `PrivilegedDelete`, ONTAP `snaplock` commands), snapshot locking, S3 Object Lock, Glacier Vault Lock, AWS Backup Vault Lock or EBS snapshot lock without an instruction that names the retention value and the widest scope (volume, SVM, file system, account). Verification is not an exemption: the incident was verification work.
- **A missing verification record for these features is a decision, not a gap.** They are kept at the documented tier and are not verified on live resources ([why](https://github.com/Yoshiki0705/FSx-for-ONTAP-Adoption-Playbook/blob/6c05716b5ee0e8dae786abdd5889c4e370b66dce/docs/agent/irreversible-features-not-verified.md)). Do not list them as a backlog item, and do not propose running them when a request says not to.
- **Through an FSx for ONTAP S3 access point**, `PutObjectRetention`, `PutObjectLegalHold`, Object Lock and Object Versioning are listed as not supported ([AWS, read 2027-01-01](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/access-points-for-fsxn-object-api-support.html)). Immutability is set on the ONTAP side. <!-- allow:unverified: taken from the AWS object API support table, read in full on 2027-01-01 -->
- **Before writing "no record" about any of them**, search beyond this repository: the Hub section above, the sibling repositories and the private notes.
