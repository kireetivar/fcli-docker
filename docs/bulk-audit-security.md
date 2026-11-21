# Bulk-audit security summary

This summary covers the Linux bulk-audit release candidate. These controls do not establish production approval.

## Implemented

- **Separate credentials:** Compose and Kubernetes mount credential files. Credentials stay outside the image and tracked settings.
- **Restricted container:** The audit runs as user `10001`. Compose and Helm restrict permissions and make the root filesystem read-only.
- **Smaller image:** The audit image uses Amazon Linux 2023 Minimal with an exact base-image identifier. This removes unnecessary packages.
- **Verified fcli download:** The build checks the publisher signature. Compose and automated release builds also supply the expected archive checksum.
- **Safer inputs:** The runner validates settings and passes arguments without evaluating shell code. Tenant values cannot load argument files.
- **Temporary sessions:** The runner creates private sessions and removes temporary data on normal exit or handled stop signals.
- **Protected output:** The runner requests fcli credential masking and disables process memory dumps. Logs still require access controls.
- **Execution limits:** Dry-run mode and one audit are defaults. Timeouts and resource limits bound execution.
- **Egress policy:** The Helm chart allows DNS and the HTTPS ports from the configured SSC and Aviator URLs. It excludes IPv4 link-local addresses and the AWS IPv6 metadata address. IPv6 link-local addresses stay reachable. Compose does not install an equivalent policy.
- **Automated checks:** The workflow scans source files for secrets and vulnerabilities. Image checks reject critical findings, fixable high findings, and detected secrets.
- **Build credentials:** Checkout does not retain Git credentials. The workflow uses a read-only repository token.

See [release maintenance](bulk-audit-release.md) for artifact validation, the scan schedule, and production acceptance requirements.

## Remaining work

- **Review vulnerabilities:** The [2026-11-03 evaluation](base-image-provider-evaluation-2026-11-03.md) measured digest `d4495d25`. A later scan found fixable high findings in that digest. The current pin is `AMAZON_LINUX_BASE` in `linux/Dockerfile`. Rescan the release image. Resolve findings or record an approved risk decision.
- **Review fcli dependencies:** Obtain the upstream dependency list. Operating system scans do not cover every dependency inside fcli.
- **Protect credentials:** Configure Kubernetes storage encryption and access controls. Test credential replacement and expiry.
- **Restrict network access:** Confirm the cluster enforces the chart NetworkPolicy. Add proxy ports when the environment uses a proxy. Protect host crash collectors.
- **Validate logging:** Test CloudWatch delivery, access controls, and retention. The Helm chart does not install a collector.
- **Verify results:** Run a live preview and one audit. Check SSC because fcli can return success after individual audit failures.
- **Require build checks:** Configure merge and release rules to require successful security checks.

See the [installation guide](bulk-audit-guide.md) for implementation details and the recorded security audit.
