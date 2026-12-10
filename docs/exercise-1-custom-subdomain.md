# Exercise 1: Create a Custom Subdomain

## Goal
Add a subdomain (`sales`) to my lab tenant's default `.onmicrosoft.com` domain, so I could see how a tenant's namespace can be divided up.

## Environment
Temporary lab tenant. Placeholder name used throughout: `<tenant-name>`.

## Steps
1. Signed in to the Microsoft Entra admin center with a Global Administrator account for the lab directory. I completed an MFA prompt during sign-in.
2. Opened **Domain names** under the Entra ID section of the left menu.
3. Selected **+ Add custom domain**.
4. Typed the subdomain in this format: `sales.<tenant-name>.onmicrosoft.com`.
5. Saw a message saying `.onmicrosoft.com` domains can't be managed from Entra, with a link to the Microsoft 365 admin center. I followed it.
6. In the Microsoft 365 admin center, went to **Domains** and selected **Add domain**.
7. Entered `sales.<tenant-name>.onmicrosoft.com`.
8. Selected **Use this domain**, then **Close** on the next screen. I did not set up DNS because the lab did not require it.

## What I Observed
- Entra redirected me to a different portal for this specific kind of domain.
- Sign-in required MFA even in a lab, which matched how admin accounts should be protected.
- **[ADD YOURS]** What did the Domains list look like after the change? Was the new domain's status what you expected?

## Lesson Learned
Entra and the Microsoft 365 admin center share the same tenant but expose different tasks, so knowing which portal to use saves time. The exercise also showed how a company's public DNS namespace connects to its tenant. I now understand that adding a domain is only part of the process, since DNS verification comes afterward in a real environment.

## Add Your Own
- **Screenshot ideas** (save in `images/`):
  - The Domain names page in Entra
  - The restriction message (blur the tenant name)
  - The Domains page after adding the subdomain
- **Reflection prompts:**
  - What surprised me about being redirected to another portal?
  - Why might a company want subdomains like this?
  - What would I want to check before doing this in a real tenant?

> Blur or crop any real tenant names, emails, or IDs in screenshots before uploading.
