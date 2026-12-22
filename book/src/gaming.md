# Gaming mode

Gaming mode is an opt-in layer over normal routing, queueing and background traffic. It
keeps the tunnel, kill switch and DNS leak protection unchanged and never turns a missing
measurement into a positive result.

| Task | Module | What it proves |
| --- | --- | --- |
| G-01 | `ordonnanz_gaming::profile` | JSONC profile schema and validation (`tests/fixtures/gaming/profile.jsonc`) |
| G-02 | `ordonnanz_gaming::discovery` | Labelled observations, source policy, TTL expiry, shared-CDN/DNS-front exclusion (`discovery.json`) |
| G-03 | `ordonnanz_gaming::measure` | Idle/loaded median, p95, loss and RFC 3550 jitter over a fixed window (`measurement.json`) |
| G-04 | `ordonnanz_gaming::select` | Weighted scoring, disqualification, sustained-switch hysteresis, cooldown, hourly cap, session pin (`selection.json`) |
| G-05 | `ordonnanz_gaming::qos` | nftables DSCP script and `fq_codel`/`cake` qdisc command plan |
| G-06/G-07 | `ordonnanz_gaming::pause` | Snapshot-first restore tokens, bounded 15..240 minute windows, automatic expiry, crash recovery, read-back verification on Windows/macOS/Linux with injected runners (`pause.json`) |
| G-08 | `ordonnanz_gaming::nat` | NAT type/regression checks and UPnP/NAT-PMP/PCP console port guidance (`nat.json`) |
| G-09 | `ordonnanz_gaming::modes` | One-toggle simple mode, expert changed markers, honest diagnostic decomposition (`modes.json`) |
| G-10 | `ordonnanz_gaming::evidence` | Sealed before/after/control bundles, verdict rules, no claim without a verified improved bundle, one-command rollback (`evidence.json`) |

## Claims and limits

{{#include media/gaming.html}}

- "Improved" requires at least `min_samples` samples per window, non-empty sample hashes, a
  control window when configured, control drift below `control_drift_ratio` of the claimed
  gap, and improvement in both median and p95.
- Background pause targets are per-platform: Windows covers Windows Update, Delivery
  Optimization/BITS and launcher sessions; macOS covers `softwareupdate --schedule` and
  launcher sessions; Linux covers apt timers and `20auto-upgrades`. Security updates stay
  exempt.
- Command runners are injected in tests, so command scripting, rollback and read-back are
  covered without touching the host. Real host update deferral was not executed on this
  macOS environment and is not claimed.
- The gaming crate is a library layer; profiles are parsed with `parse_profile` and
  measurement/selection/evidence results are data that the panel or daemon can surface.