# Hi, I'm Zain 👋

**Software & Cloud Architect · Technical Lead**

I design systems that scale and teams can actually run: from the frontend platform to the pipeline and cluster that ship it. 10+ years of experience architecting web applications and leading DevOps transformations for international clients, including the **United Nations World Food Programme**.

## How I architect

- **Start from constraints**: traffic, team size, failure modes and cost come before the tech choice.
- **Shared core, thin edges**: one platform layer, many deployable apps (multi-brand frontends, API gateways, adapters).
- **Everything as code**: environments, infra and deploys live in Git, reviewed like any other change.
- **Operable by default**: health checks, observability and rollback are part of the design, not a follow-up.

```mermaid
flowchart LR
  U[Users] --> CDN[CDN / Edge]
  CDN --> FE[Frontend apps<br/>Nuxt · Next.js]
  FE --> GW[API gateway]
  GW --> SVC[Services<br/>Go · Node · Laravel]
  SVC --> MQ[[Kafka / RabbitMQ]]
  SVC --> DB[(PostgreSQL · MySQL · Redis)]
  GH[GitHub Actions] --> K8S[Kubernetes<br/>Helm / Helmfile]
  K8S -.runs.-> FE
  K8S -.runs.-> SVC
```

## Focus areas

| Area | What I do |
|---|---|
| **Frontend platforms** | Vue / Nuxt, React / Next.js, TypeScript, shared component and config layers |
| **Backend & integration** | Node.js, Go, Laravel, event-driven design with Kafka and RabbitMQ |
| **Cloud & delivery** | AWS, Kubernetes, Docker, GitHub Actions, Helm / Helmfile, Jenkins |
| **Data** | PostgreSQL, MySQL, MongoDB, Redis |

## Featured projects

| Project | What it is |
|---|---|
| [**RcloneGUI**](https://github.com/zainulhasan/RcloneGUI) | Free, open-source desktop GUI for rclone. Tauri 2 + React 19 + TypeScript, talks to rclone through its RC API. |
| [**authenticator-enhanced**](https://github.com/zainulhasan/authenticator-enhanced) | Actively maintained continuation of the Authenticator 2FA browser extension. |
| [**30-days-js-interview-prep**](https://github.com/zainulhasan/30-days-js-interview-prep) | 30 days of DSA in JavaScript: an interactive, animated study course. |
| [**cka**](https://github.com/zainulhasan/cka) · [**rhcsa**](https://github.com/zainulhasan/rhcsa) | My Kubernetes (CKA) and Red Hat (RHCSA) certification study notes and labs. |
| [**log-analyzer**](https://github.com/zainulhasan/log-analyzer) | A small tool for digging through logs. |

## Tech stack

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vue](https://img.shields.io/badge/Vue-42B883?style=flat-square&logo=vuedotjs&logoColor=white)
![Nuxt](https://img.shields.io/badge/Nuxt-00DC82?style=flat-square&logo=nuxt&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

## Get in touch

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/syed-zain-ul-hasan-9575b4ba)
[![X](https://img.shields.io/badge/X-000000?style=flat-square&logo=x&logoColor=white)](https://twitter.com/hassan9224)
[![Stack Overflow](https://img.shields.io/badge/Stack_Overflow-F58025?style=flat-square&logo=stackoverflow&logoColor=white)](https://stackoverflow.com/users/zain)

📍 Based in Manila, Philippines
