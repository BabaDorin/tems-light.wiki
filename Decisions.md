This page contains the most important decisions that impact the overall system architecture.

# D1 - Keep identity management as part of TEMS Resource server

### Status
Pending. To be decided as part of Phase 1.

### Context
Identity management is a separate concern from the business of TEMS. 
TEMS is about item and ticket management. It is an industry standard to extract everything which relates to managing user information, authorization, authentication to a separate application (Identity server) or to use an identity provider from the market, such as Azure AD.
However, identity management can be included as part of the resource server. ASP.NET Identity is Microsoft is one of the offerings that provide user and role management tools.

### Decision
The decision of including both - identity management and TEMS business into a single application derives from the idea of keeping the system as simple as possible, without adding too much complexity to the application's infrastructure which would translate to higher deployment costs.

However, the business logic layer will be completely detached from the idea that Identity is part of the business application. The idea is to keep TEMS business and identity management as separate concerns, even if they are part of the same application, so that it would be possible to switch to an external identity server if needed (as part of future releases or if any of the clients require that) without any significant code changes.

Everything that relates to identity management will be part of Infrastructure layer.

### Consequences
Adding identity management as part of TEMS application will increase the overall code-level complexity, as it will have to handle authentication, authorization, JWT token generation and validation, user and role management.
