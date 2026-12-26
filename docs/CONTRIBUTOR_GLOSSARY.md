# Contributor glossary

This glossary explains terms used across the Intelligenza Umana foundation and its project ecosystem. Definitions follow the repository's documented sources of truth.

## Foundation and projects

**Foundation**  

The central Intelligenza Umana initiative that maintains shared philosophy, governance, standards and ecosystem coordination.

**Project**  

A separately maintained repository within the Intelligenza Umana ecosystem. Each project owns its local code and architecture.

**Project registry**  

The foundation's record of canonical project repository URLs and responsibilities. The GitHub organization catalog remains the live source for repository names, ownership and visibility.

**Project onboarding**  

The process for establishing a new project, including defining its scope, approving its creation, setting up its repository, applying required instructions and governance references, and registering its URL and responsibilities.

**Project attribution**  

The visible statement in an official project README that identifies the project as part of Intelligenza Umana and links to the foundation and its official project registry. Attribution alone is not proof of authenticity.

## Documentation and engineering

**Source of truth**  

The authoritative document or repository for a particular type of information. Consult the documented source rather than relying on copied or conflicting information.

**Context integrity**  

The practice of preserving accurate and verified project context by checking repository state, instructions, relevant sources, changes and discrepancies before and after work.

**Human-verified engineering**  

Engineering work in which the author understands and reviews the changed behavior and dependencies. Automated checks support human judgment but do not independently prove security or correctness.

**Handoff**  

A record of project state, verified findings, changed or unchanged sources, discrepancies, blockers and next steps that helps another contributor continue work accurately.

## Skills, tools and verification

**Skill**  

A packaged set of instructions that an AI agent host can load to perform a defined task. In this ecosystem, skills such as Project Lifecycle Skill live in independent repositories. Skill authors should document inputs, expected outputs, limitations and verification. See [AI-agent skill submissions](../CONTRIBUTING.md#ai-agent-skill-submissions).

**MCP**  

Model Context Protocol: a standard that lets an AI application use external tools and data through a defined interface. Intelligenza Umana includes MCP servers among the tools it aims to publish with licenses, documentation and verification. See [Goals](GOALS.md).

**Fixture**  

A prepared sample used so a check or test can be repeated with the same inputs. Use disposable synthetic fixtures rather than real repositories, credentials or personal data. See the [engineering standard](ENGINEERING_STANDARD.md).

**Static validation**  

Checks performed on files or a package without running the software or skill in its target environment. A static pass is evidence only of those checks; it is not proof that the skill or tool behaves correctly at runtime. See [AI-agent skill submissions](../CONTRIBUTING.md#ai-agent-skill-submissions) and [IU Skill Validator](https://github.com/Intelligenza-Umana/iu-skill-validator).

**Runtime evidence**  

A record of observed behavior after software or a skill is actually exercised in a named environment, such as a specific host and version. It should include the procedure, expected and observed results, and limitations, and it should be reported separately from static validation. See [AI-agent skill submissions](../CONTRIBUTING.md#ai-agent-skill-submissions) and [IU Skill Validator](https://github.com/Intelligenza-Umana/iu-skill-validator).
