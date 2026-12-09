# RHEL 10 STIG idempotence fixes

The `fix/rhel10-stig-idempotence` branch combines seven focused remediation fixes. Each fix is also available on an individual role branch for review or testing.

| Fix | Role branch | Source |
|---|---|---|
| Rsyslog configuration | `fix/rsyslog-idempotence` | [source branch](https://github.com/karlg100/content/tree/fix/rsyslog-idempotence) / [upstream PR](https://github.com/ComplianceAsCode/content/pull/15463) |
| Promiscuous-mode remediation | `fix/network-sniffer-idempotence` | [source branch](https://github.com/karlg100/content/tree/fix/network-sniffer-idempotence) / [upstream PR](https://github.com/ComplianceAsCode/content/pull/15464) |
| Rootfiles configuration | `fix/rootfiles-idempotence` | [source branch](https://github.com/karlg100/content/tree/fix/rootfiles-idempotence) / [upstream PR](https://github.com/ComplianceAsCode/content/pull/15465) |
| Audit immutable-marker ordering | `fix/audit-immutable-ordering` | [source branch](https://github.com/karlg100/content/tree/fix/audit-immutable-ordering) / [upstream PR](https://github.com/ComplianceAsCode/content/pull/15466) |
| Cron package metadata | `fix/cron-permissions-idempotence` | [source branch](https://github.com/karlg100/content/tree/fix/cron-permissions-idempotence) |
| Audit failure-mode directives | `fix/audit-failure-mode-idempotence` | [source branch](https://github.com/karlg100/content/tree/fix/audit-failure-mode-idempotence) |
| SSH package metadata | `fix/sshd-permissions-idempotence` | [source branch](https://github.com/karlg100/content/tree/fix/sshd-permissions-idempotence) |

## Source and generation

The shared remediation fixes are merged on [karlg100/content:fix/rhel10-stig-idempotence](https://github.com/karlg100/content/tree/fix/rhel10-stig-idempotence), source commit `cc86ca33d3c4d0266e986f6291f8f31bb54d5c2d`, based on upstream content `942ca145100fcd0ac952e8899d1ecbee5ea6a4ac`.

The baseline, each individual fix, and the combined source were independently built for the RHEL 10 STIG profile with the ComplianceAsCode playbook-to-role converter. Only the baseline-to-fixed generated task delta is applied to published role `f93dca96a0ba835f6636d4d6bf496bd57ecfdfd4`. This preserves unrelated role content, defaults, control identifiers, and profile selection. The merged role tasks match the independently generated combined delta. The existing pcscd socket rule is unchanged.

## Intended behavior and validation

Correct configuration is retained on repeated runs. Real drift still triggers repair: RPM ownership and modes are restored when needed, configuration contents are preserved, and audit failure directives are corrected for value, uniqueness, placement, and permissions. These changes retain the affected controls and report real repairs.

The SSH remediation passed the same 28 focused cases on EL9 and AlmaLinux 10.2, including actual RPM metadata restoration in isolated temporary roots. It also passed all 28 cases against the combined source on EL10. This covers correct-state reruns, ownership and mode changes, special bits, ghost and missing files, error reporting, configuration preservation, and read-only check mode. The other six fixes retain their previously tested implementations.

Full-profile VM execution, reboot behavior, and compliance scanning still require CI validation of this branch.
