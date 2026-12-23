# Business and Sustainability Model

## Context

FUTMinna Campus Transit OSS is a shuttle tracking API and mobile client that other Nigerian universities could deploy. The model has to allow for tight institutional budgets, unreliable power and internet, small campus IT teams and the sensitivity of location data.

## Option 1: Open-Core

The core (tracking, routes, arrival estimates, mobile app) is free. Advanced features such as analytics dashboards, fleet management and payment integration are sold under a commercial licence.

**Strengths**

- Universities can try the core at no cost
- Licence revenue does not require us to host anything
- Institutions can keep data on their own servers

**Weaknesses**

- Contributors may distrust the line between free and paid features
- Someone can rebuild the paid features in a fork
- Each campus needs staff able to run the system
- Two codebases have to be maintained

## Option 2: Managed SaaS

All the software is open source. Universities or transport unions pay a yearly fee for hosting, updates, backups, support and training.

**Strengths**

- No feature is locked, which builds community trust
- Little technical work for the university
- Recurring income tied to service quality
- One deployment process to maintain

**Weaknesses**

- We carry hosting costs, often priced in US dollars while income is in naira
- We are responsible for uptime and data protection
- Late institutional payments affect cash flow
- A competitor can host the same code

## Comparison

| Criterion | Open-Core | Managed SaaS |
|---|---|---|
| Community trust | Medium | High |
| Effort for the university | High | Low |
| Running cost for us | Low | High |
| Revenue predictability | Medium | Medium to high |
| Protection against copying | Commercial features only | Licence, brand and service quality |

## Recommendation: Managed SaaS

Campus IT teams are often stretched, so a hosted service solves a real problem, and keeping every feature open avoids disputes about what is paid. Self-hosting stays free.

- Start with a one-semester pilot on one campus
- Charge a yearly fee based on the number of shuttles
- Offer paid setup and training for universities that self-host
- Invoice before each session to limit late payment
- Cache routes on the phone and keep data payloads small for weak networks

## IP protection

- **Licence:** AGPLv3. Anyone who modifies the software and offers it over a network must make their source available to its users.
- **Dual licensing:** a commercial licence for organisations that cannot accept AGPL terms. This requires contributors to grant relicensing rights through a Contributor Licence Agreement (CLA).
- **Trademark:** register the project name and logo so others cannot pose as the official service.
- **Secrets:** keys, credentials and university data never enter the repository.

## Community trust

- Features released as open source stay open source
- The CLA is short, public and explained in plain language
- A public roadmap, with decisions recorded in issues
- Location data handled under the Nigeria Data Protection Act 2023: collect only what is needed, state why, limit how long it is kept and do not track students' movements
- Universities can export their data and move to self-hosting at any time

## Risks

| Risk | Response |
|---|---|
| Too few paying universities | Keep costs low during the pilot and seek grants or sponsors |
| Server or network outage | Monitoring, backups and clear service levels |
| Maintainers graduate | Document everything and train new maintainers each session |