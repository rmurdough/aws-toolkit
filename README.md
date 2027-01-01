# aws-toolkit

Battle-tested AWS infrastructure patterns, versioned in one repository and
imported by others — so every project starts from proven building blocks
instead of re-deriving them.

## Intent

Every AWS project re-invents the same foundational pieces: the VPC shape, the
NAT strategy, the flow-log wiring, the deploy pipeline. This repository exists
to capture those patterns once — curated, parameterized, and proven in
production — and make them consumable as versioned artifacts:

- **CloudFormation templates** for specific stack types, in raw CFN (no CDK or
  Terraform layer), deployable by hand or from any pipeline.
- **GitHub Actions patterns** — the workflows and composite actions that build,
  release, and deploy those stacks.
- **Go libraries** (landing next) for the runtime side of the same patterns.

The philosophy: **orchestration belongs to the application repository.** This
toolkit supplies *what* gets deployed, not *when* or *in what order* — each
consuming repo keeps its own deploy workflow and pins the toolkit version it
wants. Templates stay self-contained and hand-deployable; nothing here is a
pipeline you have to adopt whole.

## What's inside

| Path | What it is |
|---|---|
| `templates/vpc-full-redundancy.yml` | Basic VPC: three AZs, public + private subnets, a NAT gateway **in every AZ** (higher cost), REJECT-traffic flow logs, S3 gateway endpoint |
| `templates/vpc-partial-redundancy.yml` | Same VPC with a **single NAT gateway in AZ A** serving every AZ's outbound private traffic (lower cost; outbound private connectivity is lost if AZ A fails) |
| `.cfnlintrc` | The repo's cfn-lint policy — every rule class enabled, suppressions only with written rationale |
| `.github/workflows/pr.yml` | Per-PR gates: strict cfn-lint + cfn-guard against the AWS Well-Architected Security Pillar |
| `.github/workflows/main.yml` | Release-every-merge: auto semver tag + GitHub Release on push to main |

## Consuming the toolkit

### CloudFormation templates — git submodule

```bash
git submodule add https://github.com/rmurdough/aws-toolkit.git infra
git commit -m "Add aws-toolkit as submodule"
```

Pin a release tag (`git checkout <tag>` inside the submodule, commit the new
gitlink). Deploy from your own workflow — orchestration stays yours:

```yaml
- uses: aws-actions/aws-cloudformation-github-deploy@v2
  with:
    name: myenv-vpc
    template: ./infra/templates/vpc-full-redundancy.yml
    parameter-overrides: >-
      StackPrefix=myenv
```

### GitHub Actions — `uses:` at a pinned release

```yaml
jobs:
  deploy:
    uses: rmurdough/aws-toolkit/.github/workflows/<workflow>.yml@vX.Y.Z
```

### Go libraries — `go get`

Coming next: `libs/<name>` subdirectory modules, consumable as
`go get github.com/rmurdough/aws-toolkit/libs/<name>@vX.Y.Z` — public repo, so
the Go module proxy serves them with no extra setup.

## Quality gates

Every pull request runs the strictest checks this repo allows:

- **cfn-lint** — all rules including informational and experimental ones,
  with a non-zero exit on *any* finding (`.cfnlintrc` + the flags in `pr.yml`).
- **cfn-guard** — the [AWS Guard Rules
  Registry](https://github.com/aws-cloudformation/aws-guard-rules-registry)'
  **Well-Architected Security Pillar** rule set (45 rules: public access,
  encryption, logging, TLS, IAM), at pinned versions.

Suppressions are allowed only with a written rationale next to them — in
`.cfnlintrc` for cfn-lint, in `Metadata.guard.SuppressedRules` for cfn-guard.
Published tags and Go module versions are never moved.

## The VPC templates

Two variants of the same VPC, differing only in NAT topology — the tradeoff
between redundancy and cost:

- **`vpc-full-redundancy`** — a NAT gateway in every AZ; each private subnet
  routes outbound traffic through its own AZ's NAT. Higher cost; outbound
  private connectivity survives an AZ failure.
- **`vpc-partial-redundancy`** — a single NAT gateway in AZ A; every AZ's
  private route tables route outbound traffic through it. Lower cost;
  outbound private connectivity is lost if AZ A fails.

Shared shape, synthesized from production VPC templates across multiple
platforms:

- VPC with DNS support + hostnames enabled; three Availability Zones.
- Public and private `/20` subnets per AZ; the public route table routes to
  the IGW; an S3 gateway endpoint on the private route tables.
- VPC flow logs (REJECT traffic — the cheap, high-signal setting) to a retained
  CloudWatch log group with a customer-managed (not inline) IAM policy.
- No automatic public IP assignment anywhere — public exposure is explicit
  (EIP, ALB), per the Well-Architected Security Pillar.

Parameters: `StackPrefix` (required — prefixes every name, tag, and export)
plus seven optional CIDR parameters with sensible defaults (`172.31.0.0/16`
VPC; public `…0/16/20` blocks; private `/96+` blocks). Subnet CIDRs must fall
within the VPC CIDR.

Outputs are exported as `${StackPrefix}-vpc`, `${StackPrefix}-public-subnets`,
`${StackPrefix}-private-subnets`, and `${StackPrefix}-public-subnet-a` for
cross-stack discovery.

## Roadmap

- Next stack templates: Go Lambda function, ECS API application — then the
  supporting shapes (networking extras, database, auth, monitoring) as
  candidates.
- Go libraries for the runtime side of the patterns.
- A shipped submodule-bump workflow so consuming repos can auto-track the
  latest release on each PR.

## License

MIT — see [LICENSE](LICENSE).