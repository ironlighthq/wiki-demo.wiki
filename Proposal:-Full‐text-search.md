We need to implement full-text search for the product, and we need to decide which tech stack is the most suitable.

## Final Decision: 
TBD

## Summary Table

| Option           | Pricing             | Difficulty    | Pros                                   | Cons                                   | Popularity       |
|------------------|--------------------|---------------|----------------------------------------|----------------------------------------|------------------|
| **MySQL FT**     | Free (existing DB) | Low–Medium    | Simple, no new infra, free             | Weak relevance, poor at scale          | Small apps       |
| **Elasticsearch**| $150–800+/mo       | Medium–High   | Advanced search, scalable, popular     | New infra, ops heavy, learning curve   | Large SaaS apps  |
| **Algolia**      | $200–1,000+/mo     | Low           | Fast, easy, feature-rich, managed      | Cost, lock-in, less backend control    | Startups, SaaS   |


## Option A – MySQL Full-Text Search

**Implementation**  
- Use `FULLTEXT` indexes on relevant columns.  
- Queries via `MATCH ... AGAINST` syntax.  
- No new infrastructure, just schema changes and tuning.  

**Pros**  
- Already part of MySQL (no extra infra).  
- Easy to set up for simple keyword search.  
- No additional cost.  

**Cons**  
- Weak ranking and relevance compared to dedicated engines.  
- Doesn’t handle fuzzy matching or advanced search features well.  
- Performance degrades with large datasets.  

**Estimated Pricing**  
- Free (uses existing DB).  

**Difficulty**  
- Low for setup.  
- Medium for optimisation (indexes, query tuning).  

**Support**  
- Strong community and documentation (MySQL).  

**Popularity**  
- Common for smaller apps, less used in large-scale search.  

---

## Option B – Elasticsearch (self-hosted or managed)

**Implementation**  
- Deploy Elasticsearch cluster (self-hosted or cloud-managed like AWS OpenSearch).  
- Sync data from MySQL to Elasticsearch via ETL or application hooks.  
- Build search queries using Elasticsearch DSL.  

**Pros**  
- Very powerful search: fuzzy matching, relevance scoring, autocomplete, analytics.  
- Scales horizontally for large datasets.  
- Mature ecosystem and integrations.  

**Cons**  
- New infra to deploy/maintain.  
- Higher ops burden: monitoring, scaling, upgrades.  
- Learning curve for query DSL and cluster management.  

**Estimated Pricing**  
- Self-hosted: infra cost (e.g. 2–3 nodes, ~$150–300/month).  
- Managed (AWS OpenSearch/Elastic Cloud): $200–800/month depending on usage.  

**Difficulty**  
- Medium–High. Requires infra knowledge + ongoing tuning.  

**Support**  
- Official Elastic support available (paid).  
- Huge open-source community.  

**Popularity**  
- Very popular, widely used in SaaS and large-scale products.  

---

## Option C – Managed Search Service (e.g. Algolia, Meilisearch Cloud, Typesense Cloud)

**Implementation**  
- Push data to Algolia (via API or sync pipeline).  
- Use Algolia SDKs in app for instant search.  
- Configuration handled via hosted dashboard.  

**Pros**  
- Fast to set up, no infra maintenance.  
- Excellent relevance and typo tolerance out of the box.  
- Great developer experience, SDKs for all major languages/frameworks.  
- Very low latency, built-in analytics and A/B testing.  

**Cons**  
- Vendor lock-in.  
- Ongoing subscription costs scale with records and usage.  
- Less backend control compared to self-hosted Elasticsearch.  

**Estimated Pricing (Algolia)**  
- Free tier for small projects.  
- Paid plans: $1.00 per 1,000 search requests + record storage ($1 per 1,000 records/month).  
- Typical SaaS: $200–1,000+/month depending on traffic and dataset size.  

**Difficulty**  
- Low. Minimal setup required.  

**Support**  
- Strong commercial support.  
- Smaller community than Elasticsearch, but solid docs.  

**Popularity**  
- Popular for startups and teams that want fast delivery.  
- Common in e-commerce and SaaS with UI-focused search.  

---


---

👉 This illustrates why documenting multiple options in a GitHub wiki is valuable.  
It’s not about “right vs. wrong” — it’s about **trade-offs across cost, complexity, and scalability**.
