# Lab 02 — AWS Cloud Infrastructure & Application Deployment

**Status:** Completed demonstration | **Date:** November 2026

## Objective
Deploy PrestaShop 9.2.1 on Ubuntu EC2 with a separate private Amazon RDS MySQL database and a public AWS DNS address.

```mermaid
flowchart LR
  Browser -->|HTTP 80| EC2[EC2 / Apache / PHP / PrestaShop]
  Admin -->|SSH 22 restricted to admin IP| EC2
  EC2 -->|MySQL 3306| RDS[Private Amazon RDS]
```

## Results
- Provisioned EC2 and RDS in Stockholm.
- Verified application-user database connectivity and completed installation.
- Verified storefront through AWS public DNS on November 28.
- AWS Free plan dashboard showed $0 due and credit-covered usage at verification; this is not a guarantee of future charges.

## Documentation
- [Implementation](implementation.md)
- [Troubleshooting](troubleshooting.md)
- [Apache configuration template](configurations/prestashop.conf)
- [Screenshot checklist](screenshots/README.md)

## Lessons learned
Security groups control network reachability; database permissions control access after authentication. SSH tunnels protect installation traffic but can cause the application to record localhost as its canonical URL. Public cloud resources continue operating independently of the local workstation.

The deployment was HTTP-only, not production-ready. HTTPS, certificate validation for application-to-database traffic, backups and further hardening remain follow-up work. Live infrastructure identifiers and credentials are intentionally omitted.
