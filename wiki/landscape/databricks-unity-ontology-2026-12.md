# Databricks Unity Ontology (2026-12)

On 2026-12-16 Databricks renamed Genie Ontology to Unity Ontology and moved it into Unity Catalog. Any MCP-compatible agent (Claude, ChatGPT, custom) can now read from it and write back. Ontology Manager is GA. The "open" claim is vendor-stated: the OSS release is an "initial implementation" on a branch. Watch: buy if you are already on Unity Catalog, and treat portability as unproven. Single vendor source, no independent confirmation.

## What is stated (2026-12-16)

- Genie Ontology knowledge (Snippets, Metric Views, Domains, Pages) carries forward. Genie keeps using it; the change is access for non-Genie agents.
- Most knowledge is learned automatically from data and from queries and artifacts users and agents create. Teams govern key concepts (e.g. "active customer") as Domains, Pages and Metric Views. "OntoRank" prioritises governed definitions over learned ones.
- Ontology MCP tools: `ontology_search`, `ontology_submit_feedback`, `ontology_create_page` (agent-drafted Pages go to a steward for review).
- Learned Snippets inherit permissions of their source assets; access is checked per calling user. Unity Gateway controls which agents connect.
- Import/export: RDF, OWL, OKF; Ossie "coming soon". Ontology Management API supports ontology-as-code.
- Vendor benchmark (built with Turing, earlier in 2026, about Genie Ontology): 91% correct vs 45% and 58% for two frontier agents, under half the tokens. Vendor-reported; not independently verified.
- "Open" and "governed" are the vendor's framing. The capture says the OSS release is an "initial open-source implementation ... on a branch in Unity Catalog OSS": data model and APIs, bulk ingestion APIs, MCP tools, a "lightweight" Manager UI. Ossie import/export is not yet shipped.
- Not in capture, unverified: a Latent Space piece reportedly describes the OSS release as an initial branch implementation, and a Unity Catalog co-creator reportedly disputes "open". Check both before citing.

## Build-vs-buy read

Buy if you are on Databricks and want one governed context layer across agents; permission inheritance is the real selling point. Do not assume portability: the production features (OntoRank, auto-learning, Manager) are not shown to be in the OSS branch, and the standards export is partial. If you run multi-vendor data, pilot the RDF/OWL export before committing. Build only if you already own a knowledge graph; Unity Ontology is positioned against Palantir-style ontologies and Snowflake's [[platforms/snowflake|Cortex Sense]].

## Source

- `raw/research/weekly-2026-12-23/01-databricks-unity-ontology.md` (Databricks blog, captured 2026-12-23)

## Related

[[platforms/databricks]] [[landscape/databricks-data-ai-summit-2026-06]] [[platforms/snowflake]] [[landscape/snowflake-summit-2026-06]]
