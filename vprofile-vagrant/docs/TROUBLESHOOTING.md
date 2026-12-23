# Troubleshooting journal — 15 December 2026

Personal lab experience, not production employment. Suggested fixes are not claimed as executed.

| Incident | Investigation / outcome | Status |
|---|---|---|
| Vagrant boot timeout | Later SSH access confirmed; exact remediation unknown | Partial |
| Maven heap exhaustion | WAR packaging exhausted Java heap; later WAR deployment observed; exact fix unverified | Partial |
| Nginx upstream hostname | Hostname resolution and Nginx startup verified | Verified |
| Private network interface | Private IP and browser access verified | Verified |
| HTTP 502 / firewall | Source-specific access from web01 to app01 TCP 8080; HTTP 200 verified | Verified |
| Database schema mismatch | Correct accounts schema populated; 10 users and remote SQL read verified | Verified |
| RabbitMQ connectivity | TCP and broker authentication verified; crash identified | Partial |
| RabbitMQ compatibility / permissions | Unsupported runtime pair and read permission pattern identified | Pending |
| Website login | JDBC authentication failure isolated; credential mismatch leading cause; final login unverified | Pending |
| Vim recovery file | Stale swap file removed after checking editor process; not proven cause of login failure | Verified |

## Troubleshooting method

Observe error → isolate layer → inspect logs and connectivity → make targeted change → retest → document.

## Useful diagnostics

- Host: `vagrant status`, `vagrant validate`
- web01: `getent hosts app01`, `curl -v http://app01:8080`
- Linux guests: `ip -br addr`, `ip route`, `sudo ss -lntp`, `sudo journalctl -u SERVICE -n 50 --no-pager`
- app01: inspect Tomcat logs and deployed JDBC configuration without exposing credentials.
- rmq01: `sudo rabbitmqctl status`, `sudo rabbitmqctl list_connections`

## Pending acceptance tests

- [ ] Reboot persistence of network and firewall configuration.
- [ ] Stable RabbitMQ message flow.
- [ ] Successful login and registration persistence.
- [ ] Source and deployed WAR configuration consistency; no secrets in Git.
