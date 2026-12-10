# Microsoft-Entra-ID-Adding-a-Custom-Subdomain-Lab
A short, beginner-level write-up of a hands-on identity management lab where I added a custom subdomain to a Microsoft cloud tenant.

> **Environment note:** This was a temporary training lab. The tenant, accounts, and domain no longer exist, and no real organizational data was involved. All names in this repo are placeholders.

## Table of Contents
- [Summary](#summary)
- [Skills Demonstrated](#skills-demonstrated)
- [Tools Used](#tools-used)
- [Exercises](#exercises)
- [Key Takeaways](#key-takeaways)
- [What I'd Do Differently in Production](#what-id-do-differently-in-production)
- [Screenshots and Reflections](#screenshots-and-reflections)
- [Glossary](#glossary)

## Summary
I signed in to a lab tenant as a Global Administrator and added a subdomain (`sales`) in front of the tenant's default `.onmicrosoft.com` domain. I learned that the Entra admin center hands this job off to the Microsoft 365 admin center when the domain is an `.onmicrosoft.com` one. I skipped DNS setup because the lab did not require it.

## Skills Demonstrated
- Navigating the Microsoft Entra admin center and Microsoft 365 admin center
- Working with a privileged administrator role and MFA sign-in
- Understanding how a tenant's domain names relate to its identity namespace
- Following a multi-portal admin workflow and documenting it clearly

## Tools Used
- Microsoft Entra admin center
- Microsoft 365 admin center
- A temporary lab tenant (Global Administrator account)

## Exercises
| # | Exercise | Write-up |
|---|----------|----------|
| 1 | Create a custom subdomain | [docs/exercise-1-custom-subdomain.md](docs/exercise-1-custom-subdomain.md) |

## Key Takeaways
- A tenant's domain names decide how user sign-in names and email addresses look.
- Some domain tasks live in a different admin portal than you'd expect.
- Adding a domain is not the same as verifying it or wiring up DNS.
- Domain and identity changes need a privileged role, so access should be tightly controlled.

## What I'd Do Differently in Production
- Use a dedicated admin account with MFA and least-privilege roles instead of a standing Global Administrator.
- Get approval and record the change before adding any domain.
- Plan the naming convention first (for example, which departments or regions get subdomains).
- Complete DNS verification, then check which users and services will use the new domain.
- Review audit logs afterward to confirm the change was made by the right person.

## Screenshots and Reflections
Add your own screenshots to `images/` and link them in the exercise write-up. See the prompts in the write-up for ideas.

## Glossary
See [GLOSSARY.md](GLOSSARY.md).
