<div align="center">
  <img src="https://raw.githubusercontent.com/engolearn-platform/.github/main/profile/assets/engolearn-mark.png" alt="EngoLearn mascot and brand mark" width="112" />

  <h1>EngoLearn</h1>

  <p><strong>Learn. Practice. Assess. Improve.</strong></p>
  <p>An AI-powered English learning platform for Vietnamese learners.</p>

  <p>
    <a href="https://engolearn.vercel.app/"><strong>Explore the live application</strong></a>
    &nbsp;·&nbsp;
    <a href="#repositories">Repositories</a>
    &nbsp;·&nbsp;
    <a href="#system-architecture">Architecture</a>
  </p>
</div>

---

## About EngoLearn

Learning English is more than completing individual lessons. Learners need to understand their current proficiency, practice consistently, receive feedback, and know what to focus on next.

EngoLearn brings these activities together in a single platform, combining CEFR-aligned learning content, structured learning paths, proficiency assessment, and AI-assisted practice. The goal is to make the learning journey more connected and actionable.

## The learning experience

| Capability | What learners can do |
| --- | --- |
| **Learn** | Explore practical topics, vocabulary, expressions, and grammar through structured lessons and exercises. |
| **Practice** | Develop speaking skills through interactive AI conversations and follow daily activities in a personalized learning path. |
| **Assess** | Take placement and periodic proficiency assessments, review results, and identify areas for improvement. |
| **Improve** | Follow learning progress and use Engo, an AI companion that can provide contextual guidance and remember relevant learning preferences. |

A separate management console supports authorized staff in managing learning content, assessments, users, and subscription policies.

## Repositories

| Repository | Responsibility |
| --- | --- |
| [engolearn-frontend](https://github.com/engolearn-platform/engolearn-frontend) | Learner-facing web application, management console, UI and API integration. |
| [engolearn-backend](https://github.com/engolearn-platform/engolearn-backend) | Business modules, REST APIs, AI orchestration, authentication, persistence, and integrations. |
| [engolearn-business-docs-and-tools](https://github.com/engolearn-platform/engolearn-business-docs-and-tools) | Business requirements, use cases, design documentation, and document-generation tools. |

For local development, begin with the backend setup guide, then follow the frontend setup guide. Business specifications and modeling conventions are maintained in the documentation repository.

## System architecture

EngoLearn uses a feature-oriented modular monolith, with a separate web frontend and external services for AI, speech, media, and payments.

```mermaid
flowchart TB
    Web["React · TypeScript · Vite<br/>Learner app & management console"]
    API["Java 21 · Spring Boot<br/>Modular monolith"]
    Web -->|"REST · SSE · WebSocket"| API
    API --> DB["MongoDB<br/>Application data"]
    API --> Vector["Qdrant<br/>Semantic memory index"]
    API --> AI["Gemini<br/>AI inference & embeddings"]
    API --> Speech["AssemblyAI · Cartesia · Azure Speech<br/>Speech services"]
    API --> External["Cloudinary · VNPay<br/>Media & payment integration"]
```

The frontend is hosted on Vercel and the backend on Render. MongoDB Atlas and Qdrant Cloud provide managed persistence and vector retrieval for the deployed environment.

### Engineering highlights

- **Modular design:** feature-owned business logic, explicit public contracts, and architectural boundary tests.
- **AI integration:** streaming chat, contextual tool calling, semantic memory retrieval, and real-time voice practice.
- **Data consistency:** MongoDB transactions and durable outbox delivery for subscription, payment, and quota workflows.
- **Security:** cookie-based JWT sessions, role-based authorization, and ownership checks for learner data.
- **Engineering workflow:** GitHub Actions, automated tests, formatting checks, and code-quality analysis.

## Project context

EngoLearn is a university software engineering team project, developed through business analysis, system design, implementation, testing, and deployment. The repositories preserve both the application and the engineering documentation behind it.

<p align="center">
  <a href="https://engolearn.vercel.app/"><strong>Explore EngoLearn</strong></a>
</p>
