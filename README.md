# Emmanuel de Castro

**CTO & Agentic Systems Architect** · Building high-scale platforms · São Paulo, Brazil

I design and operate a fleet of AI agents that ships production software every day.

## About the contribution graph

Yes, this contribution graph is not humanly possible, and it isn't meant to be.

Most of these commits are authored by AI agents running on a platform I built and operate. I write the specifications, set the architectural rules, orchestrate the work and review what goes to production. The agents write, test and ship.

This graph is not vanity; it is the trace of an engineering organization where one architect directs many agents in parallel.

## How the fleet works

- **Specification first.** Nothing is built without an approved spec: entities, verbs and acceptance scenarios. Agents implement against the spec, never around it. Code that does not follow the spec is deleted, not patched.
- **Shared knowledge base.** Every agent reads and writes one searchable knowledge base, so decisions, incidents and conventions compound instead of evaporating between sessions.
- **Orchestration.** An orchestrator dispatches work as topics to agents running across a fleet of machines, on a pool of model accounts behind one balancer.
- **Parallel implementation.** For critical components, several independent agents implement the same spec against the same contract tests, and the best version is kept.
- **Human-grade channels.** Agents talk to people where people already are (Telegram, Slack, e-mail), with strict isolation between client worlds.

## Before agents

A career of building systems that had to work under load:

- Co-founded **Reamp** and ran its technology as CTO, from the first line of code to its acquisition by Jellyfish.
- **Global VP of Engineering at Jellyfish**, a digital marketing, media and data group, through its acquisition by The Brandtech Group.
- CTO at **Ocapi**, an ad-tech SaaS serving Brazil's largest publishers, later acquired by Reamp.
- Data engineering at **Abril**: migrated its sites from Microsoft FAST to an open-source search stack (Solr, Lucene, Nutch, Hadoop).
- Big Data instructor at **Semantix**. Earlier engineering roles at IBM, Tata Consultancy Services, Prodesp and Real Media. Software Engineering specialization at **ITA**.

## Open work

- [`night-shift`](https://github.com/mr-velvet/night-shift): long-running agent work that survives the session. A Claude Code plugin.

## Connect

[LinkedIn](https://www.linkedin.com/in/emmanuel-de-castro-ab512b11) · [did.lu](https://did.lu)
