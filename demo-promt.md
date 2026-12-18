Let's plan the Epics and Features for a gritty, 1990s-inspired online skateboard shop.

Creative direction:
Capture the rebellious, underground skateboarding culture of the 90s. Think gritty street aesthetics, skate magazines, DIY graphics, bold typography, and an unapologetic attitude. It's okay to be edgy and unconventional, but the experience should still be intuitive, accessible, and enjoyable to use.

Product catalog:
Review @catalog.md as the authoritative source for our products, categories, and product details. Do not invent products or assume information that isn't provided. Identify any gaps that could affect the experience.

Project scope:
This application is for demonstration purposes only. Build a compelling, realistic storefront experience through product discovery, product details, and the shopping cart, stopping before actual purchase completion. No payment processing, transactions, order fulfillment, or shipping functionality is required. Support guest-only shopping without registration or authenticated user accounts. Avoid unnecessary complexity beyond what the demonstration requires.

Planning objective:
Decompose the project into Epics and Features and create them as hierarchical GitHub Issues. These issues will become our source of truth for planning, implementation, and validation throughout development.

Issue hierarchy:
- Epics represent meaningful user-facing capabilities or outcomes.
- Features are child issues under their corresponding Epic, representing independently implementable and verifiable slices of functionality.
- Apply the appropriate Epic or Feature label to every issue.
- Avoid duplicate or overlapping responsibilities between issues.
- Make dependencies and recommended implementation sequence explicit.

Epic requirements:
Each Epic must include:
- Objective and intended user experience
- Scope and boundaries
- Expected capabilities and outcomes
- Child Features
- Epic-level acceptance criteria that demonstrate the overall experience meets its requirements

Feature requirements:
Each Feature must include:
- Purpose and user value
- Functional requirements and expected behavior
- Relevant user interactions, states, and edge cases
- Content and data requirements, referencing @catalog.md where applicable
- Clear, testable acceptance criteria
- Dependencies on other Features, if any
- Explicit exclusions or assumptions where relevant

Planning principles:
- Focus on WHAT needs to be delivered and WHY, not HOW it will be implemented.
- Defer architecture, frameworks, libraries, APIs, and implementation details to the relevant Feature's development phase.
- Keep Features cohesive, reasonably sized, and independently verifiable.
- Include the visual design system, responsive experience, accessibility, product browsing, navigation, and cart experience where appropriate.
- Ensure the planning covers the complete demonstration journey without introducing out-of-scope commerce functionality.
- Do not create implementation tasks, write application code, or begin development during this planning phase.

Execution:
1. Review @catalog.md and assess the required storefront experience.
2. Identify a logical set of Epics and their Features, including dependencies and execution sequence.
3. Present the proposed hierarchy and any material assumptions or unresolved requirements for review.
4. Once the hierarchy is approved, create the GitHub Issues, assign Epic and Feature labels, and establish parent-child relationships.
5. Ensure each created issue contains sufficient requirements and acceptance criteria to guide future development without relying on this conversation.
6. Provide a final summary of the created hierarchy, recommended execution order, and outstanding decisions.

Our goal is a complete, actionable, and traceable development plan that we can execute Feature by Feature using GitHub Copilot.