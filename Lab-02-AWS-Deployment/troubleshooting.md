# Troubleshooting

| Symptom | Diagnosis | Resolution / verification |
|---|---|---|
| SSH key permission error on Windows | Private key ACL allowed an additional group | Restricted key permissions and successfully logged in |
| SSH connection timeout | Inbound SSH source no longer matched current public IP | Updated security group My IP rule; SSH succeeded |
| GitHub release download returned 404 | Requested URL did not contain an installation package | Downloaded official distribution and transferred via SCP |
| Installer directory could not be moved | Directory was already absent | Inspected application directory; no deletion needed |
| Public storefront redirected to localhost:8080 | Installer recorded tunnel address in shop URL table | Updated domain and domain_ssl fields to AWS DNS, cleared cache, verified public storefront |

## Key takeaways
- Distinguish network timeouts from authentication failures.
- Verify actual file paths before destructive commands.
- Check canonical application URLs after reverse proxies or tunnels.
- Do not publish secrets or expose database ports publicly.
