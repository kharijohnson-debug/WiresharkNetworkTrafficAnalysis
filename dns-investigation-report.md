# SOC Investigation Report — DNS Network Traffic Analysis

## 1. Investigation Details

| Field | Details |
|---|---|
| Analyst | Khari Johnson |
| Investigation Type | Network Security Analysis |
| Analysis Tool | Wireshark |
| Environment | macOS |
| Network Interface | Wi-Fi (en0) |
| Classification | Informational |
| Status | Investigation Completed |
| Disposition | No confirmed malicious activity |

## 2. Executive Summary

Conducted a SOC-focused network traffic investigation using Wireshark to examine DNS resolution behavior, identify potential security anomalies, and evaluate network communication patterns.

Approximately 25,086 network packets were captured, including 620 DNS packets. The investigation identified several unusually long domain names requiring further examination. However, no conclusive evidence of malicious DNS activity was identified within the analyzed capture.

## 3. Investigation Methodology

- Captured live network traffic using Wireshark.
- Applied targeted DNS display filters.
- Correlated DNS queries with corresponding responses.
- Examined transaction identifiers, response codes, resolved IP addresses, and response times.
- Investigated domain names exceeding 50 characters.
- Analyzed DNS statistics and traffic patterns using I/O Graphs.

## 4. Evidence and Observations

| Metric | Observed Result |
|---|---:|
| Total network packets | 25,086 |
| DNS packets | 620 |
| DNS queries | 310 |
| DNS responses | 310 |
| DNS retransmissions | 0 |
| Unsolicited DNS responses | 0 |
| DNS error responses | 0 |
| Average DNS response time | 22.98 ms |

## 5. Security Findings

### Finding 1 — DNS Resolution Behavior

The observed DNS query and response counts were balanced. No DNS retransmissions or error responses were reported.

### Finding 2 — Potential DNS Anomalies

Several DNS queries contained domain names exceeding 50 characters. These were associated with common cloud and web services.

Domain name length alone was insufficient to establish DNS tunneling or malicious activity.

### Finding 3 — Network Traffic Patterns

DNS query and response activity followed similar patterns throughout the capture. Individual traffic plots approached approximately 50 packets per second during peak activity.

## 6. Risk Assessment

**Classification:** Informational

**Confirmed compromise:** None identified.

**Escalation:** Not warranted based solely on the available evidence.

The limited capture duration prevents definitive conclusions regarding the overall security of the network.

## 7. Recommendations

- Establish a longer-term DNS traffic baseline.
- Monitor unusually long or repetitive DNS queries.
- Investigate unexpected DNS destinations.
- Correlate network anomalies with endpoint and SIEM logs.
- Conduct controlled simulations to evaluate DNS tunneling detection.

## 8. Final Disposition

The investigation was completed with no conclusive evidence of malicious DNS activity within the analyzed sample.

The project demonstrated practical skills in network monitoring, packet inspection, anomaly triage, evidence analysis, and security investigation reporting.

## 9. Supporting Evidence

Supporting screenshots, display filters, statistical analysis, and traffic visualizations are documented in the [Project README](README.md).
