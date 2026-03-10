```markdown
# CI/CD Pipeline for houseappfactory

## Stages
1. Checkout
2. Unit Tests (TDD)
3. Static Analysis (go vet, staticcheck)
4. Security Scans (gosec, trivy)
5. Build (Docker multi-stage)
6. Integration Tests (optional)
7. Deploy to Test
8. Manual Approval
9. Deploy to Prod

## Security Controls
- Use Jenkins credentials store for Vault tokens and registry credentials.
- Run dependency scanning and fail builds on critical vulnerabilities.
- Use signed artifacts and reproducible builds where possible.
- Limit Jenkins agent permissions; use ephemeral agents.
- Audit logs: enable Jenkins audit plugin and Vault audit devices.

## Secrets Handling
- Do not store secrets in repo.
- Use Vault with least-privilege policies.
- Jenkins retrieves short-lived tokens from Vault for deployment steps.

```