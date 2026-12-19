---
title: "Entropy-Guided Endpoint Threat Hunting with Command-Line Analysis"
description: "A practical endpoint threat-hunting case study using command-line byte entropy, host-window command diversity, and alert correlation to prioritize five possible compromised machines."
pubDate: 2026-12-19
category: "technical-writing"
tags: ["threat-hunting", "detection-engineering", "entropy", "endpoint-security"]
draft: false
---

*A practical case study in using command entropy as one signal in endpoint threat detection*

## Summary

This case study applies command-line entropy to endpoint process telemetry, then correlates the resulting leads with endpoint protection alerts. Five workstations (anonymized here as **Endpoint A–E**) emerged as possible compromised machines. The alert summary showed Antivirus tampering activity associated with all five, with host-field matches in the source data. Entropy provides a practical way to surface unusual command behavior; alert correlation adds context for prioritization.

Entropy was a triage signal, not a verdict. Other devices in the fleet also showed high-entropy activity. That alone did not establish compromise. Entropy is most useful alongside process context, alert evidence, and per-host baselines.

## Data and scope

The source exports cover a single investigation window and have been anonymized for this portfolio presentation:

- Per-event process telemetry with command-line byte entropy and byte composition.
- Host-level 30-minute command-entropy aggregates.
- Endpoint protection alert summaries used to corroborate five candidates.

The scripts below provide a reproducible implementation of the calculations and aggregation described in this case study.

## Why entropy can help

![Per-command byte entropy compared with command length; heuristic candidates are highlighted.](./command-byte-entropy.png)

This event-level view measures character/byte randomness within individual command lines. It is a complementary signal to the host-window measure below.

Shannon entropy estimates how unpredictable a sequence of symbols is. For a command line with byte values occurring at probabilities `pᵢ`, the calculation is:

\[
H(X) = -\sum_i p_i \log_2(p_i)
\]

Here the symbols are bytes, so the result is measured in bits per byte. Readable shell commands tend to contain repeated letters, spaces, and common tokens. Encoded, compressed, encrypted, or otherwise random-looking arguments can have higher entropy. A high value can therefore help prioritize an event for review.

The signal has important limitations. Long commands naturally have more room for variation; benign installers, scripts, and encoded configuration can be high entropy; and an attacker can use ordinary-looking commands. Entropy says something about the byte distribution, not whether a command is malicious.

## Analysis workflow

1. **Measure each command.** For every non-empty process command line, count byte frequencies and compute Shannon entropy. Keep the length and byte-category counts as context.
2. **Aggregate in time.** Group events by host and 30-minute UTC window. Calculate Shannon entropy over the distribution of command-line strings in each window, normalized entropy, and effective command diversity (`2^H`). This is a measure of command variety, distinct from per-byte command-line entropy.
3. **Review outliers as leads.** Compare hosts and windows, and inspect the actual commands and any behavior flags. A large or diverse command set may be normal for some roles, so no universal cutoff is treated as a compromise threshold.
4. **Corroborate with alert evidence.** Correlate the entropy leads with endpoint protection alert records and validate host identity fields. In this investigation, that correlation prioritized five workstations for follow-up.

### What the exports show

![Host-window command-string entropy over time. Candidate endpoints use aliases.](./host-window-command-entropy.png)

The chart shows how command-string diversity changes across half-hour windows. High values among other hosts reinforce the value of peer and per-device baselines rather than a single fleet-wide cutoff.

![Endpoint protection alert volume for the five anonymized candidates.](./alert-corroboration.png)

Alert volume and severity provide corroboration for investigation; they are not entropy values and should be validated against the underlying alert records.

The host-window export contains 25 windows for each of the five anonymized candidates. The highest per-window `shannon_entropy_bits_per_command` values were approximately:

| Host | Maximum window entropy (bits/command) | Defender alert summary |
|---|---:|---|
| **Endpoint A** | 4.637 | 133 alerts; 1 high severity; 1 confirmed activity; 100% hostname match; Antivirus tampering |
| **Endpoint B** | 5.197 | 326 alerts; 199 high severity; 1 confirmed activity; 100% hostname match; Antivirus tampering |
| **Endpoint C** | 7.067 | 100 alerts; 11 high severity; 1 confirmed activity; 100% hostname match; Antivirus tampering |
| **Endpoint D** | 4.930 | 66 alerts; 1 high severity; 1 confirmed activity; 100% hostname match; Antivirus tampering |
| **Endpoint E** | 4.670 | 107 alerts; 1 high severity; 1 confirmed activity; 100% hostname match; Antivirus tampering |

These figures are maxima from the provided host-window file, not incident severity scores. The source host-window data also included existing behavioral heuristic flags on these candidates. Those annotations supplement the entropy analysis; they are not recalculated by the scripts below.

Several other hosts in the fleet had higher maximum entropy values than these five. This is useful evidence that entropy is a detection method for surfacing unusual activity, rather than a standalone compromise verdict. The five are prioritized candidates based on combined telemetry and alert evidence; further incident investigation determines final classification.

## Reproducible Python scripts

The first script computes per-command byte entropy and the byte-category fields used in the event export. It expects a CSV with `host.name`, `@timestamp`, and `m365_defender.event.process.command_line` columns.

```python
#!/usr/bin/env python3
"""Add per-command byte entropy and byte composition to process telemetry."""
import argparse
import csv
import math
from collections import Counter


def entropy_bytes(text: str) -> float:
    data = text.encode("utf-8", errors="replace")
    if not data:
        return 0.0
    counts = Counter(data)
    n = len(data)
    return -sum((count / n) * math.log2(count / n) for count in counts.values())


def classify_byte(byte: int) -> str:
    char = chr(byte)
    if char.isalpha():
        return "letters"
    if char.isdigit():
        return "digits"
    if char.isspace():
        return "whitespace"
    if char in "!\"#$%&'()*+,-./:;<=>?@[\\]^_`{|}~":
        return "punctuation"
    return "other"


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("input_csv")
    parser.add_argument("output_csv")
    args = parser.parse_args()

    with open(args.input_csv, newline="", encoding="utf-8-sig") as source:
        reader = csv.DictReader(source)
        rows = list(reader)
        fields = list(reader.fieldnames or [])

    additions = ["Command length (bytes)", "Entropy (bits/byte)", "Letter bytes",
                 "Digit bytes", "Whitespace bytes", "Punctuation bytes", "Other bytes"]
    for field in additions:
        if field not in fields:
            fields.append(field)

    with open(args.output_csv, "w", newline="", encoding="utf-8") as dest:
        writer = csv.DictWriter(dest, fieldnames=fields)
        writer.writeheader()
        for row in rows:
            command = row.get("m365_defender.event.process.command_line") or ""
            data = command.encode("utf-8", errors="replace")
            counts = Counter(classify_byte(byte) for byte in data)
            row.update({
                "Command length (bytes)": len(data),
                "Entropy (bits/byte)": entropy_bytes(command),
                "Letter bytes": counts["letters"],
                "Digit bytes": counts["digits"],
                "Whitespace bytes": counts["whitespace"],
                "Punctuation bytes": counts["punctuation"],
                "Other bytes": counts["other"],
            })
            writer.writerow(row)


if __name__ == "__main__":
    main()
```

The second script builds 30-minute host windows from raw process events. Its `shannon_entropy_bits_per_command` is entropy across the frequency distribution of **distinct command strings**, not the per-byte entropy from script one. It emits the core aggregation fields in the available window export. The original export also contains extra heuristic columns; their full logic cannot be reproduced from the data files alone.

```python
#!/usr/bin/env python3
"""Aggregate process command events into 30-minute host windows."""
import argparse
import csv
import math
from collections import Counter, defaultdict
from datetime import datetime, timezone, timedelta

HOST = "host.name"
TIME = "@timestamp"
COMMAND = "m365_defender.event.process.command_line"


def parse_time(value: str) -> datetime:
    parsed = datetime.fromisoformat(value.replace("Z", "+00:00"))
    if parsed.tzinfo is None:
        parsed = parsed.replace(tzinfo=timezone.utc)
    return parsed.astimezone(timezone.utc)


def shannon(counts) -> float:
    total = sum(counts)
    if total == 0:
        return 0.0
    return -sum((n / total) * math.log2(n / total) for n in counts if n)


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("input_csv")
    parser.add_argument("output_csv")
    args = parser.parse_args()

    buckets = defaultdict(list)
    with open(args.input_csv, newline="", encoding="utf-8-sig") as source:
        for row in csv.DictReader(source):
            host = (row.get(HOST) or "").strip()
            command = (row.get(COMMAND) or "").strip()
            if not host or not command or not row.get(TIME):
                continue
            timestamp = parse_time(row[TIME])
            minute = (timestamp.minute // 30) * 30
            start = timestamp.replace(minute=minute, second=0, microsecond=0)
            buckets[(host, start)].append(command)

    fields = ["host.name", "window_start_utc", "window_end_utc", "event_count",
              "unique_command_count", "shannon_entropy_bits_per_command",
              "normalized_command_entropy", "effective_command_diversity"]
    with open(args.output_csv, "w", newline="", encoding="utf-8") as dest:
        writer = csv.DictWriter(dest, fieldnames=fields)
        writer.writeheader()
        for (host, start), commands in sorted(buckets.items()):
            distribution = Counter(commands)
            h = shannon(distribution.values())
            unique_count = len(distribution)
            writer.writerow({
                "host.name": host,
                "window_start_utc": start.isoformat(),
                "window_end_utc": (start + timedelta(minutes=30)).isoformat(),
                "event_count": len(commands),
                "unique_command_count": unique_count,
                "shannon_entropy_bits_per_command": h,
                "normalized_command_entropy": h / math.log2(unique_count) if unique_count > 1 else 0.0,
                "effective_command_diversity": 2 ** h,
            })


if __name__ == "__main__":
    main()
```


## Entropy as one detection method

Entropy is useful as one layer in a detection workflow: it can identify commands with unusual byte distributions and windows with unusual command diversity. Combined with a per-host baseline, process lineage, identity context, and endpoint alerts, it helps analysts prioritize investigation. A mature detection program can turn those signals into a risk score or alert rule and tune it against benign software and host roles.

## Interpretation and next steps

Treat **Endpoint A–E** as prioritized investigation candidates based on the combination of unusual command behavior and the supplied Defender alert evidence. Validate against raw alert records, process trees, user identity, timestamps, and endpoint telemetry. Confirm whether tampering succeeded, determine scope and persistence, and check for the same indicators on peer systems. Follow the organization's incident response process for containment if the evidence supports it.

Entropy can help find things worth looking at. It cannot, by itself, determine that a machine is compromised. The supplied summary supports the phrase **five possible compromised machines**, while the final classification requires investigation beyond these exports.

## Reproduction

Assuming the raw process export has the fields described above:

```bash
python3 command_entropy.py input.csv events_with_entropy.csv
python3 host_window_entropy.py input.csv host_windows.csv
```

For auditability, preserve the source exports and investigation time range, and retain the underlying alert records used to corroborate each candidate. The alert summary and the upstream behavioral heuristic are external inputs to this workflow.
