<img src="assets/header.svg" alt="Jai Rajpal, AI Engineer, 5+ years in software engineering" width="100%">

I build AI features inside real products: the data pipeline, the model integration, and the APIs around them. My base is 5+ years of backend and full-stack work with Node.js, TypeScript, MongoDB, SQL and AWS.

**[LinkedIn](https://www.linkedin.com/in/jai-rajpal-7b06316b/)** · **[AI resources](https://github.com/jairajpal/ai-jairajpal-resources)** · **[Instagram](https://www.instagram.com/ai.jairajpal/)** · New Delhi, India

## Featured work: AI recommendations for Cilory

Cilory is a fashion e-commerce platform. I work on it at Dew Solutions, where I contributed to the recommendation system from event capture to the product query behind the results.

```mermaid
flowchart LR
    A["Web and app<br/>7 shopper events"] --> B["MongoDB<br/>per customer or guest"]
    B --> C["Scheduled job<br/>builds training CSVs"]
    C --> D["Amazon S3"]
    D --> E["AWS Personalize"]
    E --> F["Recommended for you"]
    E --> G["Similar viewed"]
    E --> H["Frequently bought together"]
```

- **Clickstream pipeline:** worked on real-time capture of product and category views, add-to-cart, wishlist, checkout, purchase and search clicks.
- **Recommendations:** built customer profile data collection and extended the product query that serves three kinds of recommendations.
- **Customer risk checks:** added return-ratio checks to the cart and payment APIs, with a job that automatically clears genuine customers.
- **Self-serve reporting:** wrote 10+ SQL reports covering stock, margins, late orders and carrier performance.
- **Large exports:** designed an asynchronous export service with duplicate-job protection, status tracking and cleanup.
- **Operations:** built procurement, vendor invoicing and catalogue admin workflows.

`Node.js` `MongoDB` `SQL` `AWS Personalize` `Amazon S3`

## More projects

| Project | What it is | My part |
|---|---|---|
| **Yoom** | Food ordering marketplace | White-label restaurant ordering apps, admin panel for tracking and subscriptions, Kounta POS integration |
| **ArkChat** | Real-time chat | TypeScript microservices |
| **Tamshiyah** | Bike rental and event registration | Led delivery across 4 surfaces |
| **The Spot** | On-demand car services, UAE | Delivered the platform as backend developer |
| **Raghav Tex** | Textile business management (personal project) | Full stack: Next.js, TypeScript, Express, PostgreSQL, live chat with Socket.IO |

These are client or private products, so their code isn't linked here.

## Open source: AI you can run yourself

From [ai-jairajpal-resources](https://github.com/jairajpal/ai-jairajpal-resources), the code behind my videos:

- **[LLM evals starter](https://github.com/jairajpal/ai-jairajpal-resources/tree/main/49-ai-engineer-evals):** score a model's answers against test cases, with no dependencies.
- **[LLM output cost](https://github.com/jairajpal/ai-jairajpal-resources/tree/main/50-llm-output-cost):** compare the cost of long and short answers.
- **[Race condition fix](https://github.com/jairajpal/ai-jairajpal-resources/tree/main/51-race-condition-fix):** reproduce an overselling bug in MongoDB, then fix it with an atomic update.
- **[Hidden text detector](https://github.com/jairajpal/ai-jairajpal-resources/tree/main/52-resume-hidden-text-detector):** flag hidden text in resume PDFs before an LLM reads them.

## Experience

| When | Role | Company |
|---|---|---|
| Jun 2022 – Present | Software Engineer | Dew Solutions, Gurugram |
| Mar 2021 – Jun 2022 | Backend Developer | Apptunix, Chandigarh |

## Tech I work with

| Area | Tools |
|---|---|
| AI | AWS Personalize, recommendation data pipelines, LLM evals, local models with Ollama |
| Backend | Node.js, Express, TypeScript, Python, Django, microservices, Socket.IO |
| Data | MongoDB, PostgreSQL, SQL |
| Frontend | React, Next.js, Vue.js, Tailwind CSS |
| Cloud and tools | AWS, Docker, Git |

## Teaching AI in simple Hindi

I explain AI tools, news and engineering ideas in short videos at [@ai.jairajpal](https://www.instagram.com/ai.jairajpal/).

**Want to talk about AI products or backend systems? [Message me on LinkedIn](https://www.linkedin.com/in/jai-rajpal-7b06316b/).**
