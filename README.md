# AWS bootstrap with SST

Use this SST template once per AWS account to define the security and cost
controls that should survive an application teardown. Keep the baseline in
its own project. Application stacks consume its outputs.

| If you need | Start here |
| --- | --- |
| Account budgets, public access controls and GitHub OIDC | This repository |
| A web application, API, database or scheduled job | [T3 application starter](https://github.com/arlequins/template-t3-turbo-sst) |
| A reusable private bucket or S3 persistence | Review the exports in [package.json](package.json) and their permissions before adding them |

## Check locally before connecting AWS

Use Node.js 22 or newer and the pnpm version pinned in package.json.

```sh
pnpm install --frozen-lockfile
pnpm check
pnpm test
```

These checks need no AWS credentials. CI also installs SST providers. Creating
resources is a separate decision in a derived repository. Review changes to
trust policies, spending alerts and lifecycle settings with the account owner.

The infrastructure layering and consumer boundary are documented in
[docs/architecture.md](docs/architecture.md).
The end-to-end OIDC, secret, CI, review, and release handoff is documented in
[docs/operating-model.md](docs/operating-model.md).

## What a derived project can include

- A monthly **actual-cost** budget with alerts at 50%, 80%, and 100%.
- A zero-spend actual-cost alert and a 100% forecast-cost alert.
- Account-wide S3 Block Public Access.
- Default encryption for newly created EBS volumes in the selected region.
- A strong IAM password policy for legacy IAM users.
- Optional multi-region CloudTrail management-event audit trail, stored in a private, versioned, encrypted S3 bucket.
- Optional S3 Object Lock retention for append-only event and audit buckets, with recoverable governance mode as the default and explicit acknowledgement for compliance mode.
- A reusable S3-primary application data pattern with separate mutable state and immutable ledger buckets, conditional-write enforcement, noncurrent-version recovery, and a no-delete runtime policy.
- Incomplete-multipart-upload cleanup for every private bucket.

The SST code has `retain-all` removal protection. A project derived from this template must review its own account, organization controls, and deployment process before any manual deployment.

## Template validation

CI runs the TypeScript check and unit tests above, then prepares the SST provider with `pnpm install:sst`. It never supplies AWS credentials or runs `sst deploy`, `sst remove`, `sst diff`, or an AWS CLI command. SST generates full provider types when a derived project is connected to its intended provider; that operation can require account credentials, so it is deliberately outside this template CI.

## Release process

1. Open a pull request using [Conventional Commits](https://www.conventionalcommits.org/), for example `feat: add config recorder template` or `fix: correct budget threshold validation`.
2. CI must pass before the pull request is merged into `main`. Configure `CI / validate` as a required branch-protection check.
3. After a successful `main` CI run, the release workflow uses Release Please to create or update a release PR.
4. Merging that generated PR updates `package.json`, `pnpm-lock.yaml`, and `.release-please-manifest.json`, creates a `vX.Y.Z` tag, and publishes a GitHub Release.

Release Please follows semantic versioning from commit types: `fix:` → patch, `feat:` → minor, and a `!` or `BREAKING CHANGE:` footer → major. The package remains `private`; no npm package is published.

## Use in a derived deployment project

Consume a released Git tag rather than copying the template. A derived repository pins the exact reviewed version, completes the manual checklist in [docs/initial-setup.md](docs/initial-setup.md), and owns its account-specific values and deployment workflow. Do not add account credentials to this template repository or its CI secrets.

```json
{
  "dependencies": {
    "aws-account-baseline-sst": "github:arlequins/template-sst-aws#vX.Y.Z"
  }
}
```

The first usable tag is created only after this repository's Release Please PR is merged. See [docs/consuming-the-template.md](docs/consuming-the-template.md) for the required consumer boundary.

For a small application that intentionally uses S3 as its primary persistence
service, use the released `s3-primary-data` module and follow
[the S3-primary application contract](docs/s3-primary-data.md). The account
baseline and application data store remain separate deployments even when they
come from the same released package.

`ENABLE_AUDIT_TRAIL` is deliberately false by default. Enable it only after confirming that AWS Organizations or Control Tower has not already created an organization trail.

## Decisions before production

See [docs/initial-setup.md](docs/initial-setup.md) for decisions that cannot safely be guessed: alert recipients and thresholds, organization/account layout, audit-log ownership and retention, identity provider, and security-service coverage.

[The bootstrap design](docs/aws-bootstrap.md) records all required account controls, which ones are implemented here, and which require account-specific input in a deployment repository.
