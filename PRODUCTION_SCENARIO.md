# Production Scenario: Secret Exposure

## Scenario
A secret (API_KEY) was accidentally committed to the repository in secrets.txt and later removed.

## Steps if this happened in production:
1. **Rotate the exposed secret** immediately in all environments (production, staging, development).
2. **Notify stakeholders** (security, engineering, management) about the exposure.
3. **Audit repository history** to ensure all traces of the secret are removed (use tools like BFG or git filter-branch).
4. **Update secret management** to use a secure secret manager (e.g., Azure Key Vault, AWS Secrets Manager).
5. **Monitor for misuse** of the exposed secret (check logs, set up alerts).
6. **Document the incident** and review processes to prevent recurrence.

---

This process ensures the risk is mitigated and future exposures are less likely.