# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.18.14] - 2026-12-31

### Fixed

- VLANs: a VLAN whose `vlan_voice_vlan` or `vlan_ip_igmp_snooping` custom
  field was unset (null) failed to create with `argument 'voice' is of type
  str ... The value '' is not a valid boolean`. `default(false)` only
  replaces undefined values, not null, so the null rendered as an empty
  string. The tasks now use `default(false, true) | bool` (issue #120).

## [0.18.13] - 2026-11-23

### Fixed

- Sub-interfaces: the parent interface was only put into routed mode
  (`routing`) by the physical-interface step, which carries the `layer1`
  tag. A run limited to `--tags layer3` (or `l3_interfaces`) skipped it, so
  on platforms that default ports to L2, such as the CX 6300, creating the
  sub-interface failed. The parent check now runs in the L3 interface step,
  right before the sub-interfaces are pushed, and also re-asserts the
  parent's NetBox admin state after `routing`. The logic moved into the new
  filter `get_subinterface_parents_needing_routing`.

## [0.18.12] - 2026-11-19

### Fixed

- BGP: routing-policy rules and prefix-list rules were read from the
  NetBox BGP plugin without `limit=0`, so NetBox returned only the first
  page (50 rules by default) and with more rules the role silently built
  incomplete prefix lists and route-maps. They are now read in full (see
  Changed).

### Changed

- BGP: the NetBox data comes from one GraphQL query per device instead of
  REST. The query returns the device's sessions with their routing policies,
  the policies' rules and the prefix lists those rules match on, all nested.
  Before, every rule in NetBox was fetched once per play. Fetching only the
  device's rules over REST would take one query per policy and per prefix
  list, since netbox-bgp's id filters take one value. The new filter
  `netbox_bgp_graphql_to_rest` converts the answer to the REST shapes, so the
  other BGP filters are unchanged. GraphQL errors (which arrive with HTTP
  200) fail the play instead of reading as "no BGP sessions". A NetBox
  without the plugin still skips BGP. NetBox must have GraphQL enabled (the
  default). Dropping the old `run_once` block also fixes it being skipped
  for every host when the first host had no address-family BGP sessions.
- BGP: the NetBox read (GraphQL query, conversion, error check) is its own
  task file, `tasks/gather_netbox_bgp.yml`, included by `configure_bgp.yml`.
  It only reads NetBox, so other playbooks can run it with
  `include_role: tasks_from: gather_netbox_bgp` (the autotest BGP report
  does, to check the role's GraphQL path).

## [0.18.11] - 2026-11-17

### Fixed

- REST fact gathering: `aoscx_evpn_vlans_facts` and `aoscx_vni_facts` were
  queried at `depth=1`, which returns only URI references, so they never
  held the per-VLAN `rd` / route-targets or the VNI `vlan` / `state`. Both
  are now queried at `depth=2`. The EVPN queries are gated on
  `device_evpn` instead of `device_vxlan`.
- `rest_api_to_aoscx_vnis` resolves the `vlan`, `vrf` and `interface`
  references to plain values (`vlan` as an int) and defaults `type` to
  `vxlan_vni`, the type AOS-CX reports.

### Changed

- BGP: `aoscx_bgp_facts` now includes prefix lists and route-maps
  (`/system/prefix_lists` and `/system/route_maps` at depth 4), and only
  the entries the device is missing are pushed (new filter
  `get_bgp_policy_changes`). `bgp_neighbor_options` are compared against
  one `show running-config` fetch (new filter
  `get_missing_bgp_neighbor_options`), which the idempotent cleanup now
  reuses. Global `bfd` is skipped when the REST facts show it already
  enabled. A converged device skips these tasks instead of running them
  every time; prefix-list pushes report `changed`.

## [0.18.10] - 2026-11-17

### Added

- BGP: REST fact gathering (`aoscx_bgp_facts`, with
  `aoscx_gather_facts_rest_api: true`) for the router in each VRF, every
  neighbor and the global `bfd`. New filters: `rest_api_to_aoscx_bgp`,
  `build_bgp_desired_neighbors`, `get_bgp_neighbor_changes`,
  `get_bgp_redistribute_changes`.
- `bgp_ipv4_enabled` is declared in `defaults/main.yml` (`false`) and
  documented. It was read before but never declared.

### Changed

- BGP: with REST facts, neighbors and `redistribute` entries are compared
  with the device and only what differs is pushed, so a converged device
  reports `changed=0`. A neighbor line the switch rejects (for example a
  route-map that does not exist) is reported as `changed` on every run
  instead of being silently ignored. The router process push is skipped
  when ASN and router-id match. The per-attribute neighbor tasks (EVPN,
  IPv4 underlay, VRF iBGP/eBGP, send-community, route-maps, route
  reflector) are replaced by one push per neighbor. Without REST facts
  every neighbor is still pushed in full, as before.
- BGP idempotent mode with REST facts: stale neighbors are removed in every
  VRF on the device that has a BGP router (before: only the default VRF and
  VRFs with a NetBox session), IP neighbors only. It also removes
  route-reflector-client from iBGP neighbors that should not have it and
  route-maps from eBGP neighbors whose NetBox policy was removed.

### Fixed

- BGP: idempotent cleanup of stale `redistribute` entries and
  `bgp_neighbor_options` now works inside VRFs. AOS-CX prints a `!` line
  between the global `router bgp` section and each `vrf` section, and the
  running-config parser treated it as the end of `router bgp`, so nothing
  under a VRF was ever found or removed.

## [0.18.9] - 2026-11-16

### Added

- Port-access: each object collection under `port_access` (`classes`,
  `policies`, `lldp_groups`, `roles`, `device_profiles`) can be written as
  a dict keyed by object name instead of a list. NetBox merges that form
  across config contexts, so profiles can live in separate contexts, and
  a feature overlay (such as UBT `gateway_zone`) can extend a role defined
  elsewhere. Objects set to `null` are dropped. The list form keeps
  working. New filters: `port_access_normalize`,
  `port_access_missing_ubt_zones`.
- Port-access: configuration fails before pushing anything when a role's
  `gateway_zone` is not defined in the device's `ubt` config_context (for
  example a UBT overlay that reaches a CX 6000).

## [0.18.8] - 2026-11-14

### Fixed

- Static routes: `blackhole` routes are no longer re-pushed on every run
  and no longer show as drift. The REST API reports them as type
  `nullroute`, which `get_static_route_changes` compared literally against
  `blackhole` from NetBox.

### Changed

- Docs: `aoscx_configure_vlans_all` is documented as not supported when
  NetBox offers a device several VLANs with the same VID. The role still
  resolves the duplicates to one VLAN per VID, but the catalog does not
  decide which one is used.

## [0.18.7] - 2026-11-13

### Fixed

- VLANs: when NetBox offers several VLANs with the same VID to a device
  (e.g. two VLAN groups with overlapping scope), the role now keeps the one
  the device's interfaces reference instead of whichever NetBox listed last.
  Previously an unused duplicate could rename the switch VLAN and change its
  IGMP/voice settings, and the name flapped between runs. Unreferenced
  duplicates fall back to the lowest NetBox ID with a warning; interfaces
  referencing two different VLANs with one VID now fail the host with a
  clear message: the role cannot compensate when both duplicates are used
  on one device, so this must be fixed in NetBox (documented in
  `docs/VLAN_CHANGE_IDENTIFICATION_WORKFLOW.md`). New filter
  `resolve_duplicate_vlan_vids`.
- STP docs: `mstp_priority` is now documented as the AOS-CX priority step
  `0`–`15` (multiplied by 4096 on the device), not a multiple of 4096. The
  config_context example used `4096`, which the device rejects; it now uses `1`.

## [0.18.6] - 2026-11-09

### Added

- Port-access roles: optional `auth_mode` (`client-mode`, `device-mode`,
  `multi-domain`) renders `auth-mode <value>` on the role, on the device
  and in the generated starting config. The CLI spelling `auth-mode` is
  accepted as an alias. Compared against the role's REST `auth_mode` in
  the port-access diff when set.
- Port-access user roles: roles that no device-profile references (applied
  by ClearPass/RADIUS via `Aruba-User-Role`) are now read from
  `/system/port_access_roles` during REST fact gathering. They get the
  same change detection as device-profile roles instead of being pushed
  every run, and are removed by idempotent cleanup when deleted from
  NetBox. Documented in a new "User roles" section of
  `docs/PORT_ACCESS_CONFIGURATION.md`.

- User-based tunneling (UBT): new `ubt` config_context key renders
  `ubt-client-vlan` and `ubt zone <name> vrf <vrf>` blocks
  (`primary-controller ip`, `backup-controller ip`, `enable`), toggled by
  `aoscx_configure_ubt` (default `true`, skipped without a `ubt` context).
  Runs after VRFs and before port-access. New page
  `docs/UBT_CONFIGURATION.md`.
- Port-access roles: optional `gateway_zone` / `gateway_role` render
  `gateway-zone zone <zone> gateway-role <role>` (`gateway_role` defaults
  to the role name). Compared against the role's REST `gateway_zone` /
  `ubt_gateway_role` when set.
- `get_vlans_needing_changes` accepts `reserved_vids`: VLANs owned by
  another feature are never created or cleaned up. The UBT client VLAN is
  passed in, so idempotent VLAN cleanup leaves it alone.

### Changed

- Port-access idempotent cleanup now considers every role the switch
  reports with `origin: local`, not just roles attached to a
  device-profile. A local role configured outside NetBox is removed in
  idempotent mode; add it to `port_access.roles` to keep it. Roles
  downloaded from ClearPass or built from RADIUS attributes are never
  compared or removed.
- Port-access role comparison accepts VLAN references in any REST shape
  (plain ID, URI, expanded object or dict keyed by ID) for `vlan_tag` and
  `vlan_trunks`.

## [0.18.5] - 2026-11-04

### Added

- Port-access policies: optional `port_access.classes` and
  `port_access.policies` lists in config_context, plus an optional
  `associate_policy` on `port_access.roles`. Renders
  `class ip|ipv6 <name>`, `port-access policy <name>` and
  `associate policy <name>` (on the device and in the generated starting
  config). All three are optional, so existing `port_access` contexts
  behave exactly as before. A role's `associate_policy` is compared
  against the device's `in_policy` in the REST diff; classes and policies
  rely on `aoscx_config` running-config matching for idempotency and are
  not removed by idempotent cleanup.

### Fixed

- Port-access roles: `vlan_trunk_allowed` is now pushed in the range form
  AOS-CX prints in running-config (`1,101,102,201,202` becomes
  `1,101-102,201-202`, via `parse_vlan_id_spec | collapse_vlan_list`).
  Before, whenever a role was pushed, the `vlan trunk allowed` line was
  sent again even though the VLANs were unchanged. The generated
  starting config (`port_access.j2`) uses the same form.

## [0.18.4] - 2026-11-02

### Added

- `aoscx_default_gateway_device_roles`: list of NetBox device roles managed
  through the default VRF. These devices get the `ip route 0.0.0.0/0`
  default gateway derived from `primary_ip4` and `ssh server vrf default` /
  `https-server vrf default`, both on the device and in the generated
  starting config (`gateway.j2`, `system.j2`, `https.j2`). Defaults to
  `[access-switch]`, so behaviour is unchanged unless you set it
  ([#101](https://github.com/aopdal/ansible-role-aruba-cx-switch/issues/101)).
- `get_server_vrfs` filter: optional fourth argument `default_vrf_roles`
  (defaults to `["access-switch"]`).

## [0.18.3] - 2026-11-02

### Fixed

- NTP: when `ntp_vrf` names a VRF the device does not have (for example
  `mgmt` on a CX 6000/6100 without an out-of-band port), the `ntp vrf` line
  is now skipped with a message instead of failing the CLI push. NTP servers
  and `ntp enable` are still configured, and NTP uses the default VRF. Uses
  the same available-VRF check as DNS (`get_available_vrfs`).

## [0.18.2] - 2026-11-01

### Added

- Shared Claude Code skills in `.claude/skills/` (`add-feature`,
  `add-filter`, `pre-pr-check`, `release`) so contributors using Claude
  Code follow the same workflows. `.gitignore` now commits only
  `.claude/skills/`; local Claude settings and worktrees stay ignored.
- `get_available_vrfs` filter: VRFs that exist (or will exist) on a device.

### Fixed

- DNS: config-context VRFs the device does not have (in `dns_name_servers`
  or `dns_vrf`) are now skipped with a message instead of failing the play
  with `VRF <name> doesn't exist.` This lets one DNS config context be shared
  across devices with different VRFs.

### Security

- Raised the `pylint` minimum in `requirements-test.txt` to `>=4.0.9`
  (CVE-2026-114608) and the pre-commit `pylint` hook from `v3.0.3` to
  `v4.0.9`. Run `pre-commit install --install-hooks` (or
  `make pre-commit-setup`) to pick up the new hook version.

## [0.18.1] - 2026-10-25

### Added

- `make install-trivy` installs the trivy version pinned in the Security
  workflow to `~/.local/bin` (works in the dev container), verifying the
  release checksum (`testing-scripts/install_trivy.sh`). `make audit-repo`
  now points to it when trivy is missing instead of failing with
  `trivy: No such file or directory`.

### Changed

- The devcontainer is built from the official `python:3.12-slim` image
  instead of `mcr.microsoft.com/devcontainers/python:3.12`, with the
  `common-utils` feature for the `vscode` user. The base image carries 170
  known vulnerabilities (0 critical) instead of 4331 (18 critical). The
  preinstalled pipx tools (black, pylint, flake8, ...) are gone; the ones the
  project uses come from `requirements-test.txt`. Rebuild the container to
  pick this up.

### Removed

- Node.js and npm from the devcontainer image. Nothing in the role, its
  tests or its tooling uses them; dropping them shrinks the image and its
  vulnerability surface.

### Fixed

- `make` targets no longer create an empty `.venv/` in the dev container.
  A new `USE_VENV` Makefile switch (default `1`) is set to `0` in the
  container image, so targets run in the container's Python, where
  `post-create.sh` installs the requirements. This also fixes `make audit`
  in the container, whose minimum-version check ran in the empty venv and
  could not import `packaging`. `make USE_VENV=0 <target>` works for any
  self-managed environment.

## [0.18.0] - 2026-10-24

### Added

- HPE Aruba Networking Central connection (`hpe-anw-central`) per device:
  devices with the NetBox device tag `hpe-anw-central-mon`
  (`aoscx_central_monitor_tag`) get the connection enabled; in
  `aoscx_idempotent_mode`, devices without it get it disabled. Toggle with
  `aoscx_configure_central` (default `true`), tag `central`. Current state is
  read from REST facts (`/system/hpe_anw_central`, new
  `aoscx_central_facts`) or the running-config. The ZTP starting config
  (`templates/system.j2`) renders `enable` for tagged devices. See
  [CENTRAL_CONFIGURATION.md](docs/CENTRAL_CONFIGURATION.md).
- Documentation is published to GitHub Pages at
  <https://aopdal.github.io/ansible-role-aruba-cx-switch/> by the
  `deploy-docs` workflow, alongside the existing self-hosted server. The
  site is built once and deployed by two independent jobs
  (`deploy-pages`, `deploy-server`). `site_url` is set to the GitHub Pages
  URL.
- `make audit` checks Python dependencies for known vulnerabilities with
  `pip-audit`, both at the newest versions the requirements allow and at the
  declared minimum versions (`testing-scripts/requirement_floors.py`).
  `make audit-repo` runs a trivy misconfiguration and secret scan.
- `Security` workflow running the same checks on pull requests, pushes to
  `main` and weekly, plus an informational scan of the devcontainer image.
- Dependabot for GitHub Actions and devcontainer features.
- [Security and dependency checks](docs/SECURITY.md) page describing what the
  project checks and what users are responsible for.

### Changed

- `ansible-lint` in `requirements.txt` now has the same `>=6.22.0` floor as
  `requirements-test.txt`.
- `pynetbox` floor in `requirements-test.txt` corrected from the never-released
  `7.3.0` to `7.3.3`.
- Molecule runs on Ubuntu 26.04 and 24.04 in CI (Ubuntu 22.04 dropped);
  `ubuntu2604` is the new local default for `MOLECULE_DISTRO`.
- `.devcontainer/Dockerfile` moves from Node.js 20 (end-of-life) to Node.js 24
  LTS, installs it with `--no-install-recommends`
  and now upgrades what the upstream base image ships: Debian packages
  (`apt-get upgrade`), npm (to 11.x), pip, GitPython and the base image's
  pipx tools. This clears 89 of 92 fixable HIGH/CRITICAL CVEs in the image;
  the remaining three are copies bundled inside pip.

- Documentation site migrated from MkDocs + Material to
  [Zensical](https://zensical.org/). Configuration moved from `mkdocs.yml`
  to `zensical.toml`; `make docs-serve` / `make docs-build` and the docs
  deploy workflow now run `zensical`. `requirements-docs.txt` pins
  `zensical==0.0.71`. Mermaid diagrams are rendered natively, so the
  bundled Mermaid 10 script and `docs/javascripts/mermaid-init.js` were
  removed. Pages no longer show git-based "last updated" dates (the
  `git-revision-date-localized` plugin has no Zensical equivalent yet).

### Security

- Raised minimum Python dependency versions past known vulnerabilities:
  `ansible-core>=2.19.11` (PYSEC-2026-3458), `requests>=2.33.0`,
  `paramiko>=5.0.0` (versions up to 4.0.0 allow SHA-1 RSA signatures,
  PYSEC-2026-2858), and in `requirements-test.txt` `jinja2>=3.1.6`,
  `pytest>=9.0.3`, `black>=26.10.1`. Environments that already run current
  versions are unaffected; older ones are upgraded by
  `pip install -U -r requirements.txt`.

## [0.17.1] - 2026-10-16

### Added

- `docs/VRF_CONFIGURATION.md`: which VRFs are configured, how RD and route
  targets map from NetBox (including the route target `address_family`
  custom field), change detection, route target cleanup, and known
  limitations. Linked from the docs index, the mkdocs nav, and the NetBox
  custom field reference.

### Changed

- `aoscx_rest_host`, `aoscx_rest_user` and `aoscx_rest_password` are now
  declared in `defaults/main.yml` (defaulting to `ansible_host`,
  `ansible_user`, `ansible_password`, as before) instead of only in a
  comment. No behaviour change.
- Documentation: README "Role Variables" now lists every declared variable;
  CLAUDE.md's task-order section and dependency table match
  `tasks/main.yml` (hostname, access-switch default gateway, VRF change
  identification, STP, port-access, virtual-interface cleanup, interface
  split); `nb_choice_value` is documented and internal helpers are marked
  as such in `docs/filter_plugins/utils.md`; links from `docs/` to source
  files were turned into code spans (README links now go to `index.md`),
  so `mkdocs build --strict` passes.
- Interface change lists (`_ip_changes.ipv4_to_add`, `ipv6_to_add`,
  `ipv6_to_remove`, anycast and link-local lists, L2 `vlans_to_add` /
  `vlans_to_remove`) are now sorted, so `-v` output and pushed `no ...`
  lines come out in the same order on every run. Which interfaces and
  addresses are flagged is unchanged.

### Removed

- `docs/CODE_AUDIT.md`. Its one open finding (F6, a second `FilterModule`
  in `filter_plugins/rest_api_transforms.py`) is a known, harmless layout
  choice; references to its findings in code comments, tests and docs were
  replaced with self-contained explanations.

### Fixed

- Idempotent mode (`aoscx_idempotent_mode: true`) dropped some L2 trunk
  changes it had detected. The most visible case was switching a trunk from
  native-untagged to native-tagged (NetBox `tagged` or `tagged-all` with no
  untagged VLAN): the change was found but the interface was never
  reconfigured. `tasks/configure_l2_interfaces.yml` narrowed
  `interface_changes.l2` a second time with `get_interfaces_needing_changes`,
  which has narrower rules. Interfaces to configure now come from
  `interface_changes.l2` in idempotent mode too, the same as standard mode,
  and `get_interfaces_needing_changes` only builds the VLAN-removal cleanup
  list. No filter was changed. `aoscx_force_l2_config` is no longer needed
  as a workaround for this case. See `docs/L2_INTERFACE_MODES.md`.
- L2 interfaces (physical, LAG, MCLAG) set to access VLAN 1 in NetBox were
  flagged for configuration on every run, which the previous fix made visible
  as a LAG with nothing to change. AOS-CX doesn't report the default
  `vlan access 1`: REST returns `vlan_mode`/`vlan_tag` as null. Change
  detection now treats an interface with no VLAN mode, tag or trunks and
  `routing: false` as access VLAN 1. If `routing` is missing or true, the
  previous behaviour is kept. See `docs/L2_INTERFACE_MODES.md`.
- MTU change detection compared the wrong device field, so interfaces with
  an MTU set in NetBox were flagged on every run. Seen on an 8360 as LAGs
  re-pushed with `no shutdown` / `lacp mode active`. Physical ports are now
  compared against `user_config.mtu`, where `mtu` is stored; the top-level
  `mtu` reported 9500 with `mtu 9198` configured. VLAN SVIs, loopbacks,
  sub-interfaces and routed LAGs are compared against `ip_mtu`, which is now
  part of the REST interface query. L2 LAGs aren't compared, since the role
  never pushes an MTU on them. A routed LAG with a real `ip mtu` mismatch now
  also gets the change pushed by the L3 step, which previously ignored
  MTU-only changes on LAGs. If a field wasn't gathered, the top-level `mtu`
  is compared as before. See `docs/FACT_GATHERING.md`.

## [0.17.0] - 2026-10-08

### Added

- Interface split (breakout) from the NetBox 4.7 interface `channels`
  field: a port with `channels: 4` gets `split 4`, and its children
  (`1/1/18:1` ...) are configured as normal physical interfaces. The split
  runs first in the physical interface step, is compared against the
  device (no change on rerun), and never removes a split. With REST fact
  gathering the split state comes from a separate, failure-tolerant
  `/system/interfaces` query (`split_admin_status`, `split_children`,
  `split_parent`, stored as `aoscx_interface_split_facts`), which also
  skips ports that cannot be split with a warning; otherwise from the
  running-config. NetBox
  4.6 (no `channels` field) is unaffected. New variable
  `aoscx_configure_interface_split` (default `true`), new filter
  `get_interfaces_to_split`, template support in `int_phys.j2`. See
  `docs/INTERFACE_SPLIT.md`.

### Fixed

- Split children (physical interfaces with a NetBox `parent`, e.g.
  `1/1/18:1`) were treated as dot1q sub-interfaces: `int_phys.j2` rendered
  `encapsulation dot1q` and dropped their MTU, and L3 change detection ran
  the sub-interface encapsulation check on them. Only `virtual`
  interfaces with a parent are now treated as sub-interfaces.

## [0.16.1] - 2026-10-06

### Added

- SNMP in the generated template config (`templates/snmp.j2`, included in
  `aoscx.j2` after `interface vxlan 1` and before `vsx`): agent VRF,
  system location/contact and SNMPv3 users, using the same variables and
  filters as `configure_snmp.yml`. A warning is shown when SNMPv3 users with
  plaintext passphrases are written to the generated file.
- New filter `get_snmpv3_plaintext_users`: names of SNMPv3 users whose
  passphrases are not `encrypted: true`.

### Changed

- Documentation: the `snmp` tag is now listed in the README tag reference
  and `docs/BASE_CONFIGURATION.md`, and the docs note that tags are
  case-sensitive (`--tags SNMP` silently matches nothing).
- Documentation: `docs/SNMP_CONFIGURATION.md` explains that a whole-file
  vault is printed in cleartext by `ansible-inventory` and recommends
  `encrypt_string` per secret instead (linked from the OSPF docs).

## [0.16.0] - 2026-09-30

### Added

- New filter `nb_choice_value` (`netbox_filters_lib/utils.py`): returns the
  plain value of a NetBox choice field whether NetBox serialises it as a bare
  string (<= 4.6) or as a `{value, label}` dict (4.7+).

### Fixed

- NetBox 4.7 compatibility: NetBox 4.7 returns select-type custom fields as
  `{"value": ..., "label": ...}` instead of a bare string. The role read
  `if_ip_ospf_network` (interface), `if_persona` (interface) and
  `address_family` (route target) as strings, so on 4.7 OSPF network-type
  change detection broke (`group_interface_ips` raised on `.replace()` of a
  dict, and `configure_ospf.yml` would build `ip ospf network {'value': ...}`),
  route targets all fell back to `ipv4` in `build_vrf_rt_config`, and the
  `vrf.j2` / `int_phys.j2` / `_macros_interface.j2` starting-config templates
  dropped or mis-rendered these fields. All read sites now go through
  `nb_choice_value`, so NetBox 4.6 and 4.7 are both supported. netbox-bgp
  0.20.x needed no change (its choice fields were already dicts).

## [0.15.1] - 2026-09-29

### Changed

- ssh/https-server VRFs (`aoscx_configure_access_switch_server_vrfs`, and
  the `system.j2` / `https.j2` starting-config templates): besides `mgmt`,
  and `default` on `access-switch` devices, `ssh server vrf` /
  `https-server vrf` are now also configured for the in-band management VRF
  (the VRF of the interface carrying `primary_ip4`, when that is not the
  `mgmt` port), so in-band managed devices of any role stay reachable. The
  task now runs after VRF configuration, as the in-band VRF can be a user
  VRF. New filters `resolve_mgmt_vrf` and `get_server_vrfs`
  (`netbox_filters_lib/mgmt_vrf.py`). See docs/BASE_CONFIGURATION.md.

### Fixed

- SNMP: `snmp_vrf: auto` picked the `mgmt` VRF on switches without an
  out-of-band port (e.g. CX 6000) when the in-band management SVI (`vlan1`)
  is flagged `mgmt_only` in NetBox, pushing `snmp-server vrf mgmt` for a VRF
  that does not exist. The management VRF is now the VRF of the interface
  carrying `primary_ip4`: `mgmt` only for the interface named `mgmt`,
  otherwise the interface's NetBox VRF or `default`.

## [0.15.0] - 2026-09-28

### Added

- SNMP: new `snmp` feature (tags `snmp` + `services`, runs after VRFs)
  configuring `snmp-server vrf`, `system-location`, `system-contact` and
  SNMPv3 users from group_vars (`snmp_vrf`, `snmp_system_location`,
  `snmp_system_contact`, `snmpv3_users`, `snmpv3_user_keys`). The agent VRF
  is auto-detected (`mgmt` when the device is managed via the dedicated mgmt
  port, `default` for in-band management), and the system location defaults
  to `<site>/<location>` from NetBox. SNMPv3 secrets follow the OSPF MD5 key
  pattern: vaulted, with `encrypted: true` ciphertext being idempotent. Skipped
  unless SNMP variables are set. With REST fact gathering, SNMP state is read
  from the REST API (`aoscx_snmp_facts`) and only differences are pushed;
  with `aoscx_idempotent_mode: true` SNMPv3 users, agent VRFs, location and
  contact not in the variables are removed. See docs/SNMP_CONFIGURATION.md.
  **Note for idempotent-mode users:** with no SNMP variables set, idempotent
  mode now removes all SNMP config from the device. Set
  `aoscx_configure_snmp: false` if SNMP is managed outside this role.

### Fixed

- REST API fact gathering (`aoscx_gather_facts_rest_api: true`) now works
  under `--check`. The session login POST was skipped in check mode, so every
  later REST query failed with `'dict object' has no attribute
  'cookies_string'`. All REST calls in `gather_facts_rest_api.yml` are
  read-only and now set `check_mode: false`.
- VLANs: switch-owned internal VLANs (REST `type: internal`, e.g. VLAN 7167
  on 8360 or VLANs inside `system internal-vlan-range` on 6200) are now
  ignored by VLAN change identification, so idempotent cleanup never tries
  to delete them. Previously only the 1-4094 range check protected them,
  which did not cover internal VLANs allocated inside that range.

## [0.14.12] - 2026-09-25

### Fixed

- BGP router id taken from custom field - device_bgp_routerid
- BGP: iBGP VRF sessions (`bgp_vrf_sessions` — every non-default-VRF session,
  plus default-VRF sessions when `device_vxlan` is not true) now get
  `neighbor <remote_address> update-source <local_address>`, sourcing the
  session from the session's own peering address (typically loopback0)
  instead of whatever interface the device's route to the neighbor happens
  to egress through. Previously only EVPN/underlay neighbors got
  `update-source`; plain iBGP VRF/default-VRF sessions did not. eBGP VRF
  sessions are unaffected (directly connected by convention). See
  [docs/BGP_CONFIGURATION.md](docs/BGP_CONFIGURATION.md#ibgp-vs-ebgp-detection).
- BGP: route reflector configuration for a `spine`/`route-reflector`/`rr`
  device role is now generic across address families and VRFs, instead of
  only covering IPv4 sessions in the default VRF. Previously the
  address-family route-reflector-client task looped over the raw,
  unenriched session list — it never entered `vrf <name>` context for
  non-default-VRF sessions (pushing `route-reflector-client` into the wrong
  context) and never handled IPv6 or non-default VRFs at all. It now loops
  over the same `bgp_vrf_sessions` group used for VRF/address-family
  neighbor configuration (every non-default-VRF session, plus default-VRF
  sessions when `device_vxlan` is not true), applies
  `route-reflector-client` under the correct `address-family
  ipv4/ipv6 unicast` and `vrf <name>` context, and is restricted to iBGP
  sessions only (`route-reflector-client` has no meaning for eBGP). This
  makes route reflection work for plain iBGP in the default VRF without
  EVPN/VXLAN, not just spines that are part of an EVPN/VXLAN fabric. See
  [docs/BGP_CONFIGURATION.md](docs/BGP_CONFIGURATION.md#route-reflector-configuration).

## [0.14.11] - 2026-09-22

### Fixed

- VSX for EVPN VXLAN, recomended setting for split recovery is enabled

## [0.14.10] - 2026-09-20

### Added

- BGP: default-VRF sessions on a device without VXLAN (`device_vxlan` false
  or unset) are now configured as address-family-based eBGP/iBGP neighbors —
  same handling as VRF BGP sessions (`next-hop-self` for iBGP, import/export
  route-maps for eBGP, address family derived from the IP address) but
  without the `vrf <name>` / `exit-vrf` wrapper. Previously, default-VRF
  sessions were only ever configured as EVPN/L2VPN overlay neighbors,
  regardless of whether the device ran VXLAN. See
  [docs/BGP_CONFIGURATION.md](docs/BGP_CONFIGURATION.md#vrf-bgp-sessions-and-routing-policies).

### Fixed

- Adding/changing `mtu` in NetBox for an interface that had never had an
  explicit `ip mtu`/`mtu` pushed to the device before was silently ignored.
  `get_interfaces_needing_config_changes()`
  (`netbox_filters_lib/interface_change_detection.py`) guarded the MTU
  comparison with `if device_mtu and ...` for both physical/LAG and virtual
  (VLAN SVI/loopback/sub-interface) interfaces; when the device had never
  had an MTU explicitly configured, facts report `mtu` as `None`, which
  made the guard short-circuit to `False` and skip the comparison entirely
  - `_ip_changes.mtu_change` was never set, and the interface was never
  pulled into the L3 config push. A missing/falsy device MTU is now treated
  as `0` for comparison purposes, so it correctly compares as a mismatch
  against any NetBox-specified MTU. See
  [docs/FILTER_PLUGINS.md](docs/FILTER_PLUGINS.md#l3-interface-ip-address-idempotency).

- Removing a physical interface's LAG assignment in NetBox was never
  propagated to the device — the interface stayed a LAG member forever,
  and `assign_interfaces_to_lag.yml` only ever pushed `lag <n>` to add a
  member, never `no lag <n>` to remove one. Root cause was in
  `get_interfaces_needing_config_changes()`
  (`netbox_filters_lib/interface_change_detection.py`): the LAG-membership
  comparison (including an existing "should not be in LAG but is" branch)
  was nested entirely inside `if nb_lag and isinstance(nb_lag, dict)`, but
  clearing an interface's `lag` field in NetBox makes it `None`, not an
  empty dict — so the whole comparison block, and that branch with it,
  never ran for the one case it needed to handle. The comparison against
  device state now runs unconditionally, and a new `_lag_removal` flag /
  `lag_removals` category (parallel to `lag_members`, but deliberately not
  treated as an active member for `l2`/`l3` categorization purposes, since
  a departing interface still needs its own standalone config) is
  consumed by a new task in `assign_interfaces_to_lag.yml` that pushes
  `no lag <n>`. `tasks/main.yml`'s gate on running
  `assign_interfaces_to_lag.yml` at all is also updated — it previously
  only fired when at least one NetBox interface still had a `lag`
  assignment defined, which excluded a run where every remaining LAG
  member is being removed. See
  [docs/FILTER_PLUGINS.md](docs/FILTER_PLUGINS.md#interface_change_detectionpy-change-detection).

## [0.14.9] - 2026-09-10

### Fixed

- `configure_port_access_role.yml` failed on any run where a port-access
  role's device-side state wasn't already known — a brand new role being
  pushed for the first time, or `aoscx_gather_facts_rest_api` disabled —
  with `Finalization of task args for 'arubanetworks.aoscx.aoscx_config'
  failed: ... object of type 'dict' has no attribute 'description'`. The
  0.14.8 `no description` removal fix compared against
  `_pa_role_current.description` using dot-attribute access; when the role
  wasn't found in `aoscx_port_access_facts` (or the facts were unset),
  `_pa_role_current` fell back to a literal `{}`, and ansible-core 2.19's
  stricter argument-finalization step raises `AttributeError` on that bare
  dict instead of the classic Jinja `Undefined`-on-missing-attribute
  fallback. Switched to `_pa_role_current.get('description')` (the
  dict-method form already used everywhere else in this codebase for the
  same reason), which works identically whether the dict is empty or
  populated.

## [0.14.8] - 2026-09-10

### Fixed

- Removing a port-access role's `description` from NetBox left the stale
  `description ...` line on the device forever. `port_access_diff`
  correctly detected the mismatch and re-pushed the role, but
  `configure_port_access_role.yml` only ever emitted a `description` line
  when `pa_role.description` was defined — with it removed, no line (add
  or remove) was generated at all, and `aoscx_config`'s `match: line`
  never deletes a device line that isn't in the desired list on its own.
  The role task now compares against `aoscx_port_access_facts` and emits
  `no description` when the device still has one but NetBox no longer
  does. Requires `aoscx_gather_facts_rest_api: true` for the device-side
  comparison; see
  [docs/PORT_ACCESS_CONFIGURATION.md](docs/PORT_ACCESS_CONFIGURATION.md#removing-a-role-attribute-eg-description).
  The same gap still exists for `poe_priority`/`trust_mode`/the VLAN
  attributes (documented as a known limitation, not yet fixed — see that
  same doc section).

## [0.14.7] - 2026-09-08

### Fixed

- `cleanup_evpn.yml` / `cleanup_vxlan.yml` failed to remove the VNI and its
  VLAN-to-VNI mapping when a VLAN scheduled for deletion had already been
  deleted from NetBox outright (rather than just unassigned from the
  device). Both tasks looked up the VNI via
  `vlan.l2vpn_termination.l2vpn.identifier` on NetBox's `vlans` list, but a
  fully-deleted NetBox VLAN is also absent from that list, so the lookup
  silently found nothing and no `no vlan` / `no vni` commands were ever
  generated — `cleanup_vlans.yml` would still delete the VLAN itself,
  leaving the VNI orphaned under `interface vxlan 1` and EVPN indefinitely.
  Both tasks now run `show evpn evi` themselves and match the
  device-reported VNI-to-VLAN mappings (via the new
  `get_evpn_vxlan_cleanup_items` filter) against
  `vlan_changes.vlans_to_delete`, so cleanup no longer depends on NetBox
  still remembering the L2VPN termination for a VLAN it has already
  forgotten. See
  [docs/EVPN_VXLAN_CONFIGURATION.md](docs/EVPN_VXLAN_CONFIGURATION.md#cleanup-filter-logic).
- `cleanup_vxlan.yml` still left a "bare" VNI (a `vni X` shell with no
  `vlan` mapped under it at all) behind indefinitely, even after the fix
  above: AOS-CX auto-detaches a VLAN from its VNI mapping the moment that
  VLAN is deleted from global config, and once the VLAN is gone the VNI no
  longer appears in `show evpn evi` either (there's no VLAN left to form
  an EVI), so it was invisible to the device-truth lookup added above.
  `cleanup_vxlan.yml` now also runs `show running-config` and removes any
  VNI under `interface vxlan 1` with no VLAN mapped (via the new
  `get_stale_vxlan_vnis` filter), unconditionally — `configure_vxlan.yml`
  always runs first in the same play, so any VNI still bare by the time
  cleanup runs cannot be a legitimate in-progress mapping. See
  [docs/EVPN_VXLAN_CONFIGURATION.md](docs/EVPN_VXLAN_CONFIGURATION.md#cleanup-filter-logic).

## [0.14.6] - 2026-09-04

### Fixed

- The 0.14.5 fix above (`user_config`/`forwarding_state` now queried and
  fed into `_get_device_enabled_state()`) made enabled-state comparisons
  actually run for the first time, and that surfaced a pre-existing flaw
  in `forwarding_state.enablement` as an admin-state fallback: it reflects
  *operational* forwarding readiness (is the interface actually passing
  traffic right now), not admin-configured intent, and the two diverge
  exactly when it matters — a disconnected physical port that NetBox
  wants explicitly shut down already reads `enablement: false` from
  having no link, so comparing against it would never detect the missing
  `shutdown` and silently leave the interface administratively up
  forever; conversely, a VLAN SVI or routed sub-interface that's correctly
  "no shutdown" (matching NetBox `enabled: true`) also reads
  `enablement: false` whenever nothing is connected on the other end,
  which was wrongly reported as drift. Both were observed in practice —
  one a false negative that never self-corrects, the other a false
  positive that never stops re-triggering. `_get_device_enabled_state()`
  (`netbox_filters_lib/interface_change_detection.py`) no longer consults
  `forwarding_state.enablement` at all, for any interface type — only
  `user_config.admin`, falling back to `admin`/`admin_state`, both of
  which reflect configured intent rather than link/traffic status.
  `forwarding_state` is no longer requested from the REST API
  (`tasks/gather_facts_rest_api.yml`) or passed through by
  `rest_api_to_aoscx_interfaces()` (`filter_plugins/rest_api_transforms.py`)
  either, since nothing consumes it any more. See
  [docs/FILTER_PLUGINS.md](docs/FILTER_PLUGINS.md#admin-state-detection).
- The fix above introduced its own false positive: `rest_api_to_aoscx_interfaces()`
  (`filter_plugins/rest_api_transforms.py`) defaulted the `admin` field to
  `"up"` whenever both `admin_state` and `admin` were missing/null in the
  raw REST response — which, on real devices, has been observed to happen
  regardless of an interface's *actual* admin state, disabled interfaces
  included. `_get_device_enabled_state()`
  (`netbox_filters_lib/interface_change_detection.py`) relies on that
  field being `None` specifically to mean "unknown, skip the comparison"
  when neither it nor `user_config.admin` is usable; once it started
  defaulting to `"up"` instead, every interface whose device state was
  genuinely unknown was confidently reported as up — producing false
  `enabled_change`/DRIFT for physical interfaces that were correctly
  disabled in NetBox (surfaced by multiple consecutive disabled spare
  ports on one lab host all flagging DRIFT in the same `autotest-aoscx`
  verification run). The `"up"` default is removed; `admin` now stays
  `None` when genuinely unavailable, restoring the "unknown state is
  never reported as drift" behavior. See
  [docs/filter_plugins/rest_api_transforms.md](docs/filter_plugins/rest_api_transforms.md).

## [0.14.5] - 2026-09-04

### Fixed

- Disabling a VLAN SVI with Active Gateway (anycast) configured, via the
  0.14.4 fix above, still didn't shut the interface down. The CLI
  `shutdown` command triggers an interactive confirmation prompt on
  AOS-CX for such interfaces:
  ```
  ao-01(config-if-vlan)# shut
  Warning: Disabling an interface used by Active Gateway can result in
  traffic loss on other interfaces.

  Continue (y/n)?
  ```
  `aoscx_config` (`network_cli`) has no way to answer that prompt, so the
  command silently never took effect and the interface stayed enabled
  regardless of NetBox. VLAN SVI/sub-interface enabled-state changes are
  now pushed via `aoscx_interface` (REST) directly from
  `tasks/configure_l3_interfaces.yml` instead of a `shutdown`/
  `no shutdown` line in `build_l3_config_lines()`
  (`netbox_filters_lib/l3_config_helpers.py`) — REST has no interactive
  prompt, and this is the same approach physical/LAG interfaces already
  use for their own enabled-state changes. The physical/LAG `routing`
  reassertion added in 0.14.4 is unaffected — Active Gateway is an
  SVI-only AOS-CX feature and cannot be configured on a physical or LAG
  interface. See
  [docs/FILTER_PLUGINS.md](docs/FILTER_PLUGINS.md#l3-interface-ip-address-idempotency).
- The VLAN SVI/sub-interface enabled-state fix above never actually fired
  when `aoscx_gather_facts_rest_api: true`: the REST API interface query
  only requested `admin`, and that field has been observed to come back
  `null` for interfaces that are demonstrably up (LAG members, VLAN SVIs)
  — it is not a reliable indicator by itself on AOS-CX. With no other
  field to fall back to, `_get_device_enabled_state()`
  (`netbox_filters_lib/interface_change_detection.py`) always returned
  `None` (device state unknown), so `enabled_change` was never flagged for
  *any* interface — physical/LAG included, not just VLAN SVIs — and every
  enabled-state comparison silently no-opped. `user_config` and
  `forwarding_state` are now requested alongside `admin`
  (`tasks/gather_facts_rest_api.yml`) and passed through unchanged by
  `rest_api_to_aoscx_interfaces()`
  (`filter_plugins/rest_api_transforms.py`), which is what
  `_get_device_enabled_state()` actually prefers
  (`user_config.admin`, then `forwarding_state.enablement`, falling back
  to `admin`/`admin_state` only as a last resort). Also fixed a related
  fallback bug in the same function: `intf_data.get("admin", "up")` never
  applied its `"up"` default when `admin` was present-but-`null`, since
  `dict.get(key, default)` only falls back when the key is missing, not
  when its value is `None`.

## [0.14.4] - 2026-09-02

### Fixed

- VLAN SVI and sub-interface `enabled` state (NetBox `enabled: true`/`false`,
  pushed as `no shutdown`/`shutdown`) was never checked or reconfigured
  after interface creation. `get_interfaces_needing_config_changes()`
  (`netbox_filters_lib/interface_change_detection.py`) explicitly skipped
  the admin-state comparison for all `type: virtual` interfaces (VLAN SVIs,
  loopbacks, sub-interfaces), so disabling/re-enabling an already-existing
  VLAN interface or sub-interface in NetBox was silently ignored on
  subsequent runs — only the one-time `aoscx_interface` creation task
  (`tasks/configure_l3_interfaces.yml`) ever applied it, and only when the
  interface didn't already exist on the device. Change detection now
  compares `enabled` for VLAN SVIs and sub-interfaces (setting
  `_ip_changes.enabled_change`, consumed by
  `group_interface_ips()`/`build_l3_config_lines()` in
  `netbox_filters_lib/l3_config_helpers.py` to emit `shutdown`/
  `no shutdown` alongside the rest of the L3 config push). Loopback
  interfaces are intentionally excluded — AOS-CX loopbacks don't support
  admin shutdown. See
  [docs/FILTER_PLUGINS.md](docs/FILTER_PLUGINS.md#l3-interface-ip-address-idempotency).

- Same gap as above for MTU on virtual interfaces: `mtu` on a VLAN SVI,
  loopback, or sub-interface was never compared against the device, so
  changing an existing virtual interface's MTU in NetBox (with nothing else
  about it changing) was silently ignored — `get_interfaces_needing_config_changes()`
  skipped the MTU check entirely for `type: virtual` interfaces, even though
  `build_l3_config_lines()` already emits `ip mtu <mtu>` unconditionally for
  every interface type. Change detection now compares `mtu` for all virtual
  interfaces, including loopbacks (unlike the enabled-state fix above, MTU
  has no loopback exception — AOS-CX loopbacks do support `ip mtu`), setting
  `_ip_changes.mtu_change` to pull the interface into the L3 config push. See
  [docs/FILTER_PLUGINS.md](docs/FILTER_PLUGINS.md#l3-interface-ip-address-idempotency).

- Routed physical/LAG interfaces disabled in NetBox (`enabled: false`) could
  come back up on the device even though `configure_physical_interfaces.yml`/
  `configure_lag_interfaces.yml` had already correctly pushed `shutdown` for
  them earlier in the same run. Root cause: whenever an interface's L3
  config also needs pushing in that same run (e.g. `routing` isn't yet
  applied - observed after the earlier admin-disable step itself, but this
  can happen for any reason `routing` ends up missing), AOS-CX has been
  observed to reset the interface's admin-shutdown state back to enabled as
  a side effect of (re)applying `routing` - and `build_l3_config_lines()`
  (`netbox_filters_lib/l3_config_helpers.py`) never re-asserted admin state
  afterwards, since physical/LAG enabled-state was assumed fully handled by
  the earlier physical/LAG-stage tasks (see `tasks/main.yml` ordering:
  physical/LAG interface config runs before L3 config). `routing` is now
  immediately followed by a `no shutdown`/`shutdown` line reflecting the
  interface's NetBox `enabled` state, deliberately duplicating what the
  earlier stage already pushed; `aoscx_config` only actually sends it when
  the device disagrees, so this is a no-op in the common case where
  `routing` didn't reset anything. See
  [docs/FILTER_PLUGINS.md](docs/FILTER_PLUGINS.md#l3-interface-ip-address-idempotency).

## [0.14.3] - 2026-08-31

### Fixed

- OSPF interface config (area/network-type/authentication/passive) was
  never reconfigured when an interface's VRF changed, if the interface's
  OSPF settings were already correct per the pre-run facts snapshot.
  Moving an interface to a different VRF clears its OSPF registration on
  AOS-CX, the same way it clears L3/IP addressing (already handled
  correctly for addressing via `_ip_changes.vrf_change` in
  `compute_l3_ip_changes()`/`should_add_interface_ip()` - this fix brings
  OSPF interface config in line with that existing behavior), but
  `identify_ospf_changes.yml`/`get_ospf_interface_changes()`
  (`netbox_filters_lib/ospf_filters.py`) compared only against
  `aoscx_ospf_interface_facts`/`aoscx_ospf_router_facts` gathered once at
  the start of the run, before this run's `vrf attach` push - so an
  interface already correctly registered in its OSPF area *before* the
  VRF move was wrongly left in `no_changes` and never reconfigured after
  losing that registration. `identify_ospf_changes.yml` now looks up
  which interfaces have `_ip_changes.vrf_change` set (from
  `identify_interface_changes.yml`, which already runs first) and passes
  a `vrf_change` flag through `_ospf_interface_items`;
  `get_ospf_interface_changes()` force-includes those interfaces in
  `config_changes` (and `passive_set`, if passive is desired) regardless
  of what the stale facts snapshot shows. See
  [docs/OSPF_CONFIGURATION.md](docs/OSPF_CONFIGURATION.md#interaction-with-vrf-changes).

- `tasks/main.yml` included OSPF configuration (`identify_ospf_changes.yml`
  + `configure_ospf.yml`) *before* L3 interface configuration
  (`configure_l3_interfaces.yml`), even though OSPF's per-interface push
  (area/network-type/auth on loopback/VLAN-SVI/physical interfaces) needs
  those interfaces to already exist and, for VLAN SVIs, already be
  VRF-attached — the opposite of the dependency this file's own table
  documents (`OSPF, BGP | VRFs, L3 interfaces`). On a device where those
  interfaces don't exist yet (a fresh device on its first run, or a
  partial `-t ospf` run without `-t interfaces`/`-t vrfs`/`-t vlans`
  first), `aoscx_config` has no valid `interface <name>` context to enter
  and hangs until the connection's `command_timeout` (30s default),
  failing with `unable to enter configuration mode` /
  `unable to retrieve current config` instead of converging. OSPF's
  `identify`/`configure` includes now run immediately after
  "Include L3 interface configuration tasks", matching every other
  routing feature (BGP already ran after L3; static routes, EVPN, and
  VXLAN already did too). Tags on both includes (`ospf`, `routing`) are
  unchanged, so `-t ospf`/`-t routing` tag-narrowing behavior is
  unaffected — running `-t ospf` alone still requires the referenced
  interfaces/VRFs to already exist on the device, same as before; a full
  run or `-t vrfs,vlans,interfaces,ospf` now converges in one pass instead
  of requiring OSPF to be applied in a separate, later run.

- `format_interface_name()` (`netbox_filters_lib/l3_config_helpers.py`) did
  not insert the space AOS-CX CLI requires between `vlan` and the VLAN
  number (e.g. rendered `interface vlan300` instead of
  `interface vlan 300`), even though `templates/int_vlan.j2` (the
  template-based config generator) already inserted it correctly for the
  same interface type. This is the same class of bug as the `loopback`
  fix in 0.13.7, but for VLAN SVIs, and had a wider blast radius since
  `format_interface_name` backs the `parents:` context for every live
  `aoscx_config` push against a VLAN interface: per-interface OSPF
  area/network-type/auth/passive (`tasks/configure_ospf.yml`), the main
  L3 addressing/anycast-gateway push (`tasks/configure_l3_interface_common.yml`),
  and orphaned-SVI cleanup (`tasks/cleanup_virtual_interfaces.yml`). As
  with the loopback bug, the malformed command entered a no-op CLI
  context - `aoscx_config` reported `changed: true` on every run without
  the intended configuration ever landing on the device. Also fixed three
  call sites in `tasks/configure_l3_interfaces.yml` (stale IPv6
  link-local additions, stale IPv6 removal, stale anycast-gateway
  removal) that classified VLAN interface names as `physical` instead of
  `vlan` (missing the `vlan` branch that a fourth, correct call site in
  the same file already had), so they now get the fix too. Doc examples
  in `docs/ANYCAST_GATEWAY.md`, `docs/OSPF_CONFIGURATION.md`, and
  `docs/NETBOX_INTEGRATION.md` updated to show the correct
  `interface vlan 11`-style syntax.

## [0.14.2] - 2026-08-18

### Fixed

- **`tests/test.yml` and `tests/integration.yml` could never actually find
  the role.** Both used `include_role: name: aruba_cx_switch` - a bare
  name, which Ansible resolves by searching `roles_path` for a
  subdirectory literally called `aruba_cx_switch`. This repo *is* the
  role (`tasks/`, `defaults/`, etc. live at repo root, not under a
  `roles/<name>/` subdirectory), so that subdirectory never existed and
  `include_role` always failed with `the role 'aruba_cx_switch' was not
  found in ...`. The failure was silently swallowed by each task's
  `rescue:` block (written to catch "no real hardware to connect to",
  not "role couldn't even be located"), so `make integration` printed an
  alarming `[ERROR]` block on every run but still exited 0 - masking the
  bug instead of failing loudly. Fixed by switching to
  `name: "{{ playbook_dir }}/../"`, the path-relative form
  `tests/test_real_data.yml` already used correctly. Both playbooks now
  actually execute role tasks and only hit the intended
  no-hardware/no-facts failures (verified: `tests/test.yml` now reaches a
  live `paramiko` connection error in `configure_hostname.yml`;
  `tests/integration.yml` now reaches `vrf_changes`/`vlans` prerequisite
  errors from invoking a single task file via `tasks_from` outside the
  role's normal orchestration - both expected given how these playbooks
  test in isolation).
- `tests/integration.yml` also had two plays separated by a second `---`
  YAML document marker. A playbook file is one YAML document containing a
  *list* of plays, not multiple `---`-separated documents; the second
  `---` made `ansible-playbook tests/integration.yml` reject the whole
  file with `Expected a single document in the stream but found another
  document`, so the file could never run standalone (it isn't wired into
  `make`/CI, which is why this went unnoticed). Merged into a single
  document.

### Added

- **Unit test coverage for previously-untested L2 VLAN idempotency
  comparison paths.** `get_interfaces_needing_changes()`
  (`netbox_filters_lib/comparison.py`, used by
  `tasks/configure_l2_interfaces.yml`) and
  `get_interfaces_needing_config_changes()`
  (`netbox_filters_lib/interface_change_detection.py`) gate whether trunk
  VLAN config gets pushed to real switches; several of their decision
  branches had no test coverage. Added tests for: empty/`None`
  `interfaces`/`device_facts` guard clauses; the `ansible_network_resources`
  and `ansible_net_interfaces` (line-card) device-fact formats, not just the
  `network_resources` path already covered; per-interface skip logic (no
  name, `mgmt_only`, missing mode); the `except Exception` fallback that
  defaults to "needs configuration" on malformed device facts; LAG/MCLAG
  flagging on cleanup entries; native-VLAN-inside-`vlan_trunks` detection
  under native-untagged mode; native-tagged/native-untagged trunk mode
  mismatch detection; the `vlans_to_remove` change reason; and the entire
  `tagged-all` trunk mode branch. Raises measured coverage of
  `comparison.py` from 77% to 94% and `interface_change_detection.py` from
  79% to 87%.
- **`tests/unit/test_netbox_filters.py`**: smoke test for
  `filter_plugins/netbox_filters.py`'s `FilterModule`. Every other unit
  test imports straight from `netbox_filters_lib`, bypassing the public
  Jinja2 filter registration layer entirely, so a typo'd import, a rename
  left stale in the re-export, or a filter implemented but never added to
  `FilterModule.filters()` would pass the whole suite and only surface
  when Ansible loads the plugin. Asserts the exact set of registered
  filter names and that each resolves to a real, callable function.
  Raises `filter_plugins/netbox_filters.py` from 0% to 96% coverage
  (suite-wide: 89% to 92%).

### Changed

- **`molecule/default/verify.yml` trimmed to what it can actually prove.**
  This scenario has no real AOS-CX device or simulator, and
  `converge.yml` disables every `aoscx_configure_*` flag, so it was never
  exercising any device-facing task logic. The previous `verify.yml`
  re-implemented ~20 filter *behavior* checks (VLAN diffing, OSPF area
  extraction, REST transform field values, etc.) that
  `tests/unit/` already covers far more thoroughly. Replaced with a
  focused loader/registration smoke test: one minimal call per
  `netbox_filters_lib` module (plus `rest_api_transforms.py`) proving
  Ansible's real plugin loader discovers and can invoke each filter —
  the one guarantee `tests/unit/test_netbox_filters.py`'s pytest-based
  check (Python `import`, not Ansible's loader) can't provide on its own.
  577 lines → ~150. See the "Molecule Tests" section of
  `docs/TESTING.md` for what this scenario is and isn't for.
- `molecule/default/molecule.yml`'s `test_sequence` no longer includes
  `cleanup`/`side_effect` steps. Neither has a corresponding playbook
  (`cleanup.yml`/`side_effect.yml` don't exist and aren't mapped under
  `provisioner.playbooks`), so Molecule printed a harmless but confusing
  `Executed: Missing playbook` notice on every `make test` run. This
  scenario has nothing to clean up beyond `destroy` and no side-effect
  playbook to simulate, so both steps are removed rather than stubbed out.
- **Consolidated unit-test documentation in `docs/TESTING.md`.** The
  "Python Unit Tests (Filter Plugins)" section now also carries the test
  file/module map, `tests/unit/fixtures.py` fixture list, and current
  coverage figure that previously lived only in an orphaned, unlinked
  `tests/unit/TEST_STATUS.md` (removed - see below). Also removed a
  second, stale copy of the same unit-test material ("Filter-Plugin Unit
  Tests", merged in wholesale from a former `docs/UNIT_TESTING.md`) that
  had drifted out of sync with the real `tests/unit/` file list and
  contained a broken code fence. `docs/TESTING.md` is meant to be the
  single consolidated testing guide per `CLAUDE.md` §4.5; having the
  same information in three places (two of them stale) worked against
  that. Updated the three links that pointed at the removed section's
  anchor to point at the canonical one instead.
- **Moved a misplaced `docs/TESTING.md` subsection.** A second
  `### Writing New Tests` (naming convention, an example test skeleton,
  best practices, debugging tips, a performance target, and a CI note)
  lived nested under `## Lab Environment Setup (Legacy)` - unrelated to
  that section's EVE-NG/lab-bring-up content, and shadowing the real
  top-level `## Writing New Tests` section elsewhere in the same file.
  Folded its non-redundant parts (naming convention, extra best-practice
  points, "Debugging Failed Tests" with the performance target) into the
  top-level `### Adding Python Unit Tests for Filters` subsection; dropped
  the parts that duplicated content already covered elsewhere (a second,
  generic test-skeleton example; a "Continuous Integration" note already
  covered by the `## CI/CD Pipeline` section).
- **`docs/CHANGELOG.md` (the synced copy of this file) is now reachable
  from the docs site**, added to `mkdocs.yml` nav under Reference. It was
  already generated by `make docs-sync` on every sync but nothing linked
  to it. Doing so surfaced a real bug in the `docs-sync` Makefile target:
  the CHANGELOG.md → docs/CHANGELOG.md step was a bare `cp` with no link
  rewriting, unlike the README.md → docs/index.md step, so every
  `docs/X.md`-style link inside changelog entries (correct from the repo
  root, where `CHANGELOG.md` actually lives) rendered as a broken
  `docs/docs/X.md`-depth link once copied into `docs/`. Added the same
  `docs/` prefix-strip `sed` step the index.md sync already uses. Also
  repointed the handful of docs (`CODE_AUDIT.md`, `RELEASE_PROCESS.md`,
  `TESTING.md`, `FACT_GATHERING.md`) that linked to the changelog via
  `../CHANGELOG.md` - correct for viewing raw Markdown on GitHub, but
  unresolvable inside the built MkDocs site now that `CHANGELOG.md` is a
  real page - to the in-site `CHANGELOG.md` path instead. Also removed a
  README_DOCS.md entry that duplicated the new Reference-section one.
- **Removed a legacy CLI-based-IPv6-fetching narrative from
  `docs/FILTER_PLUGINS.md`.** The "IPv6 Address Performance Trade-off" and
  "Technical Background" sections described benchmarking a "fetch IPv6
  via CLI (`show ipv6 interface`)" approach and framed skipping IPv6
  comparison as a deliberate speed trade-off - no such CLI-fetch code
  exists anywhere in the role, and this predates REST API fact gathering.
  Rewrote as "IPv6 Address Handling": the actual reason IPv6 config is
  pushed unconditionally without `aoscx_gather_facts_rest_api: true` is
  that the `aoscx_facts` module simply can't return real IPv6 addresses
  (URL references only) - not a chosen performance trade-off. REST API
  fact gathering fixes this by providing real addresses to compare
  against, same as it does for VSX virtual IPs and EVPN/VXLAN facts.
  Cross-referenced the new `docs/FACT_GATHERING.md`. Also reordered and
  reframed `docs/FACT_GATHERING.md`'s intro: the REST API path exists
  primarily because the `aoscx_facts` module is missing data the role
  needs (IPv6 addresses, VSX virtual IPs), not primarily for speed - the
  actual mechanism keeping reruns fast is the separate
  `identify_*_changes.yml` comparison-against-NetBox layer, which the
  intro now points to explicitly.

### Removed

- **`tests/unit/TEST_STATUS.md`.** Not linked from any doc
  (`docs/README_DOCS.md`, `mkdocs.yml` nav, `docs/TESTING.md`) or from
  the Makefile/CI, so nothing pointed a reader at it and nothing kept it
  honest beyond incidental edits. Its content (test file list, coverage
  target/current) was accurate at removal time but is now folded into
  `docs/TESTING.md`'s "Python Unit Tests (Filter Plugins)" section - see
  `Changed`, above.
- **`docs/PERFORMANCE_OPTIMIZATION.md`.** Written early in the project as
  a roadmap for speeding the role up; most of it (batch/async/template-
  based bulk-push strategies, phased "Implementation Priority" plan, a
  32-minute/6-switch benchmark) was never implemented and centered on
  `aoscx_fast_mode`, which was tried, made runs *slower* (no device state
  to compare against meant everything looked like it needed
  configuration), and was fully removed in v0.7.0. What was left genuinely
  current - REST API-based fact gathering, `aoscx_test_mode` - is now
  [docs/FACT_GATHERING.md](docs/FACT_GATHERING.md), alongside a new
  section on the `identify_*_changes.yml` change-detection pattern (the
  actual mechanism, not a proposal, that keeps idempotent reruns fast
  today). Updated the three docs that linked into the old file
  (`STP_CONFIGURATION.md`, `PORT_ACCESS_CONFIGURATION.md`,
  `VSX_CONFIGURATION.md`) plus `docs/TESTING.md`, `docs/README_DOCS.md`,
  `mkdocs.yml` nav, and `CLAUDE.md`'s doc-map to point at the new file;
  the `#selective-fact-gathering-with-aoscx_test_mode` anchor other docs
  referenced is preserved verbatim.
- **Seven orphaned doc stubs, not referenced from `mkdocs.yml` nav**:
  `docs/AUTOMATION_ECOSYSTEM_DIAGRAMS.md`, `docs/NETBOX_BGP_PLUGIN.md`,
  `docs/TAG_DEPENDENT_TESTING.md`, `docs/TESTING_ENVIRONMENT.md`,
  `docs/TESTING_QUICK_START.md`, `docs/VLAN_DEVELOPER_GUIDE.md`,
  `docs/VLAN_WORKFLOW_DIAGRAMS.md`. Each was a one-line redirect note left
  behind after its content was merged into another doc
  (`AUTOMATION_ECOSYSTEM.md`, `BGP_CONFIGURATION.md`,
  `TAG_DEPENDENT_INCLUDES.md`, `TESTING.md`, or
  `VLAN_CHANGE_IDENTIFICATION_WORKFLOW.md` respectively) - the redirect
  had already served its purpose and nothing linked to the stub itself.
  Same treatment `docs/TESTING_SCRIPTS.md` and `docs/UNIT_TESTING.md`
  already got. Updated the "Lab Environment Setup (Legacy)" intro in
  `docs/TESTING.md`, which described these as still-existing stubs, to
  reflect that they're gone.

### Fixed

- **Unit test coverage measurement scoped to the wrong package.** CI, `make
  test-unit-coverage`, and `pytest.ini` all measured coverage of
  `filter_plugins/` only. That package is a thin re-export shim
  (`filter_plugins/netbox_filters.py` showed 0% coverage — it's never
  imported directly by tests); the actual filter logic lives in
  `netbox_filters_lib/` (93% of the testable code), which was excluded
  entirely. Reported/Codecov coverage is now measured across both
  `filter_plugins` and `netbox_filters_lib`
  (`.github/workflows/ci.yml`, `Makefile`, `pytest.ini`), so the badge
  reflects real coverage (89%, not the previous meaningless 68% over 106
  statements).

## [0.14.1] - 2026-08-14

### Fixed

- **VSX `vsx_isl_lag` vs. `vsx_isl_port` inconsistency.** Standardized on
  `vsx_isl_lag` everywhere: `tasks/configure_vsx.yml`'s live `aoscx_vsx`
  push now reads `vsx_isl_lag` (previously read `vsx_isl_port`, which the
  idempotency comparison and ZTP template never used), and
  `vsx_config_diff` no longer falls back to `vsx_isl_port`. Also fixed
  `templates/vsx.j2` line 5, which checked `'lag' in vsx_keepalive_src` (a
  source IP) instead of `vsx_isl_lag`. `vsx_isl_port` is no longer read
  anywhere in the role — set `vsx_isl_lag` in config_context. Docs
  (`docs/VSX_CONFIGURATION.md` and others) updated to match.

### Changed

- `meta/main.yml`: `min_ansible_version` corrected from `2.18` to `2.19` to
  match the `ansible-core>=2.19.10,<2.20.0` pin already in `requirements.txt`
  (required by arubanetworks.aoscx 4.5.1). Also added `ansible.utils` and
  `ansible.netcommon` to the `collections` dependency list.
- `requirements.yml`: `ansible.utils` raised to `>=6.0.0`; added
  `ansible.netcommon >=8.0.0` (provides the `network_cli` connection plugin
  used by `aoscx_config`/`aoscx_command` tasks).
- `requirements.txt`: added `ansible-lint` (unpinned) alongside the existing
  `ansible-core` pin.

### Documentation

- General documentation review: added `docs/STP_CONFIGURATION.md`,
  `docs/PORT_ACCESS_CONFIGURATION.md`, and `docs/VSX_CONFIGURATION.md` —
  STP and port-access previously had no dedicated topic page at all; VSX had
  only a `README.md` section, inconsistent with every other feature of
  comparable size (BGP/OSPF/static-routes/EVPN-VXLAN).
- Linked 10 previously-orphaned doc pages (unreachable from both
  `README.md` and `docs/README_DOCS.md`) into `docs/README_DOCS.md`:
  `FILTER_PLUGINS_REUSE.md`, `AUTOMATION_ECOSYSTEM_DIAGRAMS.md`,
  `GITHUB_ACTIONS_DEPLOYMENT.md`, `REQUIREMENTS.md`, `ANYCAST_GATEWAY.md`,
  `CONTRIBUTING.md`, `L2_INTERFACE_MODES.md`, `EXAMPLES.md`,
  `TEMPLATE_CONFIGURATION.md`, `ANSIBLE_CACHE_DIRECTORY.md`. Added
  `TEMPLATE_CONFIGURATION.md` and the three new pages to `mkdocs.yml` nav
  (`TEMPLATE_CONFIGURATION.md` was previously in neither the index nor the
  nav — invisible on the built docs site).
- Added STP/Port-Access/VSX rows to `CLAUDE.md` §4.5's doc-update table.
- Trimmed `docs/CODE_AUDIT.md` from a 39KB, 20-finding audit report (19 of
  20 findings already resolved) down to the one still-open finding plus a
  one-line-per-finding resolved log; full history remains in git.
- Fixed a wrong custom-field name in `docs/NETBOX_INTEGRATION.md`'s VSX
  walkthrough (`device_vsx_enabled` → `device_vsx`, matching what
  `tasks/main.yml` actually gates on — following the old walkthrough
  verbatim would have created a custom field the role never reads).
- Removed the placeholder Ansible Galaxy badge (`.../role/XXXXX`) from
  `README.md` — the role isn't published to Galaxy yet.
- `docs/AUTOMATION_ECOSYSTEM.md`: added STP/port-access/static-routes and
  the `device_ospf`/`device_anycast_gateway` custom fields to the
  feature/flag lists (present in code, missing from the doc).

### Known limitations

- **Port-access mac-groups are not yet implemented.** AOS-CX port-access
  `mac_groups` has a task file (`configure_port_access_mac_group.yml`) and
  template logic as a starting point, but `configure_port_access.yml`
  doesn't call the task, and `port_access_diff`/
  `port_access_facts_from_device_profiles` don't compare/flatten
  `mac_groups` either. Unfinished, not broken — there's no working
  lab/example setup yet to validate it against real hardware. Setting
  `mac_groups` or `associate_mac_group` in the `port_access` config_context
  currently has no effect. Documented in `docs/PORT_ACCESS_CONFIGURATION.md`.

## [0.14.0] - 2026-08-12

### Removed

- `aoscx_fast_mode` variable (deprecated in v0.7.0, 2026-03-28). The runtime deprecation warning at the top of `tasks/main.yml` and the variable declaration in `defaults/main.yml` are both gone. `docs/PERFORMANCE_OPTIMIZATION.md` already described the variable as removed. Users who still set `aoscx_fast_mode` in inventory will get an Ansible "variable defined but not used" state (silent no-op) - the same behaviour they got while it was deprecated. Use `aoscx_gather_facts_rest_api: true` for genuine fact-gathering speedup (audit finding M1).

### Security

- Five tasks that touch secrets gated `no_log` on the `aoscx_no_log` role variable (default `true`), which meant a user setting `aoscx_no_log: false` for debugging would then leak those secrets on the next production run. All five now hardcode `no_log: true`: `tasks/configure_bgp.yml` lines 26 / 84 / 97 (NetBox API calls carrying the `NETBOX_TOKEN` in the `Authorization` header) and line 708 (AOS-CX REST login POSTing username/password), and `tasks/gather_facts_rest_api.yml` line 194 (same AOS-CX REST login pattern). Every other `no_log` in the role was already correctly hardcoded (OSPF MD5 key push in `tasks/configure_ospf.yml`, REST login/logout and credential `set_fact` blocks in `tasks/gather_facts_rest_api.yml` and the BGP cleanup block in `tasks/configure_bgp.yml`). No task carrying a secret was missing `no_log` altogether. New rule captured in `CLAUDE.md` §4.2 (audit finding T9).

### Deprecated

- `aoscx_no_log` (default `true`) is deprecated and has no runtime effect - every task in the role that touches a secret now hardcodes `no_log: true` (see the Security entry above). The variable is retained in `defaults/main.yml` for backward compatibility with existing inventories that set it; setting it in inventory is now a no-op.

### Changed

- Extracted two deeply nested Jinja blocks from `tasks/configure_l3_interfaces.yml` into pure filter functions in `netbox_filters_lib/l3_config_helpers.py`: `should_add_interface_ip(interface, address)` replaces the 5-deep `_needs_add` ternary inline in the `Process each interface with IPs` `set_fact` (VRF-change short-circuit, IPv4 diff-list check, IPv6 with/without enhanced facts — semantics preserved exactly), and `build_l3_config_preview(l3_interfaces, aoscx_builtin_vrfs, l3_counters_enable=True)` replaces the ~15-line `_l3_config_preview` Jinja that constructs the per-interface config-lines dict for the debug preview. Both are also registered as Ansible filters. The `Process each interface with IPs` task's `_needs_add` line is now `{{ item.0 | should_add_interface_ip(item.1.address) }}` and the `Build L3 config lines preview` task's body is a single filter call. 25 new unit tests (13 for `should_add_interface_ip`, 12 for `build_l3_config_preview`) cover the extracted logic; total suite 687 → 712 (audit finding T3).
- Collapsed the five L3 wrapper task files (`tasks/configure_l3_physical.yml`, `configure_l3_lag.yml`, `configure_l3_loopback.yml`, `configure_l3_vlan.yml`, `configure_l3_subinterface.yml`) into a single `include_tasks` loop at the bottom of `tasks/configure_l3_interfaces.yml`. The loop iterates over 10 records (`physical|subinterface|vlan|lag|loopback` × `default|custom VRF`) and passes `interface_list`, `interface_type`, `vrf_type` into `configure_l3_interface_common.yml` per iteration. Include order (physical → subinterface → vlan → lag → loopback) and the loopback-by-VRF split (`selectattr`/`rejectattr` on `aoscx_builtin_vrfs`) are preserved. The outer loop variable is renamed to `_l3_cat` (via `loop_control.loop_var`) because Ansible propagates the outer `when:` clause into every task inside the included file; the inner `aoscx_config` task in `configure_l3_interface_common.yml` has its own `loop: _grouped_interfaces` that would otherwise shadow `item` with per-interface dicts and cause the propagated `when` to fail with `'dict' has no attribute 'list'` at runtime. Removes ~70 LOC of copy-paste scaffolding (audit finding T1).
- Collapsed `tasks/configure_l2_lag.yml` and `tasks/configure_l2_mclag.yml` into a single parameterized `tasks/configure_l2_lag_common.yml`. The two files differed only in the CLI parent-interface suffix (`interface lag X` vs. `interface lag X multi-chassis`) and the `l2_interfaces` source-list prefix (`lag_*` vs. `mclag_*`); the common file takes `l2_lag_kind` (`lag`/`mclag`) and `l2_lag_parent_suffix` (`''` / `' multi-chassis'`) as inputs, and `tasks/configure_l2_interfaces.yml` now includes it twice with different `vars:`. `tasks/configure_l2_physical.yml` is intentionally unchanged - it uses the declarative `arubanetworks.aoscx.aoscx_l2_interface` module rather than `aoscx_config` CLI, so unifying it would regress from a proper module to raw CLI. Removes ~85 LOC of copy-paste (audit finding T2). The mermaid diagram in `docs/L2_INTERFACE_MODES.md` was updated accordingly.
- Replaced the ``"'<feature>' in ansible_run_tags or 'routing' in ansible_run_tags or 'all' in ansible_run_tags"`` guards on the OSPF-identify, OSPF-config, static-routes, BGP, and VSX includes in `tasks/main.yml` with Ansible-native tag narrowing. The five `when:` lines are gone; OSPF, BGP, and static-routes includes drop `layer3` from `apply.tags` and their outer `tags:` list, so a broad `-t layer3` run still leaves routing protocols alone — the exact protection the old string matching provided. VSX had no broader tag to worry about and just loses the redundant check. Behavior is unchanged for a bare run, `-t vlans`, `-t <feature>`, `-t routing`, and `-t ha`; the only tag whose semantics change is `-t layer3`, which now runs L3 interface config only, via Ansible's own tag filter instead of a role-level check. `docs/TAG_DEPENDENT_INCLUDES.md` was rewritten to describe the new mechanism (audit finding T6).
- Consolidated duplicated normalization helpers into `netbox_filters_lib/utils.py`: `is_ipv4_address` / `is_ipv6_address` (previously in `l3_config_helpers.py`, also inlined as ``":" in addr`` across ~15 sites), `get_interface_type_value` (extracts NetBox's `type.value` handling dict / bare-string / missing / non-dict input, previously ~12 duplicated blocks), and `normalize_ipv6` (moved out of `interface_change_detection.py`). `l3_config_helpers.py` re-exports the ipv4/ipv6 helpers so the public filter API is unchanged; `interface_change_detection.py` imports `normalize_ipv6 as _normalize_ipv6` so internal call sites keep their original names. Consumers updated: `interface_categorization.py`, `interface_change_detection.py`, `interface_ip_processing.py`, `comparison.py`, `vlan_filters.py`, `bgp_filters.py`. Side effects: `get_interface_type_value` now returns the string when NetBox serialises `type` as a bare string (previously all consumers returned `None` in this case) - real NetBox always returns the dict form, so the change is defensive; one test was updated accordingly. `port_access.py`'s `_norm_str` / `_norm_int` are port-access-specific comparison helpers with no duplicates elsewhere and are intentionally left alone. 22 new unit tests in `tests/unit/test_utils.py` cover the four new helpers; total unit-test count 665 → 687 (audit finding F3).
- Extracted the duplicated OSPF interface block (area / network / passive / MD5 auth, ~20 lines each) and the duplicated `ip helper-address` block from `templates/int_phys.j2` (twice), `templates/int_lag.j2` and `templates/int_vlan.j2` into a new `templates/_macros_interface.j2` (`ospf_interface(intf)` and `ip_helpers(intf)`), imported `with context` so caller-scoped globals (`ospf_process_id`, `ospf_auth_keys`, `ospf_auth_key_id`, `ip_helper_addresses`) remain visible. `templates/int_loopback.j2` is intentionally left alone: loopbacks emit a simpler 3-line OSPF snippet without passive/network-type/auth. Rendered CLI commands are byte-identical before/after across six synthetic interface fixtures (physical L3+OSPF+helpers, physical L2 access, LAG L3, MCLAG L2 tagged, VLAN SVI with anycast, loopback); the macro-call sites do add 1-3 cosmetic blank lines per template in the generated output, which does not affect device behavior since these templates only run under `aoscx_generate_template_config: true` and are treated as starting-point configs (audit findings J1 + J4).
- All `aoscx_config` invocations that previously overrode `ansible_connection` via `"{{ aoscx_connection_type }}"` (34 sites across `tasks/assign_interfaces_to_lag.yml`, `tasks/cleanup_l2_vlans.yml`, `tasks/cleanup_virtual_interfaces.yml`, `tasks/configure_l2_lag.yml`, `tasks/configure_l2_mclag.yml`, `tasks/configure_l3_interface_common.yml`, `tasks/configure_l3_interfaces.yml`, `tasks/configure_lag_interfaces.yml`, `tasks/configure_mclag_interfaces.yml`, `tasks/configure_physical_interfaces.yml`, `tasks/configure_stp.yml`, `tasks/configure_vrfs.yml`) now hardcode `ansible_connection: network_cli`. `aoscx_config` and `aoscx_command` are CLI-only modules, so the value of `aoscx_connection_type` was only ever safe when it resolved to `network_cli` - setting it to anything else broke those tasks, and honoring an inventory-level pyaoscx-REST default (e.g. `ansible_connection: arubanetworks.aoscx.aoscx` set from the NetBox `platform`) would have silently broken the same tasks. Inventory-level `ansible_connection` still controls every other AOS-CX module (`aoscx_facts`, `aoscx_vlan`, `aoscx_interface`, ...). The three `ansible.netcommon.network_cli` FQCN overrides in `tasks/configure_ospf.yml` were also normalized to the short form for consistency (audit finding T8).
- Split `netbox_filters_lib/interface_change_detection.py` (1376 lines, a
  single ~1180-line function): the IPv4/IPv6/VRF/encapsulation/anycast/
  DHCP-relay comparison logic moved to a new
  `netbox_filters_lib/interface_ip_comparisons.py` module as
  `compute_l3_ip_changes()` and `compute_dhcp_relay_changes()`, leaving
  `get_interfaces_needing_config_changes()` focused on orchestration
  (existence checks, physical/L2 property checks, categorization). Both new
  functions are pure - they return `(needs_change, change_reasons,
  ip_changes)` instead of writing `_ip_changes` directly onto the interface
  dict passed in, fixing the "filters must not mutate their inputs"
  violation flagged separately by the audit. `get_interfaces_needing_config_changes()`
  now shallow-copies each interface at the top of its per-interface loop
  (`nb_intf = dict(nb_intf)`) so the function no longer mutates the
  `interfaces` list the caller passed in; the merged `_ip_changes` result
  returned via `interface_changes.*` is unchanged, so no task-level
  behavior changes. 29 new unit tests in
  `tests/unit/test_interface_ip_comparisons.py` cover the extracted
  functions directly (previously only reachable end-to-end), plus 4
  regression tests in `tests/unit/test_interface_change_detection.py`
  asserting the caller's original interface objects are left untouched.
  No public filter signature or output changed (audit findings F4, F5).

### Deprecated

- `aoscx_connection_type` (default `network_cli`) is deprecated and has no runtime effect. The variable is retained in `defaults/main.yml` for backward compatibility with existing inventories that set it. Set `ansible_connection` directly in your inventory / group_vars to control the connection used by pyaoscx-backed modules (see the deprecation comment in `defaults/main.yml`). Existing playbook code will continue to work unchanged; setting `aoscx_connection_type` in inventory is now a no-op.

### Fixed

- `tasks/configure_dns.yml` gated `Configure DNS settings` and `Configure DNS name servers per VRF` on plain `dns_* is defined` checks. `is defined` returns `True` even when the variable is `null`, so a NetBox config_context that (for example) declares `dns_name_servers:` without a value crashed `dict2items` at runtime and setting `dns_domain_name: null` would push an empty `aoscx_dns` call. Both `when:` clauses now use explicit `| default(...) | length > 0` checks per variable shape (string vs. dict), and the `loop:` uses `dns_name_servers | default({}) | dict2items` so an undefined/null value evaluates to an empty loop instead of failing. Also brings the file in line with the `| length > 0` idiom used elsewhere in the role (audit finding T7). Note: audit T7's other two examples (`subinterface_parents_already_routed is not defined`, `aoscx_rest_api_version is not defined`) are scalar existence checks - `is (not) defined` on a scalar already returns a boolean and correctly expresses intent - and are intentionally left as-is.
- Interface templates (`templates/int_phys.j2`, `templates/int_lag.j2`, `templates/int_vlan.j2`, `templates/int_loopback.j2`) hardcoded the OSPF process ID as `1` when rendering `ip ospf 1 area <area>` for `aoscx_generate_template_config: true`, ignoring the `ospf_process_id` config-context value that the rest of the role (`templates/ospf.j2`, `netbox_filters_lib/l3_config_helpers.py:build_l3_config_lines`, `tasks/identify_ospf_changes.yml`, `tasks/gather_facts_rest_api.yml`) already respects. Templates now render `ip ospf {{ ospf_process_id | default(1) }} area <area>`, so a device with `ospf_process_id: 2` in NetBox config_context no longer gets the wrong process ID committed on the interface (audit finding J2). Note: the NetBox custom field name `if_ip_ospf_1_area` still encodes process ID 1 - renaming it to be process-ID-agnostic is tracked separately.

### Added

- New unit tests for `get_interface_ip_addresses()` (`netbox_filters_lib/interface_ip_processing.py`) in `tests/unit/test_interface_ip_processing.py`, covering empty/`None` inputs, interface-ID matching, `mgmt_only` skip, malformed IP objects, VRF resolution (named/dict-without-name/non-dict), IP role as dict vs. string, anycast MAC extraction from `custom_fields.if_anycast_gateway_mac`, and interface-type dict/string/missing variants. This was the only public filter without unit tests (audit finding F2).
- Code audit report (`docs/CODE_AUDIT.md`) covering `tasks/`, `filter_plugins/`, `netbox_filters_lib/`, `templates/`, `defaults/main.yml`, and `meta/main.yml` - inconsistencies, duplicate code, and suboptimal patterns with per-item priorities and a suggested remediation order.

### Changed

- `tasks/main.yml`: the `Include fact gathering tasks` step now uses the same `include_tasks: { file:, apply: { tags: [...] } }` shape as every other include in the file, so the `always`/`facts`/`gather` tags propagate to the tasks inside `gather_facts.yml` (audit finding T5). Previously it used the bare `include_tasks: gather_facts.yml` form, which does not propagate tags to sub-tasks.

### Removed

- Dead `FilterModule` class at the bottom of `netbox_filters_lib/l3_config_helpers.py`. `netbox_filters_lib/` is not on Ansible's filter plugin path (only `filter_plugins/` is), so the class was never loaded; the six functions it exposed are already re-exported from `filter_plugins/netbox_filters.py` (audit finding F1).
- Unreferenced `tasks/configure_loopback.yml`. It was not included from `tasks/main.yml` or any other task file, and its body (create loopbacks via `arubanetworks.aoscx.aoscx_interface`) duplicated what `tasks/configure_l3_interfaces.yml` → `tasks/configure_l3_loopback.yml` → `tasks/configure_l3_interface_common.yml` already does (audit finding T4).

## [0.13.28] - 2026-08-12

### Fixed

- Add extra lin in end of template to make copy and paste easier.

## [0.13.27] - 2026-08-11

### Added

- BGP redistribution (`redistribute connected`/`static`/`ospf`/`ospfv3`/`rip`) is now configurable via a new `bgp_redistribute` NetBox config_context key, per VRF and address family. This is not part of the netbox-bgp plugin's session data model, so without it BGP had no way to originate routes into eBGP sessions (e.g. towards an edge router) - neighbors would come up but nothing would be advertised. New `get_bgp_redistribute_config()` filter (`netbox_filters_lib/bgp_filters.py`) builds the desired state; `tasks/configure_bgp.yml` pushes it idempotently via `aoscx_config` (`match: line`). Removal of entries deleted from config_context is handled under `aoscx_idempotent_mode` by a new `get_stale_bgp_redistribute()` filter, which diffs the desired state against `show running-config` (there is no documented REST field for per-address-family redistribute state). See `docs/BGP_CONFIGURATION.md#bgp-redistribution`.
- Generic per-neighbor BGP options (e.g. `neighbor <ip> soft-reconfiguration inbound`) are now configurable via a new `bgp_neighbor_options` NetBox config_context key, keyed by neighbor IP. Like redistribution, this is not covered by the netbox-bgp plugin's session model. New `get_bgp_neighbor_options_config()` filter (`netbox_filters_lib/bgp_filters.py`) resolves each neighbor IP against live session data to determine its VRF/address-family and skips options for keywords already managed elsewhere in `tasks/configure_bgp.yml` (`remote-as`, `route-map`, `activate`, etc.), so it cannot conflict with those tasks; `tasks/configure_bgp.yml` pushes the result idempotently via `aoscx_config` (`match: line`). Removal of entries deleted from config_context is handled under `aoscx_idempotent_mode` by a new `get_stale_bgp_neighbor_options()` filter, sharing the same `show running-config` fetch used for redistribute cleanup. See `docs/BGP_CONFIGURATION.md#bgp-neighbor-options`.
- `bgp_neighbor_options` now also supports a `"general"` scope for options configured directly under `router bgp`/`vrf`, outside any address-family block (e.g. `neighbor <ip> fall-over bfd`), alongside the existing `"ipv4"`/`"ipv6"` address-family scopes. `get_bgp_neighbor_options_config()`/`get_stale_bgp_neighbor_options()` encode this with `af: null`, and `tasks/configure_bgp.yml` omits the `address-family <af> unicast` parent for those entries when pushing/removing them via `aoscx_config`.
- `neighbor <ip> fall-over bfd` has no effect on AOS-CX unless the global `bfd` command is also enabled (a top-level, switch-wide toggle - not nested under `router bgp`/`vrf` and not per-VRF). Rather than requiring a second config_context entry that could drift out of sync, new `get_bgp_bfd_enabled()` filter (`netbox_filters_lib/bgp_filters.py`) derives whether `bfd` is needed directly from any neighbor declaring `fall-over bfd` in the `"general"` scope of `bgp_neighbor_options`; `tasks/configure_bgp.yml` pushes the global `bfd` line alongside the neighbor options. Removal is handled under `aoscx_idempotent_mode` by a new `get_stale_bgp_bfd()` filter, sharing the same `show running-config` fetch used for redistribute/neighbor-option cleanup. See `docs/BGP_CONFIGURATION.md#bgp-neighbor-options`.

### Fixed

- `tasks/configure_ospf.yml` pushed `interface {{ item.interface_name }}` verbatim (e.g. `interface loopback0`) as the `parents` context for per-interface OSPF area/network-type/authentication and passive config. AOS-CX CLI requires a space before the loopback number (`interface loopback 0`), so the command silently entered an invalid/no-op context - `aoscx_config` reported `changed: true` and re-pushed identical commands on every run, but the OSPF area assignment never actually applied to the device (confirmed via REST OSPF interface facts and `show running-config`, neither of which ever showed the loopback under the area). `tasks/identify_ospf_changes.yml` now records an `interface_type` (`loopback`/`lag`/`physical`) per interface, and `configure_ospf.yml` formats the interface name with the existing `format_interface_name` filter (`netbox_filters_lib/l3_config_helpers.py`) before building `parents`, matching how L3 loopback/LAG interface names are already formatted elsewhere in the role.

## [0.13.26] - 2026-08-07

### Fixed

- REST API fact gathering (`tasks/gather_facts_rest_api.yml`) requested the unused `subintf_parent` interface attribute alongside `subintf_vlan`, causing `Query interfaces via REST API` to fail with `HTTP 400: invalid attribute: 'subintf_parent' for the resource 'Interface'` on switches whose REST API version does not expose that attribute (e.g. observed on `/rest/v10.16`). `subintf_parent` was never consumed by change detection - only `subintf_vlan` is used (see `netbox_filters_lib/interface_change_detection.py`) - so it is now dropped from the query.
- `subintf_vlan` itself was also unconditionally queried and is rejected the same way on platforms that don't support sub-interfaces at all - confirmed on a real CX 6200 VSF stack (`invalid attribute: 'subintf_vlan' for the resource 'Interface'`), which would have broken fact gathering for every device on that platform, not just ones with sub-interfaces. It's now only added to the query when NetBox defines at least one sub-interface (`parent` set) for the device, via a new `_rest_has_subinterfaces` check.

## [0.13.25] - 2026-08-06

### Added

- `get_interfaces_needing_config_changes()` (`netbox_filters_lib/interface_change_detection.py`) now always stores `_ip_changes.dhcp_relay_expected`/`_ip_changes.dhcp_relay_actual` (the desired vs. currently-configured `ip helper-address` servers) for any interface with `if_ip_helper=True`, not just interfaces flagged for a push. Previously this data was only populated on mismatch, so verification/report tooling (e.g. `autotest-aoscx`'s `report_interfaces.yml`) had no way to display ip helper state for interfaces that already matched NetBox.

## [0.13.24] - 2026-08-05

### Added

- New `aoscx_configure_vlans_all_exclude_vlan_groups` variable (default `[]`): excludes VLANs belonging to the given NetBox VLAN group slugs from the `aoscx_configure_vlans_all` "treat every available VLAN as in use" catalog. Fixes region-scoped VLAN groups (e.g. a dedicated linknet group) leaking onto every device in that region - including access switches - since NetBox's `available_on_device` returns VLANs scoped above the device's own site. New `filter_out_vlan_groups()` filter in `netbox_filters_lib/vlan_filters.py`. See `docs/VLAN_CHANGE_IDENTIFICATION_WORKFLOW.md#excluding-vlan-groups-from-configure-all-aoscx_configure_vlans_all_exclude_vlan_groups`.

### Fixed

- `aoscx_configure_vlans_all_exclude_vlan_groups` was only applied in `tasks/identify_vlan_changes.yml`, not in `tasks/gather_template_data.yml`'s independent, duplicated "treat all NetBox-available VLANs as in use" logic used when `aoscx_generate_template_config: true`. Template-based config generation (`templates/vlan.j2`, driven by `template_vlans_in_use`) therefore still rendered excluded VLAN groups (e.g. region-scoped linknet VLANs) on every device. `gather_template_data.yml` now applies the same `filter_out_vlan_groups()` filter as `identify_vlan_changes.yml`.

## [0.13.23] - 2026-08-03

### Fixed

- Sub-interface 802.1Q encapsulation VLAN drift was never detected: `get_interfaces_needing_config_changes()` (`netbox_filters_lib/interface_change_detection.py`) only ever emitted the `encapsulation dot1q <vid>` command as a side effect of an IP/description mismatch already being flagged, so a sub-interface with a correct IP/description but a *wrong* tagged VLAN (e.g. NetBox re-tags `1/1/1.701` from VLAN 701 to 702 without renaming the interface) silently passed as "no changes needed". The REST API attribute query (`tasks/gather_facts_rest_api.yml`) now also requests `subintf_vlan`/`subintf_parent`, and change detection compares the device's `subintf_vlan` (via `aoscx_enhanced_interface_facts`, requires `aoscx_gather_facts_rest_api: true`) against NetBox's `tagged_vlans[0].vid`, flagging a mismatch via the new `_ip_changes.encapsulation_change` flag so `configure_l3_interfaces.yml` re-pushes the correct encapsulation on the next run. See `docs/VIRTUAL_INTERFACE_CLEANUP.md#related-sub-interface-encapsulation-vlan-drift`.
- Every sub-interface was incorrectly flagged as needing changes even when fully in sync with NetBox: NetBox represents a sub-interface's 802.1Q tag using the same `mode`/`tagged_vlans` fields used for L2 trunk ports, but `get_interfaces_needing_config_changes()`'s L2 VLAN mode/membership check only excluded VLAN SVIs by name (`vlan*`), not sub-interfaces. Since AOS-CX never populates `vlan_mode`/`vlan_tag`/`vlan_trunks` for a sub-interface (it uses `subintf_vlan`/`encapsulation dot1q` instead, see above), this check always concluded "VLANs configured in NetBox but not on device" and marked the sub-interface `changed`, independent of whether the encapsulation VLAN actually matched. The L2 VLAN mode/membership check is now skipped for all virtual-type interfaces (VLAN SVIs, loopbacks, sub-interfaces), matching the exclusion already used for the admin/MTU check.

## [0.13.22] - 2026-08-03

### Added

- Idempotent-mode cleanup of orphaned virtual interfaces (VLAN SVIs, loopbacks, sub-interfaces) that exist on the device but are no longer present in NetBox, gated by the new `aoscx_cleanup_virtual_interfaces` variable (default `true`) alongside `aoscx_idempotent_mode`. Unlike the VLAN/EVPN/VXLAN cleanup tasks, this runs **before** `configure_l3_interfaces.yml` rather than after: if NetBox renames or re-parents an interface (e.g. an IP moved from `vlan10` to `vlan20`), the stale device-side object is never touched by L3 configuration and can hold the same IP address as its replacement, causing configuration to fail with a duplicate IP address. See `docs/VIRTUAL_INTERFACE_CLEANUP.md`.

## [0.13.21] - 2026-07-30

### Fixed

- The REST API "Build interface attributes query string" task (`tasks/gather_facts_rest_api.yml`) only requested the `vsx_virtual_ip4`/`vsx_virtual_ip6`/`vsx_virtual_gw_mac_v4`/`vsx_virtual_gw_mac_v6`/`ip4_address_secondary` attributes when `custom_fields.device_vsx` was `true` **and** `aoscx_configure_vsx` (or `aoscx_test_mode`) was `true`. `aoscx_configure_vsx` defaults to `false` and is commonly left off when only L3/anycast-gateway configuration is being pushed (VSX pairing config is a separate feature). Since AOS-CX's REST API omits attributes that were never requested — it does not return them as `null` — the anycast comparison in `netbox_filters_lib/interface_change_detection.py` saw no `vsx_virtual_ip4`/`vsx_virtual_ip6` at all and always concluded the anycast address was missing, even when it was already correctly configured on the device. This produced the same non-idempotent `changed: true` (re-pushing `active-gateway`, `vrf attach`, `description`, `l3-counters` every run) as the CIDR-prefix bug fixed in 0.13.20, but from a different root cause (missing REST attribute vs. mismatched format) that the 0.13.20 fix did not address. The VSX-attributes query is now also triggered when `custom_fields.device_anycast_gateway` is `true` and `aoscx_configure_l3_interfaces` (or `aoscx_test_mode`) is `true`, independent of `aoscx_configure_vsx`/`device_vsx`. The debug output (`-e aoscx_debug=true`) now also prints `Device anycast gateway enabled: <bool>` alongside the existing OSPF/VSX lines.

## [0.13.20] - 2026-07-30

### Fixed

- Anycast gateway IPv4 comparison (`netbox_filters_lib/interface_change_detection.py`) treated a device's `vsx_virtual_ip4` REST API value as an exact string match against the NetBox anycast address (always compared without a `/prefix`, since `active-gateway ip` takes no prefix). When the AOS-CX REST API returns `vsx_virtual_ip4` in CIDR form (e.g. `172.18.19.129/27`, mirroring how `ip4_address` is stored) instead of a bare address, the comparison never matched, so an SVI with an already-correctly-configured anycast gateway was reported as needing the `active-gateway ip mac` / `active-gateway ip` / `vrf attach` / `description` / `l3-counters` lines re-pushed on every run (non-idempotent `changed: true` with no actual drift). The device-side `vsx_virtual_ip4` value(s) are now stripped of any `/prefix` before comparison, matching the normalization the IPv6 side already had via `_normalize_ipv6`. (The IPv6 anycast comparison was not affected — it already normalizes prefixes on both sides.)

## [0.13.19] - 2026-07-22

### Fixed

- The `aoscx_configure_*`-gated `when` added to the "Query VRF route-target facts" and "Query static route facts" REST API tasks (`tasks/gather_facts_rest_api.yml`) is evaluated per loop item, since neither condition depends on the loop's `item`. When the flag was `false` and `aoscx_test_mode` unset, Ansible still looped over a non-empty item list (VRF names / static route VRFs) and marked each iteration skipped, producing a populated `results` list of skip stubs (no `status`/`json` keys) instead of an empty list. The downstream "Build VRF route-target facts"/"Build static route facts" tasks only checked `_rest_vrf_rts is defined`/`_rest_static_routes is defined` - true even for a skipped register - and then iterated those stubs, crashing with `object of type 'dict' has no attribute 'status'`. Fixed by adding the same `aoscx_configure_vrfs`/`aoscx_configure_static_routes` (or `aoscx_test_mode`) gate to the two "Build" tasks so they only run when the query actually executed for real. The equivalent OSPF interface/router "Build" tasks were not affected (their loop source is built by a separate `set_fact` that is itself skipped when the flag is off, yielding a genuinely empty loop rather than per-item stubs) but were given the same explicit gate as defense-in-depth. Also added the missing `aoscx_test_mode` OR-condition to the EVPN/VNI/port-access "Set facts" tasks, which required their `aoscx_configure_*` flag even when `aoscx_test_mode: true` had forced the corresponding query to run.

## [0.13.18] - 2026-07-22

### Added

- New `aoscx_test_mode` variable (default `false`, `defaults/main.yml`). REST API fact gathering (`tasks/gather_facts_rest_api.yml`) now skips a feature's queries (OSPF, VSX, static routes, VRFs/VRF route-targets, STP, EVPN, VXLAN, port-access, DHCP relay) in regular runs when that feature's `aoscx_configure_*` flag is `false`, since nothing downstream would consume the facts. Set `aoscx_test_mode: true` in test/report-only playbooks (e.g. `aruba-role-testing`) to force these queries regardless of the `aoscx_configure_*` flags, so device state can still be verified against NetBox intent without the role pushing configuration. See [docs/FACT_GATHERING.md](docs/FACT_GATHERING.md#selective-fact-gathering-with-aoscx_test_mode).

### Changed

- `aoscx_ospf_interface_facts`/`aoscx_ospf_router_facts`, `aoscx_vsx_facts`, `aoscx_stp_global_facts`, `aoscx_static_route_facts`, `aoscx_vrf_facts`/`aoscx_vrf_rt_facts`, and `aoscx_dhcp_relay_facts` REST API queries (`tasks/gather_facts_rest_api.yml`) are now also gated on their matching `aoscx_configure_*` flag (`aoscx_configure_ospf`, `aoscx_configure_vsx`, `aoscx_configure_stp`, `aoscx_configure_static_routes`, `aoscx_configure_vrfs`, `aoscx_configure_l3_interfaces`) unless `aoscx_test_mode: true` is set. This reverts the unconditional-gathering behaviour added in 0.13.17 for VRF facts (and extends the same pattern to the other feature facts) now that `aoscx_test_mode` gives test/report-only playbooks an explicit way to opt back in, instead of every regular run paying for REST calls whose results nothing consumes.

## [0.13.17] - 2026-07-20

### Changed

- `aoscx_vrf_facts`/`aoscx_vrf_rt_facts` REST API fact gathering (`tasks/gather_facts_rest_api.yml`) no longer requires `aoscx_configure_vrfs: true`. It now only requires `aoscx_gather_facts_rest_api: true` and at least one VRF in use (via `get_vrfs_in_use`), matching the pattern already used for OSPF and static route facts. This unblocks report-only/verification playbooks (`aoscx_configure_vrfs: false`, `aoscx_gather_facts_rest_api: true`) that want to compare NetBox-desired VRF/RD/route-target state against the device without the role also pushing VRF configuration.

## [0.13.16] - 2026-07-19

### Added

- New `aoscx_vrf_rt_facts` REST API fact (`tasks/gather_facts_rest_api.yml`), giving the device's actual VRF route-targets per address family (`{vrf: {ipv4: {export: [...], import: [...]}, ipv6: {...}}}`), gathered from `/system/vrfs/{vrf}/vrf_address_families` for every VRF in use. Requires `aoscx_gather_facts_rest_api: true`.
- New `get_vrf_rt_removals` filter (`netbox_filters_lib/vrf_filters.py`) that compares desired route targets (`build_vrf_rt_config` output) against `aoscx_vrf_rt_facts` to find route targets present on the device but no longer declared in NetBox. `configure_vrfs.yml` now removes these stale route targets (`no route-target export|import <rt>`) when `aoscx_idempotent_mode: true` and REST API facts are available - closing the one idempotency gap in VRF route-target push (additions were already idempotent via `aoscx_config`'s `match: line`; only removals were previously undetectable). See [docs/FILTER_PLUGINS.md](docs/FILTER_PLUGINS.md).
- New `aoscx_vrf_facts` REST API fact (`tasks/gather_facts_rest_api.yml`), giving the device's actual VRF names and Route Distinguishers (`{vrf: {rd: <str or None>}}`) from `/system/vrfs?attributes=name,rd`. Requires `aoscx_gather_facts_rest_api: true`.
- New `tasks/identify_vrf_changes.yml`, the single source of truth for VRF change detection - mirrors `identify_interface_changes.yml`/`identify_vlan_changes.yml` so `configure_vrfs.yml` only pushes VRF creation, Route Distinguisher, and route-target changes that actually differ from device state, instead of relying solely on `aoscx_vrf`'s own idempotency and `aoscx_config`'s `match: line` to no-op unnecessary pushes. Backed by the new `get_vrf_changes` filter (`netbox_filters_lib/vrf_filters.py`), which categorizes VRFs into `to_create`/`rd_changes`/`rt_additions`/`rt_removals`/`no_changes` using `aoscx_vrf_facts` and `aoscx_vrf_rt_facts`; when REST API fact gathering is disabled, every VRF/RD/RT is returned for push, matching the role's previous behaviour. `configure_vrfs.yml` was reworked to consume `vrf_changes` directly. See [docs/FILTER_PLUGINS.md](docs/FILTER_PLUGINS.md).
- New `tasks/identify_ospf_changes.yml`, the single source of truth for OSPF change detection - mirrors `identify_vrf_changes.yml` so `configure_ospf.yml` only pushes OSPF router-id, area, and per-interface (area/network-type/MD5-authentication/passive) changes that actually differ from device state, instead of unconditionally looping over every OSPF VRF/interface on every run. Backed by two new filters (`netbox_filters_lib/ospf_filters.py`): `get_ospf_router_changes` compares desired router-id/areas per VRF against `aoscx_ospf_router_facts`, and `get_ospf_interface_changes` compares desired per-interface area/network-type/authentication/passive state against `aoscx_ospf_interface_facts` and `aoscx_ospf_router_facts` (reusing the same network-type enum mapping and MD5-auth-presence semantics as `l3_config_helpers.group_interface_ips`). No new REST attributes were needed - the existing `ospf_if_type`/`ospf_auth_type` interface facts and `passive_interfaces` router fact already cover everything the role configures. When REST API fact gathering is disabled, every desired router/area/interface setting is returned for push, matching the role's previous behaviour. `configure_ospf.yml` was reworked to consume `ospf_router_changes`/`ospf_interface_changes` directly. See [docs/FILTER_PLUGINS.md](docs/FILTER_PLUGINS.md).

### Fixed

- `identify_vrf_changes.yml` raised `'str' object has no attribute 'get'` on real AOS-CX switches when `aoscx_gather_facts_rest_api: true`, and - once that crash was patched around - kept re-pushing Route Distinguisher and route-target config that already matched the device (masked only by `aoscx_config`'s `match: line` no-op, so no actual harm, just noisy/non-idempotent-looking runs). Root cause: both the VRF facts query (`/system/vrfs`) and the VRF route-target facts query (`/system/vrfs/{vrf}/vrf_address_families`) used `depth=1`, but AOS-CX only expands a **collection** GET's entries into full attribute objects at `depth=2`; at `depth=1` each entry is still a bare URI string (same reason the existing VLAN facts query in `tasks/gather_facts_rest_api.yml` already used `depth=2`, and the same reason code that only reads a collection's *keys*, like the OSPF router areas/passive-interfaces facts, stays correct at `depth=1`). `get_vrf_changes` was silently coercing those URI strings to `{}` via `_to_dict()`, so every RD/route-target compared as "missing" even when already correct. Fixed by bumping both REST queries to `depth=2` (`tasks/gather_facts_rest_api.yml`); the `_to_dict()` hardening in `get_vrf_changes`/`get_vrf_rt_removals` (`netbox_filters_lib/vrf_filters.py`) is kept as defense-in-depth against any future/unexpected REST shape.

## [0.13.15] - 2026-07-19

### Fixed

- OSPF config context (`ospf_vrfs`, or legacy `ospf_1_vrf`/`ospf_areas`) could list areas for VRFs that exist in NetBox but have no interfaces assigned on the device, causing `configure_ospf.yml` to try to push OSPF router/area config for VRFs that don't exist on the switch. New `filter_ospf_vrfs_in_use` filter (`netbox_filters_lib/ospf_filters.py`) drops those entries before configuration, using the same `get_vrfs_in_use` logic already used by `configure_vrfs.yml` to decide which VRFs are actually in use; the built-in `default` VRF is always exempt since it always exists on the device. See [docs/filter_plugins/ospf_filters.md](docs/filter_plugins/ospf_filters.md).
- Interface `description` changes in NetBox were not always reflected on the device. REST API fact gathering (`tasks/gather_facts_rest_api.yml`) already queried `attributes=description` and `filter_plugins/rest_api_transforms.py` already normalized it, but VLAN SVIs, loopbacks, and sub-interfaces (NetBox `type.value == "virtual"`) had no description comparison in change detection at all, so a description-only edit on one of these interface types was silently dropped. `netbox_filters_lib/interface_change_detection.py` now compares `description` for virtual interfaces and sets `_ip_changes.description_change`; `group_interface_ips()` (`netbox_filters_lib/l3_config_helpers.py`) now includes an interface flagged this way even when no IP addresses need adding; and `build_l3_config_lines()` emits a `description` line for `vlan`/`loopback`/`subinterface` types. Physical and LAG interfaces (L2 and L3) already pushed description correctly via `configure_physical_interfaces.yml`/`configure_lag_interfaces.yml`/`configure_mclag_interfaces.yml` and are unchanged; `build_l3_config_lines()` deliberately excludes `physical`/`lag` from the new description logic to avoid duplicating that push.

## [0.13.14] - 2026-07-16

### Added

- New `aoscx_ospf_router_facts` REST API fact (`tasks/gather_facts_rest_api.yml`), giving the OSPF router-id, configured areas, and passive interfaces per VRF/process-id (`{vrf: {process_id: {router_id, areas, passive_interfaces}}}`), alongside the existing `aoscx_ospf_interface_facts`. Both let a report-only playbook (`aoscx_configure_ospf: false`, `aoscx_gather_facts_rest_api: true`) compare what NetBox declares against what the device actually has configured.
- New `normalize_ospf_vrfs` filter (`netbox_filters_lib/ospf_filters.py`) that collapses the multi-VRF (`ospf_vrfs`) and legacy single-VRF (`ospf_1_vrf` + `ospf_areas`) NetBox OSPF config context formats into one shape. Used by both `configure_ospf.yml` and the new OSPF router facts query so the two stay in sync. See [docs/filter_plugins/ospf_filters.md](docs/filter_plugins/ospf_filters.md).

### Changed

- OSPF fact gathering (`aoscx_ospf_interface_facts`, `aoscx_ospf_router_facts`) no longer requires `aoscx_configure_ospf: true`. It now only requires `aoscx_gather_facts_rest_api: true` and the device's `device_ospf` custom field to be `true`, matching the pattern used for static route facts. This unblocks report-only/verification playbooks that gather OSPF facts via the role without pushing OSPF configuration.

### Fixed

- Legacy single-VRF OSPF config context (`ospf_1_vrf` + `ospf_areas`) silently failed to configure any areas: `configure_ospf.yml` copied `ospf_areas` entries (keyed `ospf_1_area`) straight into the normalized `areas` list without renaming the key to `area`, but the area-configuration loop reads `item.1.area`. Fixed by the new `normalize_ospf_vrfs` filter, which correctly maps `ospf_1_area` to `area`.
- `configure_ospf.yml` raised `object of type 'dict' has no attribute 'if_ip_ospf_network'` under ansible-core 2.19 for any OSPF-enabled interface missing the `if_ip_ospf_network` custom field (e.g. loopbacks, which typically only set `if_ip_ospf_1_area`). Ansible 2.19's templating engine raises `AttributeError` instead of returning `Undefined` when an unguarded missing-attribute lookup is stored into a dict/list literal inside a `{% set %}` block. Fixed by defaulting the lookup to an empty string (`| default('', true)`).
- `Build OSPF router facts from REST API responses` (`tasks/gather_facts_rest_api.yml`) raised `object of type 'str' has no attribute 'keys'`. The `areas` field on the `ospf_routers` REST endpoint is a child-table URI reference, not a reference-list attribute like `passive_interfaces`, so it never expands into a dict via `attributes=`/`depth=` on that endpoint - it always comes back as the raw sub-collection URL string. Fixed by querying the `.../ospf_routers/{process_id}/areas?depth=1` sub-collection directly for the area IDs, merged into `aoscx_ospf_router_facts` alongside the router-id/passive-interfaces query.
- `group_interface_ips` (`netbox_filters_lib/l3_config_helpers.py`) broke idempotency for OSPF interfaces with `if_ip_ospf_network` set to `nbma` or `point-to-multipoint`: its `_OSPF_TYPE_MAP` only mapped `point-to-point`, so those two types always compared as a mismatch against gathered facts even when already correctly configured, causing the role to flag them as needing a change on every run. Also fixed the same broadcast-default gap identified in `report_ospf.yml`: `broadcast` is the AOS-CX default network type, so a `null`/missing `ospf_if_type` in facts is now correctly treated as equivalent to `broadcast` rather than a mismatch. Replaced the partial hardcoded map with the same general `type.replace('-', '').replace('tt', 't')` transform used by the AOS-CX Ansible collection.

## [0.13.13] - 2026-07-09

### Fixed

- Changing a VLAN's `name` or `description` in NetBox was not propagated to the device. `configure_vlans.yml` only ever created VLANs (`state: create`, a no-op if the VLAN already exists) and updated IGMP/voice settings, never the name/description of an existing in-use VLAN. New `get_vlans_needing_name_update` filter compares desired NetBox `name`/`description` against `aoscx_enhanced_vlan_facts` (REST API facts, already queried with these attributes) and a new task in `configure_vlans.yml` pushes `aoscx_vlan` with `state: update` only when they differ.

## [0.13.12] - 2026-07-08

### Fixed

- Physical interfaces that are the parent of a dot1q sub-interface (`templates/int_phys.j2` and `tasks/configure_physical_interfaces.yml`) now explicitly enable routed mode (`routing`). Some AOS-CX hardware/firmware defaults physical ports to L2 (switching) mode, which previously left the parent unrouted and blocked sub-interface encapsulation. The runtime task compares against gathered device facts so `routing` is only pushed when the parent is not already routed.
- Physical and LAG interfaces configured with an L3 address (`netbox_filters_lib/l3_config_helpers.py` and `templates/int_lag.j2`) now explicitly enable routed mode (`routing`), to support platforms that default physical/LAG ports to L2 (switching) mode instead of L3. VLAN SVIs and loopbacks are unaffected, since they are always L3 by default on every platform. `templates/int_phys.j2` already emitted `routing` for L3 physical interfaces.

## [0.13.11] - 2026-07-08

### Fixed

- Update docs regarding ospf configuration
- Remove fail settings in ospf template

## [0.13.10] - 2026-07-08

### Fixed

- Change order in template to match copy and paste order into devices.

## [0.13.9] - 2026-07-07

### Fixed

- `tasks/configure_ospf.yml` failed with `object of type 'NoneType' has no len()` when configuring OSPF interfaces without an entry in `ospf_auth_keys` for the interface's VRF (i.e. no authentication configured). Jinja's `default('')` filter only substitutes for undefined values, not `None`, so `key_secret` stayed `None` and the subsequent `| length` check crashed. Fixed by using `default('', true)` to also substitute falsy/`None` values.

## [0.13.8] - 2026-07-07

### Fixed

- REST API static route fact gathering (`aoscx_static_route_facts`) no longer requires `aoscx_configure_static_routes: true`. It now only requires `aoscx_gather_facts_rest_api: true` and a non-empty `static_routes` config_context, matching the pattern used by other facts (e.g. VSX, DHCP relay). This unblocks report-only/verification playbooks that gather facts via the role without pushing static route configuration.

## [0.13.7] - 2026-07-07

### Added

- New static route management, configured from a `static_routes` NetBox config_context key (organised per VRF, JSON data model documented in [docs/STATIC_ROUTES_CONFIGURATION.md](docs/STATIC_ROUTES_CONFIGURATION.md)). Supports `forward`, `blackhole`, and `reject` route types via `arubanetworks.aoscx.aoscx_static_route`. New `aoscx_configure_static_routes` variable (default `true`), new `tasks/configure_static_routes.yml` (tag-dependent like OSPF/BGP — requires `static_routes`, `routing`, or `all` tag), and a new `get_static_route_changes` filter that pre-compares desired routes against REST API facts (`aoscx_static_route_facts`, gathered when `aoscx_gather_facts_rest_api: true`) since the underlying module is not idempotent. Cleanup of stale routes only runs in `aoscx_idempotent_mode`. Only a single next-hop per prefix is supported (no ECMP). `templates/gateway.j2` (ZTP/template-based config generation) also renders `static_routes` as `ip route`/`ipv6 route` CLI lines, auto-detecting the address family per prefix and emitting `nullroute`/`reject`/`distance`/`vrf` clauses as needed.
- New `vlan_voice_vlan` NetBox VLAN custom field. When `true`, `configure_vlans.yml` sets `voice: true` on `aoscx_vlan` (AOS-CX `voice` command) at creation, and updates in-use VLANs whose voice setting differs from the current device state. New `get_vlans_needing_voice_update` filter mirrors `get_vlans_needing_igmp_update`, comparing against the `voice` attribute in `aoscx_enhanced_vlan_facts`. The template-based config generator (`templates/vlan.j2`) also emits `voice` when the custom field is set.

### Fixed

- `templates/int_loopback.j2` (template-based config generation) generated `interface loopback0` instead of `interface loopback 0`. AOS-CX requires a space between `loopback` and the interface number, the same as `vlan` and `lag` interfaces (which already inserted the space correctly).

## [0.13.6] - 2026-07-01

### Added

- REST API fact gathering now queries VSX configuration (`/system/vsx`) when `custom_fields.device_vsx` is true. The response is stored as `aoscx_vsx_facts` with `device_role`, `system_mac`, `isl_port`, `keepalive_vrf`, `keepalive_src_ip`, and `keepalive_peer_ip`. Non-VSX devices skip the query entirely.
- New `vsx_config_diff` filter compares NetBox config_context VSX settings against `aoscx_vsx_facts`. Returns per-field diffs so `configure_vsx.yml` only pushes configuration when the device state differs from the desired state.
- REST API fact gathering now queries global STP configuration (`/system?attributes=stp_config&depth=1`). The response is stored as `aoscx_stp_global_facts` with `mstp_config_name`, `mstp_config_revision`, `priority`, and other STP settings.
- New `stp_global_config_diff` filter compares NetBox config_context MSTP settings (`mstp_config_name`, `mstp_config_revision`, `mstp_priority`) against `aoscx_stp_global_facts`. Returns per-field diffs and CLI lines so `configure_stp.yml` only pushes global MSTP configuration when the device state differs. Default priority is 8 when not set in config_context.

### Fixed

- REST API interface fact gathering now includes the `interfaces` attribute (LAG member list). Previously the attribute was missing from the query, causing the LAG membership reverse map to be empty. This made `get_interfaces_needing_config_changes` report all LAG member interfaces as needing reassignment even when correctly configured.

## [0.13.5] - 2026-06-30

### Changed

- Moved `netbox_filters_lib/` from `filter_plugins/netbox_filters_lib/` to the role root. Ansible's plugin loader was scanning the subdirectory and emitting warnings for every library module (`No module named 'ansible.plugins.filter.utils'`). No user-facing API change — all filters work identically.

## [0.13.4] - 2026-06-30

### Added

- New variable `aoscx_configure_icmp_redirect` (default: `true`) to control anycast gateway ICMP redirect configuration. Previously this task was only gated on `custom_fields.device_anycast_gateway` and could not be disabled via role variables.

### Fixed

- REST API VLAN query now includes `name`, `description`, `admin`, `type`, `voice`, and `oper_state` attributes. Previously only `mgmd_*` attributes were requested, causing `rest_api_to_aoscx_vlans` to fall back to default names like `VLAN15` instead of the actual configured names.

## [0.13.3] - 2026-06-30

### Changed

- NTP and DNS tags changed from `base_config`/`system` to `services`. These tasks depend on VRFs and could fail when run with `-t base_config` if VRFs were not configured. Use `-t services` (or `-t ntp`/`-t dns`) to target them individually.

### Fixed

## [0.13.2] - 2026-06-26

- **OSPF interface auth handling**: Replaced interface-level `aoscx_ospf_interface` usage with CLI-based `aoscx_config` in `tasks/configure_ospf.yml`. Interface area/network/auth are now handled in one path with explicit `md5 plaintext` or `md5 ciphertext` output based on `ospf_auth_keys[vrf].encrypted`. This avoids REST API ciphertext reprocessing and keeps encrypted vault values intact on-device.

## [0.13.1] - 2026-06-22

### Fixed

- Change of VRF on L3 interfaces is handled correctly.

## [0.13.0] - 2026-06-17

### Added

- Support for updated Ansible collection for AOS CX to 4.5.1, ugrade Ansible to 2.19.10

## [0.12.3] - 2026-06-12

### Added

- Configuration of IP helper based on Config Context and custom field on interface.

## [0.12.2] - 2026-06-01

### Fixed

- Configure correct mtu and description on already enabled interfaces

## [0.12.1] - 2026-05-14

### Added

- Port-access roles now support an optional `extra_lines` list in the NetBox config_context schema. Lines are appended verbatim to the `port-access role` CLI block, enabling any AOS-CX role attribute without requiring code changes. Roles that include `extra_lines` always push (REST API diff is bypassed for that role, since arbitrary CLI cannot be compared against structured facts).

## [0.12.0] - 2026-05-12

### Added

- STP interface configuration: new `configure_stp.yml` task applies per-interface spanning-tree settings (`bpdu-filter`, `bpdu-guard`, `port-type admin-edge`, `root-guard`) from NetBox custom fields (`if_stp_bpdu_filter`, `if_stp_bpdu_guard`, `if_stp_edge_port`, `if_stp_root_guard`). Change detection uses REST API `stp_config` facts so only differing settings are pushed.
- Global MSTP configuration in `configure_stp.yml`: applies `spanning-tree config-name`, `config-revision`, and optional `priority` from `config_context` when `mstp_config_name` is defined.
- New `aoscx_configure_stp` variable (default: `true`) to enable/disable all STP tasks. Supports the `stp` tag for targeted runs.
- REST API fact gathering now includes `stp_config` (depth=2) in the interface attribute query when `aoscx_configure_stp: true`, exposing per-interface STP state via `aoscx_enhanced_interface_facts`.
- New `stp_interface_changes` filter in `filter_plugins/netbox_filters_lib/stp.py` — pure function comparing NetBox desired state against device `stp_config` facts; returns only the interfaces and CLI lines that need to change.

## [0.11.4] - 2026-05-08

### Added

- add dns template
- add config task for hostname

### Fixed

- cleanup of debug events

## [0.11.3] - 2026-05-06

### Added

- configuration task for defult gateway for mgmt vlan

## [0.11.2] - 2026-05-06

### Added

- ssh server in default VRF (for management vlan)
- https server in default VRF (for management vlan)
- added defaut gateway in default vrf based on management VLAN ip address

## [0.11.1] - 2026-05-05

### Fixed

- Variable naming in port-access lldp groups

## [0.11.0] - 2026-05-05

### Added

- New filter `port_access_diff(desired, current)` that compares the
  desired `port_access` config_context against `aoscx_port_access_facts`
  (REST API fact gathering) and returns only the items that need to be
  configured. Compares LLDP/MAC group match-sets (sequence-number
  agnostic), role attributes (`description`, `poe_priority`, `trust_mode`
  vs REST `qos_trust_mode`, `vlan_trunk_native`/`vlan_access` vs
  `vlan_tag`, `vlan_trunk_allowed` range expansion vs `vlan_trunks`
  list), and device-profile associations (`enable`, `associate_role`,
  `associate_lldp_group`, `associate_mac_group`). When facts are missing
  the filter falls back to "push everything", so behaviour is unchanged
  for users who haven't enabled REST API fact gathering. 20 unit tests.
- `tasks/configure_port_access.yml` now consumes `port_access_diff` and
  loops only over the items that differ - skipping unneeded SSH
  connections and CLI pushes when the device already matches NetBox.
  A new debug summary prints `<changed>/<total>` per object kind.
- REST API fact gathering for port-access objects. When
  `aoscx_gather_facts_rest_api: true` and the device has a `port_access`
  dict in its NetBox config_context, a single GET to
  `/system/device_profiles?depth=5` returns every device-profile with its
  associated role, lldp-groups (with expanded match entries) and
  mac-groups inline. The new
  `port_access_facts_from_device_profiles` filter flattens that response
  into the `aoscx_port_access_facts` shape (`device_profiles`, `roles`,
  `lldp_groups`, `mac_groups`) used by `port_access_diff`. Replaces the
  earlier four separate REST queries; queries are skipped entirely on
  devices with no `port_access` config_context.
- The `port_access_diff` LLDP/MAC match comparison now also recognises
  the device-side REST field names (`system_name`, `system_description`,
  `sequence_number`) so depth=5 payloads diff correctly against
  desired-side keys (`sys_name`, `sys_desc`, `seq`).
- Port-access (device-profile) configuration. New tasks
  `tasks/configure_port_access.yml` (orchestrator) plus per-object
  includes `configure_port_access_lldp_group.yml`,
  `configure_port_access_mac_group.yml`,
  `configure_port_access_role.yml`,
  `configure_port_access_device_profile.yml`. Renders LLDP groups, MAC
  groups, port-access roles and port-access device-profiles from the
  `port_access` config_context dict and pushes via
  `arubanetworks.aoscx.aoscx_config` (network_cli). New variable
  `aoscx_configure_port_access` (default `true`); auto-skipped on devices
  whose NetBox config_context has no `port_access` dict (no custom field
  required). Wired into `tasks/main.yml` after L2 interfaces, before
  OSPF. Tags: `port_access`, `device_profile`, `layer2`.
- New template `templates/port_access.j2` rendering AOS-CX
  `port-access lldp-group`, `port-access mac-group`, `port-access role` and
  `port-access device-profile` blocks from the `port_access`
  config_context dict. Included from `templates/aoscx.j2` between the
  management interface and LAG interface sections (used when
  `aoscx_generate_template_config: true`).
- New variable `aoscx_configure_vlans_all` (default `false`). When set to
  `true`, the role skips the "VLANs in use on interfaces" detection and
  treats every VLAN that NetBox returns for the device as in use, so all
  NetBox-scoped VLANs are created on the device and protected from
  idempotent cleanup. Useful for access/edge switches.
- VLAN change identification now includes VLAN IDs referenced by
  `port_access` roles in NetBox config_context (`vlan_trunk_native`,
  `vlan_trunk_allowed`, `vlan_access`). These VLANs are auto-created on the
  device and protected from idempotent cleanup. Range and list syntax
  (e.g. `"11-13"`, `"11,13,15-20"`) is supported.
- New filters: `extract_port_access_vlan_ids`, `parse_vlan_id_spec`.
- `get_vlans_in_use` accepts a third optional `port_access` argument
  (backward compatible).

## [0.10.6] - 2026-05-03

### Fixed

- Order of configuration depending on VRFs
- Cleanup documentation

## [0.10.5] - 2026-04-30

### Added

- Manage IGMP snooping pr VLAN

## [0.10.4] - 2026-04-29

### Fixed

- Remove OSPF authentication on Loopback interfaces

### Added

- OSPF passive interfaces
- Posibility to exclude interfaces from OSP authentication.

## [0.10.3] - 2026-04-28

### Added

- OSPF authentication on interfaces

### Fixed

- filter plugins and testing doc - exclude VLAN on subinterfaces
- configuration templates config order

## [0.10.2] - 2026-04-27

### Fixed

- exclude VLAN ID on subinterfaces to be created as VLAN

## [0.10.1] - 2026-04-23

### Fixed

- added tests
- correction to tests
- cleaning up documentation

### Added

- path in config generation using variable

## [0.10.0] - 2026-04-12

### Added

- no icmp redirect when using active gateway.
- config generation (not feature complete)

## [0.9.4] - 2026-04-11

### Fixed

- Disable physical interface check on mgmt did not work

## [0.9.3] - 2026-04-09

### Fixed

- Documentation cleanup

## [0.9.2] - 2026-04-09

### Fixed

- BGP documentation cleanup
- Documentation cleanup

## [0.9.1] - 2026-04-07

### Fixed

- bgp route reflector conf using device_roles

## [0.9.0] - 2026-04-07

### Added

- support DNS nameserver per vrf

### Fixed

- corrections and clarifications in docs
- uppdated example

## [0.8.0] - 2026-04-05

### Added

- ipv6 prefix-list
- route map for ipv6
- bgp ipv6 neighbours iBGP
- bgp ipv6 neighbours eBGP
- route maps import and export for ipv6

## [0.7.1] - 2026-04-03

### Fixed

- Documentation updated regarding VSF / VSX
- Remove IPv6 address from interface if removed / changed in NetBox

## [0.7.0] - 2026-03-28

### Removed

- aoscx_fast_mode variable is deprecated - it slowed things down.

### Fixed

- Don't try to create or update Vlan 1 it exist default

## [0.6.4] - 2026-03-26

### Changed

- Anycast gateway IPv6 change to configure ipv6 link-local if anycast address in NetBox is link-local address.
- Filter logic updated for removal of IPv6 addresses not in NetBox.
- Detect if link-local addres is not configured when anycast gateway is configure using link-local address.
- Documentation updated with new feature.

## [0.6.3] - 2026-03-11

### Changed

- Consolidate gather facts using rest api.
- Refactor IP Filters
- Refactor IP config tasks
- Refactor loopback interfaces
- Refactor gather enhanced facts using API

## [0.6.2] - 2026-03-07

### Fixed

- Docs - update to fetch latest tag from repo
- meta - updates to fields
- Example - created proper example ffor usage of the role

## [0.6.1] - 2026-03-07

### Removed

- ZTP - the fature was incompleat and didn't work good
- BGP - usage of config-contexts is removed

## [0.6.0] - 2026-03-07

### Added

- IP Prefix Lists from BGP plugin
- Route-Maps from BGP Plugin

## [0.5.1] - 2026-03-02

### Fixed

- Filter out mgmt interface when not compare existing and new config.

## [0.5.0] - 2026-02-25

First public release. See the [documentation](https://aopdal.github.io/ansible-role-aruba-cx-switch/) for full details on all features.

### Added

- NetBox as source of truth for switch configuration
- VRF configuration with route distinguisher, import/export targets
- VLAN management with create and idempotent cleanup
- L2 interface configuration (access, trunk, LAG, MC-LAG)
- L3 interface configuration (physical, LAG, loopback, VLAN, sub-interfaces)
- BGP routing protocol with VRF support
- OSPF routing protocol configuration
- EVPN/VXLAN overlay support with VNI mappings
- VSX (Virtual Switching Extension) support
- Anycast gateway / active-gateway IP configuration
- Idempotent mode for detecting and cleaning stale configuration
- Enhanced fact gathering via REST API for full IPv6 and VSX data
- 36 custom filter plugins across 2 plugin files
- ZTP (Zero Touch Provisioning) support
- CI/CD with GitHub Actions (lint, syntax check, unit tests)
- Comprehensive documentation site (MkDocs)
- Branch protection and CODEOWNERS for contribution workflow

[Unreleased]: https://github.com/aopdal/ansible-role-aruba-cx-switch/compare/v0.5.0...HEAD
[0.5.0]: https://github.com/aopdal/ansible-role-aruba-cx-switch/releases/tag/v0.5.0
