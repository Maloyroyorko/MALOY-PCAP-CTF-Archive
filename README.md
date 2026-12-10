# MALOY-PCAP-CTF

30 synthetic PCAP challenges for network forensics, packet analysis and CTF practice.

Created by **Maloy Roy Orko — Web Security Insights**, with AI-assisted dataset preparation.

## Challenges

| Difficulty | Files | Count |
| --- | --- | ---: |
| Easy | `easy/capture_01.pcap` – `capture_10.pcap` | 10 |
| Medium | `medium/capture_11.pcap` – `capture_20.pcap` | 10 |
| Hardest | `hardest/capture_21.pcap` – `capture_30.pcap` | 10 |

- Flag format: `MALOY{...}`
- Capture size: approximately 1–2 MB each.
- One intended unique flag per capture.
- All traffic is synthetic and intended for offline analysis.

## Usage

Clone or download this repository and open any capture in Wireshark, TShark or another PCAP analysis tool. The numbered filenames avoid revealing solution methods.

## Integrity verification

From the repository root on Linux, run:

```bash
sha256sum -c SHA256SUMS
```

The answer key is distributed separately to avoid spoilers. Difficulty levels reflect intended recovery complexity, not measured solve rates.
