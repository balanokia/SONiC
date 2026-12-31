# Topology Assurance (topovalid) HLD #

## Table of Content

- [1. Revision](#1-revision)
- [2. Scope](#2-scope)
- [3. Definitions/Abbreviations](#3-definitionsabbreviations)
- [4. Overview](#4-overview)
- [5. Requirements](#5-requirements)
- [6. Architecture Design](#6-architecture-design)
- [7. High-Level Design](#7-high-level-design)
- [8. SAI API](#8-sai-api)
- [9. Configuration and management](#9-configuration-and-management)
    - [9.1. Manifest](#91-manifest)
    - [9.2. CLI/YANG model Enhancements](#92-cliyang-model-enhancements)
    - [9.3. Config DB Enhancements](#93-config-db-enhancements)
- [10. Warmboot and Fastboot Design Impact](#10-warmboot-and-fastboot-design-impact)
- [11. Memory Consumption](#11-memory-consumption)
- [12. Restrictions/Limitations](#12-restrictionslimitations)
- [13. Testing Requirements/Design](#13-testing-requirementsdesign)
    - [13.1. Unit Test cases](#131-unit-test-cases)
    - [13.2. System Test cases](#132-system-test-cases)
- [14. Open/Action items](#14-openaction-items)
- [15. References](#15-references)

### 1. Revision

| Rev | Date    | Author                    | Change Description |
|:---:|:-------:|:-------------------------:|--------------------|
| 0.1 | 12/2026 | Balachandar Rajarathinam  | Initial version    |

### 2. Scope

This document describes `topovalid`, an optional SONiC feature that compares the **declared topology intent** of a node (CONFIG_DB) with the **LLDP neighbor and link attributes observed** by SONiC (APPL_DB), publishes an explainable verdict per port, and, only when the operator chooses, advises on or reacts to a confirmed cabling mismatch.

In scope: the `topovalid` container and its processes, the CONFIG_DB, STATE_DB and COUNTERS_DB schema, the operating modes, the CLI, the YANG and OpenConfig models, the build integration, the ZTP verification plugin and the syslog and event interface.

Out of scope: any change to `lldpd`, `lldp_syncd`, `orchagent`, `syncd` or SAI; a new LLDP stack; frame transmission; routing reactions; fabric-wide analysis (done by an off-box validator); LAG members as targets of a port hold; ports with several chassis on one segment; multi-ASIC.

### 3. Definitions/Abbreviations

| Term | Description |
|------|-------------|
| Intent | Per-port declaration of the expected neighbor and link attributes (`TOPOLOGY_INTENT`, optionally through `TOPOLOGY_PROFILE`) |
| Verdict | Result for one port: `MATCH`, `MISMATCH`, `WARN`, `NO_NEIGHBOR`, `INTENT_INVALID`, `NOT_IN_INTENT` |
| Enforced check | A check whose failure gives `MISMATCH`. Default: `chassis_id`, `port_id`, `swap_detect` |
| Mode | The one operator setting: `monitor`, `advisory` or `operator-override`. Each mode adds to the one before it |
| Episode | One run of a confirmed mismatch, from confirmation to withdrawal |
| Overlay record | `STATE_DB TOPOVALID_MITIGATION\|<port>`: a leased, volatile, derived record of what topovalid advertises for a port |
| Hold | `PORT admin_status` set to `down` by topovalid for a bounded time, then restored to `up` (`operator-override` only) |
| LLDP | Link Layer Discovery Protocol, IEEE 802.1AB |
| CVL | Config Validation Library |
| ZTP | Zero Touch Provisioning |

### 4. Overview

SONiC publishes LLDP neighbors but has no component that compares them with the topology an operator designed. Operators check cabling with scripts that log in to each node and diff `show lldp table` against a spreadsheet. This does not scale, is not continuous, and cannot be consumed by streaming telemetry. Link attributes that are on the wire (PVID, LAG state, maximum frame size, DCBX PFC and ETS) are never audited. Scripts that shut ports on a wrong intent file can take a fabric down.

`topovalid` is an opt-in container that closes this gap on the node:

```text
declared intent (CONFIG_DB) x observed LLDP (APPL_DB) -> per-check evidence -> per-port verdict
  -> classified defect -> mode-dependent reaction -> telemetry
```

The operator picks how far it may go with one setting:

| | `monitor` (default) | `advisory` | `operator-override` |
|---|---|---|---|
| Verdicts, defects, node summary | yes | yes | yes |
| Device configuration changed | never | never | temporarily, bounded, eligible ports only |
| One syslog ERR line per confirmed mismatch | no | yes (`TOPOVALID_ALARM_RAISED`) | yes |
| Port hold, probe, escalation | no (`would_hold` is shown as a dry run) | no | yes |
| Needs | nothing | nothing | `override_ack = true` |

In `monitor` and `advisory` topovalid writes only STATE_DB, COUNTERS_DB and events. `operator-override` is intended for operators who want a node-local, bounded reaction to a wrong cable and accept that the node then changes a port by itself.

### 5. Requirements

Functional:

- Detect a wrong peer, wrong peer port, swapped cables, and wrong capabilities or description (identity checks).
- Detect a wrong PVID, LAG state, maximum frame size, PFC priorities and ETS shares (attribute checks).
- Every verdict is explainable: each check returns the expected value, the observed value and a status.
- `monitor`: no change of the device and no mitigation syslog line. `advisory`: an overlay record, an event and one ERR syslog line per confirmed mismatch. `operator-override`: a bounded hold of an eligible port after a confirmed identity mismatch, then release and re-check with fresh LLDP.
- Operator dominance: a write by anyone else to the `admin_status` of a held port ends the hold; topovalid does not fight back. One operator command can release any hold without a topovalid process running.
- Publish results in STATE_DB, COUNTERS_DB and eventd, readable by the existing CLI conventions and gNMI DB targets, plus a reduced OpenConfig model.
- Write operator-visible state changes to syslog through a closed catalog of tokens, edge-triggered and rate-limited.
- Optional ZTP gate that waits for a node admission verdict.

Non-functional:

- No effect on `lldpd`, `lldp_syncd`, `orchagent`, `syncd` and SAI. If topovalid stops, LLDP and forwarding are unaffected and any hold is restored.
- Redis is the only interface between components; eventd carries no control.
- Build is opt-in (`INCLUDE_TOPOVALID`, default `n`); the feature is disabled by default; the default mode is `monitor`.
- Not privileged, no `NET_ADMIN`, no host network.
- CONFIG_DB is written by one process, through `ConfigDBConnector`, with a closed vocabulary: the single field `admin_status` of the table `PORT`.
- Idle cost far below one CPU core at 128 to 512 ports (section 11).

Not supported: see section 12.

### 6. Architecture Design

`topovalid` does not change the existing SONiC architecture. It is a new optional container that reads existing tables and writes its own. Below CONFIG_DB the port control path is the standard one: `portmgrd` applies the change and writes `APPL_DB PORT_TABLE`, `orchagent` programs the ASIC through SAI.

```mermaid
flowchart LR
  subgraph T["topovalid container (all communication over Redis)"]
    INT["intentd"]
    ENG["engine-adjacency<br/>engine-attribute"]
    MIT["mitigationd"]
    ENF["assured<br/>only CONFIG_DB writer"]
    TEL["telemetryd"]
  end
  CFG[("CONFIG_DB<br/>TOPOLOGY_INTENT, TOPOVALID_CONFIG, PORT")]
  APP[("APPL_DB<br/>LLDP_ENTRY_TABLE, PORT_TABLE")]
  ST[("STATE_DB<br/>TOPOVALID_*, TOPOLOGY_VALIDATION_TABLE")]
  CNT[("COUNTERS_DB<br/>TOPOVALID_COUNTERS")]
  LS["lldp_syncd (unchanged)"] --> APP
  CFG --> INT --> ST
  APP --> ENG --> ST
  ST --> MIT
  MIT --> ST
  MIT --> CNT
  ST --> ENF
  ENF -->|"PORT admin_status, operator-override only"| CFG
  ENF --> ST
  ST --> TEL --> ST
  CFG --> PM["portmgrd (unchanged)"] --> APP
```

Invariants:

- **I1.** Every process except `assured` writes only STATE_DB, COUNTERS_DB and eventd. None writes CONFIG_DB, APPL_DB or ASIC_DB, or runs a command.
- **I2.** `assured` writes CONFIG_DB only as its rules allow: `PORT admin_status` of an eligible port whose operator value is `up`, only while `mode = operator-override` and `override_ack = true`.
- **I3.** There is one writer for each topovalid table. `PORT admin_status` has two writers by design, the operator and `assured`, under the ownership contract of section 7.5.
- **I4.** The northbound transformer writes only operator intent (the mode, the acknowledgement and the expected chassis ID), validated by CVL like a CLI write.

The feature is built in, optional and registered in the feature framework (`FEATURE|topovalid`). It is not a SONiC Application Extension in this phase, and no change to the Application Extension infrastructure is needed.

### 7. High-Level Design

**Repositories changed**

| Repository | Change |
|---|---|
| `sonic-buildimage` | `docker-topovalid`, rules, `INCLUDE_TOPOVALID`, feature registration, service template, `sonic-yang-models` (two models) |
| `sonic-topovalid` (new) | the package: six processes and the shared library, unit tests |
| `sonic-utilities` | `config topovalid`, `show topovalid` |
| `sonic-mgmt-common` | Model `openconfig-topovalid` and its translib transformer |
| `sonic-ztp` | the read-only `topovalid-verify` plugin |

**Processes** (supervised by `supervisord`; all in `critical_processes`; if one exits the container restarts)

| Process | Role | Writes |
|---|---|---|
| `topovalid-intentd` | compile and validate `TOPOLOGY_INTENT` (profiles, waivers, fallback); report every error | STATE_DB `TOPOVALID_INTENT_STATE` |
| `topovalid-engine-adjacency` | identity checks: chassis ID, port ID, description, name, capabilities, swap detection | STATE_DB `TOPOVALID_ENGINE_RESULT` |
| `topovalid-engine-attribute` | PVID, LAG, maximum frame size, DCBX PFC and ETS | STATE_DB `TOPOVALID_ENGINE_RESULT` |
| `topovalid-mitigationd` | verdict join, hysteresis, mode gate, overlay record, hold requests, two node counters | STATE_DB `TOPOVALID_MITIGATION`, COUNTERS_DB `TOPOVALID_COUNTERS:node` |
| `topovalid-assured` | idle outside `operator-override`; validates and carries out hold requests | CONFIG_DB `PORT admin_status`, STATE_DB `TOPOVALID_OVERRIDE_STATE` |
| `topovalid-telemetryd` | consolidated per-port view, defects, node summary and admission, events | STATE_DB, eventd |

**Data flow.** `lldp_syncd` writes `LLDP_ENTRY_TABLE`. Both engines subscribe to it and write one result per port and engine; each result carries the digest of the intent and of the neighbor it used. `mitigationd` and `telemetryd` evaluate the verdict themselves with the same pure function after checking that both engines used the same snapshot, so neither waits for the other.

**7.1 Intent.** The effective entry of a port is the explicit `TOPOLOGY_INTENT` entry, leaf by leaf, then the `TOPOLOGY_PROFILE` it names. When `intent_fallback = device_neighbor`, a port with no entry uses `DEVICE_NEIGHBOR` (hostname only; such a port is never held). `admin = disabled` waives a port. The compiler checks ranges and enumerations and that two ports do not claim the same remote, and reports every error in STATE_DB and in one syslog line; a bad intent file cannot disable validation silently.

**7.2 Checks and verdict.** Each check returns `PASS`, `FAIL`, `UNKNOWN` (the peer did not advertise the TLV) or `SKIP`, with the expected and observed value.

| Verdict | Condition |
|---|---|
| `INTENT_INVALID` | the intent has an error |
| `NOT_IN_INTENT` | no intent for the port |
| `NO_NEIGHBOR` | intent, no neighbor. Never a mismatch and never held: LLDP gives no receipt, so silence is ambiguous |
| `MISMATCH` | a failed check that is in `enforce_checks` |
| `WARN` | only non-enforced checks failed, or any `UNKNOWN` |
| `MATCH` | otherwise |

**7.3 Mitigation controller (`mitigationd`).** Hysteresis: 3 consecutive `MISMATCH` verdicts over at least 10 s confirm an episode; 3 non-mismatch verdicts end it. Every overlay record is leased (60 s, renewed at half) and deleted and re-derived at start. A systemic guard (at least 25 percent of the intent ports and at least four) refuses holds and raises `intent-suspect`, because a wrong intent file is the likely cause. Eight states: `IDLE`, `PENDING`, `OBSERVED` (`monitor`), `ADVISED` (`advisory`), `HOLDING`, `HELD`, `PROBING`, `ESCALATED`.

**7.4 Hold cycle (`operator-override` only).** A port is held only if all of these are true: the mode is armed; the port has an explicit, non-waived intent entry; a failed check is in `hold_checks` (default identity checks); the port is not in `hold_exclude`; the node is not systemic; fewer than `hold_max_ports` (default 1) holds are active; the operator's `admin_status` is literally `up`; the port is not a PortChannel member. `assured` re-reads the live state and checks these itself; the request alone is never enough.

```text
confirmed mismatch -> HOLDING (CONFIG_DB admin down, wait for APPL_DB down) -> HELD (timer)
  -> release (admin up, wait for APPL_DB up) -> PROBING (fresh LLDP only)
      fresh mismatch: next cycle, hold doubles, at most hold_max_cycles (5)  ->  ESCALATED
      fresh match 3 times, or no neighbor in probe_secs                       ->  IDLE
```

With the defaults the hold lengths are 20, 40, 80, 160 and 300 s. LLDP data seen right after a release may be the old entry, so only an entry re-learned after the release counts during `PROBING`.

**7.5 Ownership contract for `PORT admin_status`.**

- While `assured` holds a port, the volatile STATE_DB row `TOPOVALID_OVERRIDE_STATE|<port>` (`HOLDING` or `HELD`) is the only record that topovalid owns the `down`. There is no CONFIG_DB table of topovalid.
- The restore value is always the constant `up`.
- Order: row `HOLDING`, CONFIG_DB `down`, wait for APPL_DB `down`, row `HELD`, start timer. Release is the reverse.
- A CONFIG_DB write by anyone else with a value different from the last one `assured` wrote ends the hold as `SUPERSEDED`; the port stays as the operator wrote it and is latched until the mismatch clears or `override reset`.
- On crash, restart, SIGTERM, mode change or feature disable, `assured` restores every port it holds from the rows before it does anything else.
- `config topovalid override release <port|all>` writes `up` and closes the row without any topovalid process. Without topovalid code: `config interface startup <port>`.

**7.6 Telemetry (`telemetryd`).** It publishes the consolidated `TOPOLOGY_VALIDATION_TABLE|<port>` (verdict, failed checks, per-check evidence, mitigation state), classified defects `TOPOVALID_DEFECT|<port>|<class>` (A1 miswire, A2 missing node, A3 rogue node, A4 one-way link, A5 role drift, A6 breakout drift) and `TOPOVALID_NODE|summary` (score, admission recommendation `pass`, `quarantine` or `fail`, counts per verdict). It is event driven, writes a row only when its content changed, and refreshes `last_update` at most every 30 s. It never writes the node counters.

**7.7 Syslog and events.** One closed catalog of 33 tokens (`TOPOVALID_<ID>`), each with a fixed severity and text; identity `topovalid#<process>`, facility `LOG_DAEMON`. Lines are edge-triggered (a state change, never a timer or a renewal), limited to 10 per (token, port) per 60 s with one `SUPPRESSED` summary, and sanitised to one line of at most 200 characters. Five tokens are ERR and a routine mismatch writes exactly one of them, `ALARM_RAISED`, once per episode. Events are defined in `sonic-events-topovalid.yang` and sent through eventd: `topology-mismatch`, `topology-recovered`, `mitigation-raised`, `mitigation-withdrawn`, `mitigation-state`, `hold-started`, `hold-released`, `hold-refused`, `hold-superseded`, `hold-escalated`, `defect-detected`, `node-admission-changed`, `intent-suspect`.

```text
ERR topovalid#mitigationd[412]: TOPOVALID_ALARM_RAISED: port=Ethernet4 topology mismatch confirmed: mode=advisory checks=chassis_id systemic=false; see 'show topovalid status Ethernet4'
```

**7.8 Platform dependencies.** None. topovalid is platform independent: no SAI call, no driver, no platform API.

**7.9 Build.** `INCLUDE_TOPOVALID` (default `n`) adds `docker-topovalid` and registers `FEATURE|topovalid` as `disabled` in `init_cfg.json`. The `sonic-topovalid` python3 wheel is built from the new submodule. The image is based on the config-engine docker and needs `libswsscommon` and `python3-swsscommon`.

### 8. SAI API

No SAI API is added, changed or called. A hold is an ordinary `PORT admin_status` change in CONFIG_DB, applied by `portmgrd`, `orchagent` and `syncd` with the SAI calls they already use for `config interface shutdown`. topovalid links no SAI library.

### 9. Configuration and management

#### 9.1. Manifest

topovalid is a built-in optional feature, not a package-manager Application Extension. Its `manifest.json` is generated at build time by the existing `generate_manifest` function from `rules/docker-topovalid.mk`:

```json
{
    "version": "1.0.0",
    "package": { "version": "1.0.0", "depends": [], "name": "topovalid" },
    "service": {
        "name": "topovalid",
        "requires": ["database"],
        "after": ["database", "lldp"],
        "asic-service": false,
        "host-service": true,
        "warm-shutdown": { "after": [], "before": ["swss"] },
        "fast-shutdown": { "after": [], "before": ["swss"] },
        "syslog": { "support-rate-limit": true }
    },
    "container": { "privileged": false, "volumes": [], "tmpfs": [] }
}
```

#### 9.2. CLI/YANG model Enhancements

**CLI.** New groups only; no existing command changes. All `config` commands use `ValidatedConfigDBConnector`, so every write is checked by CVL. Enabling the feature is the existing `config feature state topovalid enabled`.

```text
show topovalid summary                       mode, node admission, action counters, one row per port
show topovalid status <ifname>               verdict, failed checks, advice, would hold, per-check table
show topovalid intent [--effective] | profile | config | suggest [--profile <name>]
show topovalid mitigation | override         overlay records; ports held with the time left

config topovalid mode <monitor|advisory|operator-override> [--accept-sot-change]
config topovalid global [--confirm-count N --confirm-secs N --release-count N --hold-secs N
                         --hold-max-ports N --hold-checks ... --hold-exclude ... --escalation ...]
config topovalid intent add|del|unset|waive|unwaive <ifname> [--profile ...]
config topovalid profile add|unset|del <name> ...
config topovalid intent meta set|clear
config topovalid override release <ifname|all>
config topovalid override reset
```

`operator-override` is refused without `--accept-sot-change`; any other `mode` command clears the acknowledgement. `Command-Reference.md` in `sonic-utilities` will be updated with these commands.

**YANG.**

- `sonic-topovalid.yang`: `TOPOVALID_CONFIG`, `TOPOLOGY_PROFILE`, `TOPOLOGY_INTENT_META`, `TOPOLOGY_INTENT`. A `must` ties the acknowledgement to the mode: `mode != 'operator-override' or override_ack = 'true'`.
- `sonic-events-topovalid.yang`: the events of section 7.7.
- `openconfig-topovalid` (sonic-mgmt-common) is a top-level container `/openconfig-topovalid:topovalid`, served by the common application like `openconfig-mclag`. It is not an augmentation of `openconfig-lldp`, because that module is served by the dedicated LLDP application. The container holds `settings` (operating mode, acknowledgement), `interfaces/interface` (expected chassis ID as config; verdict, failed checks, mitigation state and per-check evidence as state) and `summary` (score, admission recommendation, mismatch count, the two action counters, discontinuity time). Four leaves are writable; the transformer writes only `TOPOVALID_CONFIG|global` (`mode`, `override_ack`) and `TOPOLOGY_INTENT|<port>` (`peer_chassis_id`, subtype).

#### 9.3. Config DB Enhancements

All new; no existing table is changed except that `PORT admin_status` can be written by `assured` as described in section 7.5.

| Table | Content |
|---|---|
| `TOPOVALID_CONFIG\|global` | `mode` (default `monitor`), `override_ack` (default `false`), `confirm_count` 3, `confirm_secs` 10, `release_count` 3, `lease_secs` 60, `systemic_pct` 25, `systemic_min_ports` 4, `score_pass_min` 98.0, `score_fail_below` 80.0, `undeclared_policy` (`report`, `ignore`), `intent_fallback` (`none`, `device_neighbor`), `override_epoch`; hold leaves: `hold_secs` 20, `hold_backoff` 2, `hold_max_secs` 300, `probe_secs` 45, `hold_max_cycles` 5, `hold_max_ports` 1, `confirm_wait` 10, `hold_checks`, `hold_exclude`, `escalation` (`release`, `quarantine`) |
| `TOPOLOGY_INTENT\|<port>` | `profile`, `admin` (`enabled`, `disabled` = waived), peer chassis ID and port ID with subtypes, peer name, description regex, capabilities, `expected_pvid`, `expected_max_frame_size`, `pfc_enable`, `ets_tc_bandwidth`, `enforce_checks`, `missing_tlv_policy` |
| `TOPOLOGY_PROFILE\|<name>` | the link-attribute and policy leaves of the intent |
| `TOPOLOGY_INTENT_META\|current` | provenance of the loaded intent: `source`, `revision`, `generated_at`, `description` |

**STATE_DB** (volatile, one writer per table): `TOPOVALID_INTENT_STATE`, `TOPOVALID_ENGINE_RESULT`, `TOPOVALID_MITIGATION`, `TOPOVALID_OVERRIDE_STATE`, `TOPOLOGY_VALIDATION_TABLE`, `TOPOVALID_DEFECT`, `TOPOVALID_NODE`. **COUNTERS_DB**: `TOPOVALID_COUNTERS:node` with `advised_actions`, `assured_actions` and `since`, written only by `mitigationd`.

Compatibility: a default image carries none of this (`INCLUDE_TOPOVALID=n`); an image with the feature disabled carries the models and the container image but starts nothing. No existing configuration is changed.

### 10. Warmboot and Fastboot Design Impact

- All topovalid state except the node counters is volatile and re-derived. After a boot, topovalid starts with an empty overlay, waits for LLDP, runs the hysteresis and only then can raise anything. Nothing acts on state from before a boot.
- The service stops before `swss` on warm and fast shutdown, as `lldp` does (`warm-shutdown` and `fast-shutdown` `before: swss` in the manifest). `assured` restores a held port on SIGTERM.
- topovalid does not add anything to the data plane or to the control plane programming path, so forwarding downtime is not affected.
- **Open:** the behavior of a STATE_DB hold row across warm boot, fast boot and a Redis restart is not yet examined (Q1 in section 14).

#### Warmboot and Fastboot Performance Impact

- The feature is disabled by default. When it is not compiled in, or disabled, no container starts and the boot path is unchanged.
- When enabled, the service starts after `database`, `swss`, `syncd` and `lldp` and is not on the critical boot chain. It performs no sleeps and no heavy templating on the boot path, and it can be started late.
- The container image adds one docker image to the installer; this is the only cost when the feature is compiled in but disabled.

### 11. Memory Consumption

- Not compiled (`INCLUDE_TOPOVALID=n`): none.
- Compiled but disabled by configuration: no container runs, no Redis rows, no memory growth. The cost is the docker image on disk.
- Enabled: six Python processes with `swsscommon`. Redis holds about four rows per intent port plus one overlay and one hold row per port in a mismatch.

Measured on one hardware platform (8 core, 16 thread x86 CPU, 8.0 Tbps switch ASIC with 36 ports), `monitor` mode, idle node. The 36 front-panel ports are real (link down, no neighbor); ports beyond 36 use synthetic intents and synthetic `LLDP_ENTRY_TABLE` rows refreshed every 10 s. Single runs.

| Ports in intent | topovalid CPU (share of one core) | Container memory |
|---|---|---|
| 36 | 0.33 % | 97 MiB |
| 128 | 1.4 to 1.5 % | 98 MiB |
| 256 | 3.3 % | 101 MiB |
| 512 | 5.7 to 6.2 % | 104 MiB |
| 512, 476 mismatching (steady) | 25 % (`mitigationd` 17 %) | not recorded |

Memory grows about 16 kB per port. The largest process at 512 ports is `telemetryd` (2.6 to 3.4 %). CPU grows linearly with the number of ports. Not measured: `operator-override` at scale, the hold cycle on hardware, real LLDP on every port, link flaps and warm boot.

### 12. Restrictions/Limitations

1. LAG members are never held. Their verdict is still computed.
2. A hold needs an explicit `TOPOLOGY_INTENT` entry and an operator `admin_status` of `up`. A port derived from `DEVICE_NEIGHBOR` is only advised.
3. Only identity checks (`hold_checks`) lead to a hold. An attribute mismatch is advised.
4. **LLDP is not authenticated.** A device with physical access to a link can forge a neighbor and cause a mismatch and, in `operator-override`, a hold of that port. Protection: two-step opt-in, `hold_exclude`, `hold_max_ports`, bounded and backing-off holds.
5. A segment with several chassis on one port shows several neighbors in turn and will mismatch. Put such ports in `hold_exclude`.
6. The hold record is volatile. A `config save` made during a hold stores `admin_status down`. This cannot be prevented, because SONiC has no pre-save hook. The syslog pair `ASSURED_PORT_DOWN` and `ASSURED_PORT_UP` identifies the episode. Operating rule: do not run `config save` while `show topovalid override` lists a hold.
7. A shutdown by the operator that equals topovalid's own write during a hold cannot be told from the echo; run `override release <port>` before shutting a port that may be held.
8. The episode memory (cycle count, latch) is lost at a container restart and at `config reload`. A reset never acts on stale data.
9. `override_ack` is a recorded consent, not an authentication.
10. The mitigation state is per node; correlation across nodes is left to an off-box validator.
11. Multi-ASIC is not designed.
12. The scoring formula and thresholds are a proposal.

### 13. Testing Requirements/Design

#### 13.1. Unit Test cases

All Python tests use injected clocks, stores and writers, so they need no Redis and no `swsscommon`. They are in the `sonic-topovalid` repository:

| Area | Covers |
|---|---|
| Identity, TLV and verdict | each check, missing TLVs, duplicate TLVs, subtype in equality, `aggregate` for every verdict |
| Intent | profiles, waivers, `DEVICE_NEIGHBOR` fallback, duplicate peers, range errors, removed leaves |
| Mitigation | hysteresis, mode gate, lease, systemic guard, `would_hold`, restart recovery |
| Hold cycle (`assured`) | order of writes, back-off, freshness, probe, escalation, operator dominance, every refusal reason, `recover()`, `shutdown()` |
| Syslog | catalog integrity, severity policy, event-to-token mapping against the events YANG, one ERR per episode, rate limit, a failing writer never raises |
| Structure scans | no write to CONFIG_DB, APPL_DB or ASIC_DB outside the one writer module; no shell call; one resident table handle per (connection, table) |
| Counters | the node counters have one writer and are never reset by a restart |

`sonic-utilities` unit tests for the CLI and the Go tests of the transformer (`xfmr_topovalid_test.go`) are part of the pull requests of those repositories.

#### 13.2. System Test cases

| # | Test | Expected |
|---|---|---|
| S1 | `advisory`; swap two cables | `MISMATCH`, `ADVISED`, defect A1 with evidence, no CONFIG_DB change, one `ALARM_RAISED` ERR line about 10 s later, one `MITIGATION_WITHDRAWN` after the repair |
| S2 | the same in `monitor` | `OBSERVED`, `would_hold` shown, no `ALARM_RAISED`, counters stay 0 |
| S3 | `operator-override` armed, wrong peer on an eligible port | `HOLDING`, `HELD`, admin down, release after `hold_secs`, fresh `MATCH` ends the episode |
| S4 | S3 with the cable still wrong | second hold twice as long, `ESCALATED` after `hold_max_cycles` |
| S5 | `config interface startup` during a hold | `SUPERSEDED`, no re-hold until the mismatch clears |
| S6 | kill the container during a hold | the port is `up` after the restart |
| S7 | `override release all` with all topovalid processes stopped | port up, row closed |
| S8 | at least 25 percent of the ports mismatch | `intent-suspect`, `ALARM_RAISED systemic=true`, no hold |
| S9 | LAG member, port in `hold_exclude`, port without intent, port with `admin_status` not `up`, port from `DEVICE_NEIGHBOR` | refused with the documented reason |
| S10 | flap one port at 1 Hz for 5 minutes | at most 10 lines per (token, port) per 60 s and one `SUPPRESSED` |
| S11 | gNMI SET of `operating-mode = operator-override` without, then with the acknowledgement | refused, then accepted |
| S12 | `config reload`, warm boot, fast boot and Redis restart with a `HELD` row | documents the behavior (open item) |
| S13 | 128 and 512 ports with LLDP churn | CPU and memory against section 11 |

### 14. Open/Action items

| # | Item |
|---|---|
| Q1 | Warm boot, fast boot, `config reload` and Redis restart with an active hold row (S12). A lost row is the case of limitation 6. |
| Q2 | Is an opt-in, node-local CONFIG_DB writer inside a feature container acceptable for the community, with a closed vocabulary (one field of one table) and a volatile STATE_DB record? If not, the `operator-override` tier is dropped and `monitor` and `advisory` stay; they do not depend on the answer. |
| Q3 | Hold and peer behavior with a peer that is not fast-start LLDP, and carrier or routing reaction when a port is administratively down, per platform. |
| Q4 | A hook or warning for `config save` during a hold (limitation 6). |
| Q5 | Multi-ASIC: a per-namespace service and a per-ASIC `assured`. |
| Q6 | Whether a protected-link flag (hold only ports the operator marks as MACsec protected) is wanted, against forged LLDP. |
| Q7 | The YANG models were checked with `pyang`. They still need to be loaded with `sonic-yang-mgmt` and libyang, and the transformer compiled and tested with gNMI. |
| Q8 | Adopt an episode across a restart, or keep the derived, volatile state (limitation 8). |
| Q9 | The ZTP plugin `topovalid-verify` needs its semantics reviewed with the ZTP owners. |
| Q10 | `Command-Reference.md` update and `sonic-utilities` CLI tests. |

### 15. References

- IEEE 802.1AB, Station and Media Access Control Connectivity Discovery (LLDP).
- RFC 7950 (YANG 1.1) and RFC 8407 (guidelines for YANG authors).
- [SONiC Application Extension HLD](https://github.com/sonic-net/SONiC/blob/master/doc/sonic-application-extension/sonic-application-extention-hld.md)
- [SONiC Event and Alarm Framework HLD](https://github.com/sonic-net/SONiC/blob/master/doc/event-alarm-framework/event-alarm-framework.md)
