# AWS FinOps Cost Auditor (GitHub Action)

A zero-agent, read-only GitHub Action powered by [`aws-finops-auditor`](https://pypi.org/project/aws-finops-auditor/) for CI/CD workflows. It runs the single-account CLI checks only:

- Running EC2 instances with 7-day average CPU under 5%
- EBS volumes in `available` state (unattached)
- Elastic IPs with no association
- Available NAT gateways with under 1 MB of measured traffic in 7 days
- Older RDS engines flagged for review (PostgreSQL 12 or earlier, MySQL 5.7 or earlier)
- Public-exposure and unencrypted flags for the resources collected

It does **not** check EBS snapshots, gp2-to-gp3 migration, S3, CloudWatch logs, DynamoDB, load balancers, or AWS billing/CUR data, and it is not a complete AWS cost audit. Cost figures are flat estimates for review, not your AWS bill (for example, a flagged older RDS engine is a flat $146/month estimate — verify it against your own bill). Checks are edition-scoped: the Agency multi-account scan and the Marketplace report-only edition run different, smaller check lists. The synthetic sample linked from [aceengineeringsoftware.com/finops.html](https://aceengineeringsoftware.com/finops.html) shows the Marketplace 1.1.0 four-check, report-only output shape, including EBS snapshot status enrichment and `scan_coverage.json`; this Action and the CLI it installs include neither that enrichment nor that coverage file. Exact IAM policies are on the same page.

Denied or missing CloudWatch data is reported as unknown, never idle:
affected resources are excluded from waste and totals and the scan is
flagged `scan_status: partial` in the tool output. A partial scan still
exits with code 0, so `fail-on-waste` can pass on partial data; check
`scan_status` in `audit_report.json` if that matters to your gate.

Exact IAM actions the live single-account scan calls: `ec2:DescribeInstances`, `ec2:DescribeVolumes`, `ec2:DescribeAddresses`, `ec2:DescribeNatGateways`, `cloudwatch:GetMetricStatistics`, `rds:DescribeDBInstances`, `pricing:GetProducts`. CSV mode calls no AWS APIs. No telemetry; paid gated features only POST `product_id` and `license_key` to Gumroad to verify the key.

## Quickstart

```yaml
name: AWS FinOps Cost Audit

on:
  pull_request:
  schedule:
    - cron: '0 8 * * 1'

permissions:
  id-token: write
  contents: read

jobs:
  finops-audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::<YOUR_AWS_ACCOUNT_ID>:role/GitHubActionsFinOpsRole
          aws-region: us-east-1

      - name: Run AWS FinOps Cost Audit
        id: finops
        uses: Ace-FinOps-Enterprise/aws-finops-auditor-action@v1
        with:
          fail-on-waste: '100'
          gumroad_license_key: ${{ secrets.GUMROAD_LICENSE_KEY }}
```

> `gumroad_license_key` is optional. Without it the Action runs free: it reports estimated waste totals and exits 0. With a Pro key it also generates Bash remediation artifacts, CSV compliance exports, and enforces `fail-on-waste`.

> Without `file`, the Action runs a live scan against your AWS account using the credentials from the Configure AWS Credentials step (`region` defaults to `us-east-1`; set it to scan elsewhere). Pass `file` for an offline CSV audit instead. Live scanning is a free core capability: it runs the same read-only checks and never triggers the license check.

## Inputs & Outputs

| Input | Description | Default |
| :--- | :--- | :--- |
| `file` | Optional CSV path for offline/demo audits | `''` |
| `region` | AWS region(s) to scan in live mode, comma-separated | `us-east-1` |
| `fail-on-waste` | Fail workflow if estimated monthly USD waste exceeds threshold **(Pro)** | `''` |
| `gumroad_license_key` | Pro subscription key, passed as `${{ secrets.GUMROAD_LICENSE_KEY }}` | `''` |
| `package-version` | PyPI version constraint for `aws-finops-auditor` | `>=1.3.0,<2.0.0` |

| Output | Description |
| :--- | :--- |
| `monthly-waste` | Estimated monthly AWS waste in USD (estimates, not billing data) |
| `annual-waste` | Estimated monthly waste times 12, in USD |

## Pro Features

The following are **Pro** features, unlocked by passing `gumroad_license_key` (a Cloud FinOps Auditor Pro subscription, $19+/month):

- **Fail-on-waste threshold enforcement** — the workflow fails when estimated monthly waste exceeds `fail-on-waste`. Free runs still report the estimated waste totals and exit 0; they never fail the build on waste.
- **Bash remediation artifacts** — generates `remediate_anomalies.sh` for your review. The Action never runs it. The script defaults to `DRY_RUN=true`; read every command first, and do not assume re-running it is harmless.
- **CSV compliance exports** — generates `compliance_evidence_export.csv`, violations only (unencrypted resources and public exposure, mapped to SOC 2 / ISO 27001 control labels). It is not a full inventory, no file is written if no violations are found, and the labels are a starting point for review, not a compliance certification.

Get a Pro key at [Cloud FinOps Auditor Pro](https://aisser.gumroad.com/l/awmyxz) and store it as a repository secret named `GUMROAD_LICENSE_KEY`.

## Enterprise & Multi-Account Upgrades

- **Practitioner, $149 one-time, 366-day key:** license-gated single-account CLI features (`--remediate`, `--compliance`, `--fail-on-waste`). The $149/30-day findings guarantee is Practitioner only: run Practitioner in your first 30 days, and if it does not find at least $149 in estimated monthly waste, email support@aceengineeringsoftware.com for a full refund.
- **Agency, $999 one-time, 366-day key:** AWS Organizations multi-account scanning and executive PDF reports. Cross-account IAM roles must already exist in member accounts; this is not zero setup.

- **[AWS Cloud Cost Auditor (Practitioner & Agency Tiers)](https://aisser.gumroad.com/l/krgac)**

Support is async by email: support@aceengineeringsoftware.com — see https://aceengineeringsoftware.com/support.html. Never email AWS secret keys or your license key.

## License

The **Action wrapper in this repository** (`action.yml` and its documentation) is open source under the [MIT License](LICENSE) (Copyright (c) 2026 Ace Rodriguez).

That MIT license covers the wrapper only. The `aws-finops-auditor` package this Action installs from PyPI is separate proprietary software, not MIT-licensed and not open source, and the paid Pro/Practitioner/Agency features are proprietary too. Running this Action does not grant MIT rights in the installed package.
