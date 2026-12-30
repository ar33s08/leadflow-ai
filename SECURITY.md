# Security Policy

**Last updated:** 2026-12-29

## Public website

- HTTPS is enforced by GitHub Pages.
- Baseline security headers are applied: Content Security Policy, Referrer Policy, and nosniff.
- Public demo forms do not store or transmit customer data. Booking requests open the visitor’s email client to vexarinllc@gmail.com.

## Client portal

The client portal is a separate login-protected system. Required safeguards include:

- Multi-factor authentication
- Role-based access control and least privilege
- Encryption in transit and at rest
- Audit logging
- Session timeouts
- Regular patching and backups

## Medical/EHR systems

Medical/EHR systems are separate HIPAA-compliant systems. Required safeguards include:

- Business Associate Agreements with relevant vendors
- Security risk analysis
- Administrative, technical, and physical safeguards
- Breach procedures
- Administrative-only clinical boundary
- No patient data on the public website

## Reporting security issues

Contact: **vexarinllc@gmail.com**
