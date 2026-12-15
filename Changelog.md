# Changes to Windows-2022-CIS-Audit

## CIS Benchmark v5.1.1
## December 2026 - QA fixes

- 2.2.18, 2.2.32 and 2.2.37 assert the exact members for the host's Hyper-V, IIS and Exchange state
- 18.9.29.3, 18.9.35.6.1 and 18.9.35.6.2 title line-wraps removed
- run_audit.ps1 auditpol backup uses a per-run file and is read only on success
- .gitignore secrets and keys block added
- goss.yml renamed to syver.yml
- skip-reason on every deliberate skip
- run_audit.ps1 requires syver 0.23.0

## CIS Benchmark v5.1.1
## November 2026 - benchmark v5.1.1

- regenerated for v5.1.1, 405 of 408 controls asserted
- 39 retired controls removed
- 118 controls renumbered, spec folders moved to match
- 18.9.17.1, 18.11.1 and 18.11.2 added
- 17.8.1 asserts Success only
- 18.9.41.1 expects Block
- run_audit.ps1 benchmark version 5.1.1
- README - v5.1.1 counts and control IDs

## CIS Benchmark v4.0.0
## October 2026 - QA fixes

- 2.3.5.2 asserts VulnerableChannelAllowList is absent
- 18.4.4 asserts the Wow6432Node EnableCertPaddingCheck value
- 2.3.6.x asserted on domain controllers
- 17.x audit policy collected from auditpol /backup by GUID, any display language
- 17.x spec titles name the subcategory
- 2.2.31 reported as skipped on hosts with IIS or ADFS
- win_skip_for_test controls reported as skipped

## September 2026 - spec folders

- spec folders follow the role's new task files, e.g. section_2/section02 -> section_2/section_2.2
- stale manifest entries for the old paths removed

## September 2026 - stand-alone servers

- 18 MS only controls asserted on any server that is not a domain controller
- README: stand-alone server scope

## September 2026 - NIST and domain members

- NIST800-53R5 added to meta, taken from the role's NIST tags
  - The benchmark JSON carries GRID references only
  - 19.5.1.1 has no NIST tag, so no field
- 2.3.11.6 asserted on standalone hosts only
- Section 1 account policy and 2.3.11.6 reported as skipped on a domain joined host, with the reason in meta.skip_reason
- README covers 2.3.11.6 on domain members
- Spec folders follow the role's new task files
  - section01, section05, section09, section19 replaced by section_1.1.x, section_1.2.x, section_5.x, section_9.x, section_19.x

## 4.0.0 based on CIS Benchmark v4.0.0

- Initial release - beta, pending feedback. Please raise an issue or reach us on
  Discord with anything it gets wrong, reports unexpectedly, or misses
