<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,55:0F2942,100:38BDF8&height=210&section=header&text=Akash%20K&fontSize=46&fontColor=FFFFFF&fontAlignY=36&desc=Distributed%20Systems%20%E2%80%A2%20API%20Integrations%20%E2%80%A2%20Applied%20AI&descSize=17&descAlignY=58&animation=fadeIn" width="100%" alt="Akash K: Distributed Systems, API Integrations, Applied AI" />
</p>

<p align="center">
  <a href="https://akashk2102.github.io/">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=22&duration=3000&pause=1000&color=38BDF8&center=true&vCenter=true&width=720&height=45&lines=B.Tech+CSE+Undergraduate+(2027)+%C2%B7+Bengaluru;Java+21+%26+Spring+Boot+%C2%B7+FastAPI+%26+React%2FTS;LangGraph+%2B+MCP+%C2%B7+Hybrid+RAG+%C2%B7+MLflow;TensorPass+AI+Connect+Open-Source+Contributor;Architect.+Integrate.+Evaluate." alt="Akash K engineering profile" />
  </a>
</p>

<p align="center">
  <a href="https://akashk2102.github.io/"><img src="https://img.shields.io/badge/Portfolio-akashk2102.github.io-38BDF8?style=for-the-badge&logo=githubpages&logoColor=38BDF8&labelColor=0D1117" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/akash-k2125"><img src="https://img.shields.io/badge/LinkedIn-akash--k2125-38BDF8?style=for-the-badge&logo=linkedin&logoColor=38BDF8&labelColor=0D1117" alt="LinkedIn" /></a>
  <a href="mailto:akashk212k5@gmail.com"><img src="https://img.shields.io/badge/Email-Say%20hello-38BDF8?style=for-the-badge&logo=gmail&logoColor=38BDF8&labelColor=0D1117" alt="Email" /></a>
</p>

<br />

```bash
┌──(akash㉿bengaluru)-[~]
└─$ whoami
Akash K · B.Tech CSE (2027) · distributed systems, API integrations & applied AI

┌──(akash㉿bengaluru)-[~]
└─$ cat profile.txt
[+] study     B.Tech CSE · Dayananda Sagar University · 2023-2027 · 8.38 CGPA
[+] tracks    SDE (Java/Spring Boot) · FDE (FastAPI/Webhooks) · AI/ML (RAG/XGBoost/ONNX)
[+] oss       TensorPass AI Connect · PR #700 (React/TS + Playwright) · Issue #704
[+] cloud     AWS Academy Cloud Architecting (60h) & Cloud Foundations (20h)
[+] tests     180+ automated Pytest, JUnit 5 & Playwright E2E checks across repos
```

## ⚡ Featured projects

<table>
  <tr>
    <td colspan="2" valign="top">
      <h3>🎟️ VelocitySeat — Distributed Event Ticket Booking Engine</h3>
      <p>Concurrency-safe ticket booking platform built with <b>Java 21, Spring Boot, Redis Lua locks, PostgreSQL row locks, and Apache Kafka</b>. Prevents double-bookings under load via 10-min Redis holds and <code>Idempotency-Key</code> guards, backed by Kubernetes HPA manifests, Micrometer Prometheus telemetry, GitHub Actions CI, and <b>32 passing JUnit 5 tests</b>.</p>
      <p>
        <img src="https://img.shields.io/badge/Java_21-161B22?style=flat-square&logo=openjdk&logoColor=38BDF8" alt="Java 21" />
        <img src="https://img.shields.io/badge/Spring_Boot-161B22?style=flat-square&logo=springboot&logoColor=38BDF8" alt="Spring Boot" />
        <img src="https://img.shields.io/badge/Redis-161B22?style=flat-square&logo=redis&logoColor=38BDF8" alt="Redis" />
        <img src="https://img.shields.io/badge/Kafka-161B22?style=flat-square&logo=apachekafka&logoColor=38BDF8" alt="Kafka" />
        <img src="https://img.shields.io/badge/Kubernetes-161B22?style=flat-square&logo=kubernetes&logoColor=38BDF8" alt="Kubernetes" />
        <a href="https://github.com/Akashk2102/Velocityseat/actions"><img src="https://img.shields.io/github/actions/workflow/status/Akashk2102/Velocityseat/ci.yml?branch=main&style=flat-square&label=CI&labelColor=161B22" alt="CI status" /></a>
      </p>
      <a href="https://github.com/Akashk2102/Velocityseat"><b>Code</b></a> · <a href="https://akashk2102.github.io/p1"><b>SDE Portfolio</b></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🧠 P04 — Algorithmic Diversity Retrieval &amp; Agentic RAG</h3>
      <p>Hybrid vectorized BM25 + FAISS (<code>all-MiniLM-L6-v2</code>) RAG hitting <b>0.7506 gold Recall@K</b> &amp; <b>0.8889 MRR</b> while cutting redundancy <b>44.3%</b> in <code>6.42 ms</code> (&lt;1,500 tokens), paired with a LangGraph repair loop, FastMCP server, Gemini/Ollama adapters, and <code>python -I</code> sandbox (<b>19 Pytest</b>).</p>
      <p>
        <img src="https://img.shields.io/badge/Python-161B22?style=flat-square&logo=python&logoColor=38BDF8" alt="Python" />
        <img src="https://img.shields.io/badge/LangGraph-161B22?style=flat-square" alt="LangGraph" />
        <img src="https://img.shields.io/badge/FAISS-161B22?style=flat-square" alt="FAISS" />
        <img src="https://img.shields.io/badge/FastMCP-161B22?style=flat-square" alt="FastMCP" />
      </p>
      <a href="https://github.com/Akashk2102/p04-algorithmic-diversity"><b>Code</b></a> · <a href="https://akashk2102.github.io/p3"><b>AI/ML Portfolio</b></a>
    </td>
    <td width="50%" valign="top">
      <h3>🤖 SupportOps — AI Agent Triage &amp; Async Workflow</h3>
      <p>24 RBAC FastAPI endpoints serving 3 React 18 TypeScript workspaces with immutable PostgreSQL audit logs, OpenAI/Gemini RAG over <code>redis.asyncio</code> backoff + DLQ queues, and HITL 409 approval guards (<b>26 Pytest</b>).</p>
      <p>
        <img src="https://img.shields.io/badge/FastAPI-161B22?style=flat-square&logo=fastapi&logoColor=38BDF8" alt="FastAPI" />
        <img src="https://img.shields.io/badge/React_18-161B22?style=flat-square&logo=react&logoColor=38BDF8" alt="React 18" />
        <img src="https://img.shields.io/badge/PostgreSQL-161B22?style=flat-square&logo=postgresql&logoColor=38BDF8" alt="PostgreSQL" />
      </p>
      <a href="https://github.com/Akashk2102/SupportOps"><b>Code</b></a> · <a href="https://akashk2102.github.io/p2"><b>FDE Portfolio</b></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🛡️ FraudGuard — Zero-Leak Fraud ML &amp; DuckDB Drift</h3>
      <p>Chronological zero-leak XGBoost pipeline on 283k unique txns achieving <b>0.7869 PR-AUC</b>, <b>0.9763 ROC-AUC</b>, and <b>0.8030 F1</b>, with SHAP explainability, MLflow tracking, DuckDB SQL cohort drift, and 5 FastAPI routes (<b>20 Pytest</b>).</p>
      <p>
        <img src="https://img.shields.io/badge/XGBoost-161B22?style=flat-square&logo=python&logoColor=38BDF8" alt="XGBoost" />
        <img src="https://img.shields.io/badge/DuckDB-161B22?style=flat-square&logo=duckdb&logoColor=38BDF8" alt="DuckDB" />
        <img src="https://img.shields.io/badge/MLflow-161B22?style=flat-square&logo=mlflow&logoColor=38BDF8" alt="MLflow" />
      </p>
      <a href="https://github.com/Akashk2102/FraudGuard"><b>Code</b></a> · <a href="https://akashk2102.github.io/p3"><b>AI/ML Portfolio</b></a>
    </td>
    <td width="50%" valign="top">
      <h3>🔌 ConnectFlow &amp; IntegrationHub</h3>
      <p>Async FastAPI REST/GraphQL + Gemini tool calling + MCP server with HITL gating (<b>41 Pytest</b>, Postman collection) alongside encrypted OAuth 2.0 &amp; HMAC-SHA256 connector middleware (<b>82 Pytest</b>, 5 runbooks).</p>
      <p>
        <img src="https://img.shields.io/badge/GraphQL-161B22?style=flat-square&logo=graphql&logoColor=38BDF8" alt="GraphQL" />
        <img src="https://img.shields.io/badge/OAuth_2.0-161B22?style=flat-square" alt="OAuth 2.0" />
        <img src="https://img.shields.io/badge/Postman-161B22?style=flat-square&logo=postman&logoColor=38BDF8" alt="Postman" />
      </p>
      <a href="https://github.com/Akashk2102/ConnectFlow"><b>ConnectFlow</b></a> · <a href="https://github.com/Akashk2102/IntegrationHub"><b>IntegrationHub</b></a>
    </td>
  </tr>
</table>

<p align="center"><a href="https://akashk2102.github.io/"><b>All 9 projects, architecture notes &amp; resumes on akashk2102.github.io →</b></a></p>

## 🧰 Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=java,spring,py,fastapi,ts,react,nextjs,postgres,redis,kafka,docker,kubernetes,aws,githubactions,pytorch,linux&theme=dark&perline=8" alt="Java, Spring, Python, FastAPI, TypeScript, React, Next.js, PostgreSQL, Redis, Kafka, Docker, Kubernetes, AWS, GitHub Actions, PyTorch, Linux" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/LangGraph-161B22?style=for-the-badge&logoColor=38BDF8" alt="LangGraph" />
  <img src="https://img.shields.io/badge/FastMCP-161B22?style=for-the-badge&logoColor=38BDF8" alt="FastMCP" />
  <img src="https://img.shields.io/badge/DuckDB-161B22?style=for-the-badge&logo=duckdb&logoColor=38BDF8" alt="DuckDB" />
  <img src="https://img.shields.io/badge/Prometheus-161B22?style=for-the-badge&logo=prometheus&logoColor=38BDF8" alt="Prometheus" />
  <img src="https://img.shields.io/badge/Playwright-161B22?style=for-the-badge&logo=playwright&logoColor=38BDF8" alt="Playwright" />
  <img src="https://img.shields.io/badge/Pytest-161B22?style=for-the-badge&logo=pytest&logoColor=38BDF8" alt="Pytest" />
</p>

## 🏆 Open Source &amp; Certifications

- 🔧 **Open-Source Contributor (`tensorpass/aiconnect`)**: Authored React/TS fix [PR #700](https://github.com/tensorpass/aiconnect/pull/700) (`ChatView.tsx` + Playwright E2E tests) and filed [Issue #704](https://github.com/tensorpass/aiconnect/issues/704) (`McpToolSource` minimal Node.js repro)
- ☁️ **AWS Academy Graduate**: [Cloud Architecting (60h)](https://www.credly.com/go/J2yRreHa) · [Cloud Foundations (20h)](https://www.credly.com/go/QMdqZ9sO)
- 📋 **Infosys Springboard**: [Agile Scrum in Practice](https://drive.google.com/file/d/1nJVuB26m4GPvieGS23xAV8hp00zHsitB/view?usp=sharing) · Network Fundamentals

## 📡 Let's connect

Open to **SWE, Forward Deployed, and Applied AI/ML** internships and 2027 new-grad roles. Reach me at **[akashk212k5@gmail.com](mailto:akashk212k5@gmail.com)**, on **[LinkedIn](https://www.linkedin.com/in/akash-k2125)**, or at **[akashk2102.github.io](https://akashk2102.github.io/)**.

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=Akashk2102&label=Profile%20views&color=0284C7&style=flat-square" alt="Profile views" />
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:38BDF8,45:0F2942,100:0D1117&height=120&section=footer" width="100%" alt="" />
