# cloud-examples

Small, self-contained cloud examples, grouped by provider and then by the tool that deploys them:

- [`aws/`](aws/): AWS, with [`cdk/`](aws/cdk/) and [`cdktn/`](aws/cdktn/).
- [`cloudflare/`](cloudflare/): Cloudflare, with [`cdktn/`](cloudflare/cdktn/), [`sst/`](cloudflare/sst/) and [`wrangler/`](cloudflare/wrangler/).
- [`gcp/`](gcp/): Google Cloud, with [`cdktn/`](gcp/cdktn/) and [`pulumi/`](gcp/pulumi/).

Each example has its own README, and apps built with more than one tool link to their counterparts.

The repository is a single pnpm workspace; `pnpm check` from the root lints, typechecks, tests, and builds every example, and `pnpm --filter "./aws/**" check` limits it to one provider. Examples that read credentials or account IDs from the environment refuse to synthesize without them; each one's README lists what it needs.
