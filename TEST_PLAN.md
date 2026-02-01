# Proxion Suite: Manual Verification Plan

This document tracks the manual test cases required to ensure the **Proxion Universal Architecture** is functioning as intended across the Resource Server, Mobile PWA, and Browser Extensions.

## Track A: Perimeter Security (Warden)
| ID | Test Case | Expected Result | Status |
|----|-----------|-----------------|--------|
| W1 | Domain Blocking | Accessing a blocklisted domain (e.g., `doubleclick.net`) via the Pod Proxy should return a RESET/403. | [ ] |
| W2 | Stats Polling | The Mobile App "Security" tab should show "Warden Active" and update the "Blocked" counter. | [ ] |
| W3 | Perimeter Simulation | POST to `/warden/simulate` should return `blocked: true` for domains in the list. | [ ] |

## Track B: Unified Search (Lens)
| ID | Test Case | Expected Result | Status |
|----|-----------|-----------------|--------|
| L1 | Multi-Source Indexing | Searching for "index" or "movie" should return results from both local filesystem and Pod-mapped metadata. | [ ] |
| L2 | Capability Enforcement | Requesting `/lens/search` WITHOUT a `Proxion-Token` should return a 401 error. | [ ] |

## Track C: Memory Keeper (Archivist)
| ID | Test Case | Expected Result | Status |
|----|-----------|-----------------|--------|
| A1 | **QR Handshake** | Opening the extension for the first time displays a QR. Scanning/Entering ID on phone authorizes it instantly. | [ ] |
| A2 | One-Click Snap | Clicking "Capture to Stash" in the extension should POST the current URL and save it to the Resource Server. | [ ] |
| A3 | Manual Link Fallback | Pasting a long-lived Admin Token into the extension should bypass the QR handshake. | [ ] |

## Track D: Remote Access (Mirror)
| ID | Test Case | Expected Result | Status |
|----|-----------|-----------------|--------|
| M1 | Hardware Metrics | The "Remote" tab on mobile should show live CPU/RAM/Hostname. | [ ] |
| M2 | Power Controls | Clicking "Reboot" (from Mobile) should trigger system reboot (endpoint returns 200). | [ ] |
| M3 | Tunnel Exposure | Clicking "Open RDP" should run `New-NetFirewallRule` for Port 3389 (Check `Get-NetFirewallRule`). | [ ] |
| M4 | Tunnel Isolation | RDP/VNC ports should ONLY be accessible from `10.0.0.0/24`, not the public LAN. | [ ] |

## Track E: Physical Identity (Gateway)
| ID | Test Case | Expected Result | Status |
|----|-----------|-----------------|--------|
| I1 | Kill Switch (Physical) | "Kill" removes peer from WireGuard. | [ ] |
| I2 | Kill Switch (Logic) | "Kill" revokes token in Registry. | [ ] |
| I3 | **Zero-Trust Login** | Scanning Dashboard QR with Phone logs the Dashboard in as a Guest/User. | [ ] |
| I4 | Root Authority | Dashboard actions (Reboot/Kill) execute IMMEDIATEY (Result 200) without phone prompt. | [ ] |
| I5 | Action Confirmation | *Optional*: Use a non-root token to trigger `system/power` and verify "Pending Confirmation" alert on Phone. | [ ] |

---
> [!IMPORTANT]
> Always verify that `proxion-keyring` is running and the WireGuard interface is UP before conducting tests.
