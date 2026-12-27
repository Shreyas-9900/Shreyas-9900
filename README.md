<!--
  BEFORE PUBLISHING
  1. Replace YOUR-LINKEDIN-USERNAME (2 links).
  2. Replace YOUR-EMAIL (2 links).
  3. Replace YOUR-SHALOM-HARVEST-URL (1 link), or delete that "View project" line.
-->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,55:1E3A5F,100:2563EB&height=200&section=header&text=Shreyas%20Ravichandran&fontSize=46&fontColor=ffffff&fontAlignY=38&desc=Software%20Engineering%20%C2%B7%20Applied%20AI%20%C2%B7%20Distributed%20Systems&descSize=18&descAlignY=60" alt="Shreyas Ravichandran: Software Engineering, Applied AI, Distributed Systems" width="100%" />

<img src="https://readme-typing-svg.demolab.com?font=Inter&size=20&duration=2600&pause=900&color=58A6FF&center=true&vCenter=true&width=720&lines=Distributed+consensus+with+RAFT;Streaming+pipelines+with+Kafka+and+Spark;Medical+imaging+with+Transformer+MIL;Document+question+answering+with+RAG" alt="RAFT consensus, Kafka and Spark pipelines, Transformer MIL and retrieval-augmented generation" />

![B.Tech CSE](https://img.shields.io/badge/B.Tech%20CSE-PES%20University-1E3A5F?style=flat-square)
![Class of 2027](https://img.shields.io/badge/Class%20of-2027-1E3A5F?style=flat-square)
![Based in Bengaluru](https://img.shields.io/badge/Based%20in-Bengaluru%2C%20India-1E3A5F?style=flat-square)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&labelColor=555555)](https://www.linkedin.com/in/shreyas-ravichandran)
[![Email](https://img.shields.io/badge/Email-Get%20in%20touch-EA4335?style=for-the-badge&logo=gmail&logoColor=white&labelColor=555555)](mailto:shreyasravichandran2005@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-Shreyas--9900-181717?style=for-the-badge&logo=github&logoColor=white&labelColor=555555)](https://github.com/Shreyas-9900)

</div>

---

## About

I’m a final-year Computer Science student at PES University. I like working out how systems behave once they are split across machines: how nodes agree, how data moves, and how models get served.

| Focus area | What that means in practice |
| :--- | :--- |
| **Distributed systems** | RAFT-style leader election, Kafka and Spark pipelines |
| **Applied AI** | Transformer MIL for histopathology, attention heatmaps |
| **Retrieval and LLM apps** | RAG with page-level citations over PDF documents |
| **Backend and web** | FastAPI, Node.js, Express, Next.js |
| **Infrastructure** | Docker, Linux, email infrastructure and DNS |

## Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### 01 · XAI-BCD
**Explainable AI-Based Breast Cancer Detection**

<a href="https://github.com/Shreyas-9900/XAI-BCD"><img src="https://raw.githubusercontent.com/Shreyas-9900/XAI-BCD/main/assets/attention-heatmap.png" alt="Attention heatmap over a histopathology image" width="100%" /></a>

A research prototype that classifies histopathology images and shows where the model attended.

- StainGAN and CLAHE preprocessing
- Phikon + CTransPath features with cross-attention fusion
- Transformer MIL with attention heatmaps, served by FastAPI

![Python](https://img.shields.io/badge/Python-111827?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-111827?style=flat-square&logo=pytorch&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-111827?style=flat-square&logo=fastapi&logoColor=white)

<sub><b>Shows:</b> applied deep learning, from preprocessing to a web interface. Team project.</sub>

**[View repository →](https://github.com/Shreyas-9900/XAI-BCD)**

</td>
<td width="50%" valign="top">

### 02 · CanvasRAFT
**Collaborative Drawing Board on RAFT-style Consensus**

```text
Browsers ⇄ WebSocket Gateway
                 │
              Leader
             ╱      ╲
        Replica    Replica
```

A shared canvas backed by a three-node cluster that elects its own leader.

- Leader election with terms, voting and heartbeats
- Gateway discovers the leader and relays strokes
- Log replication on two of the three replicas

![JavaScript](https://img.shields.io/badge/JavaScript-111827?style=flat-square&logo=javascript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-111827?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-111827?style=flat-square&logo=express&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-111827?style=flat-square&logo=docker&logoColor=white)

<sub><b>Shows:</b> distributed coordination and failure handling. Team project.</sub>

**[View repository →](https://github.com/Shreyas-9900/CanvasRAFT)**

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 03 · Server Monitoring Pipeline
**Real-Time Server Monitoring with Kafka and Spark**

```text
Producer → Kafka (4 topics)
             ├─ CPU, memory    → CSV → Spark
             └─ Network, disk  → CSV → Spark
                                       ↓
                                    Alerts
```

Dataset-driven server metrics, analysed in 30 s sliding windows with threshold alerts.

- **My part:** Consumer 2, the network and disk path
- Kafka consumption and CSV persistence
- Spark windowed aggregation and alert generation

![Python](https://img.shields.io/badge/Python-111827?style=flat-square&logo=python&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-111827?style=flat-square&logo=apachekafka&logoColor=white)
![Spark](https://img.shields.io/badge/PySpark-111827?style=flat-square&logo=apachespark&logoColor=white)
![ZeroTier](https://img.shields.io/badge/ZeroTier-111827?style=flat-square&logo=zerotier&logoColor=white)

<sub><b>Shows:</b> multi-machine data flow and windowed analytics. Team project.</sub>

**[View repository →](https://github.com/Shreyas-9900/Real-Time-Server-Monitoring)**

</td>
<td width="50%" valign="top">

### 04 · Mission DOC
**Question Answering over Space Mission Documents**

```text
PDF → Chunks → Embeddings → ChromaDB
                               ↓
Question ────────────→ Top-5 retrieval
                               ↓
                     Gemini → Cited answer
```

A retrieval-augmented (RAG) app that answers from uploaded PDFs and shows its sources.

- Page-level source citations and a confidence label
- Follow-up question rewriting
- Token streaming from FastAPI to a Next.js interface

![Next.js](https://img.shields.io/badge/Next.js-111827?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-111827?style=flat-square&logo=typescript&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-111827?style=flat-square&logo=fastapi&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini%20API-111827?style=flat-square&logo=googlegemini&logoColor=white)

<sub><b>Shows:</b> a full RAG pipeline, from ingestion to cited answers.</sub>

**[View repository →](https://github.com/Shreyas-9900/MissionDoc-AI)**

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### 05 · Shalom Harvest
**Full-Stack E-commerce Platform for a Natural Food Brand**

```text
Storefront (Next.js 15) → Clerk (auth) → Prisma → PostgreSQL
                        → Razorpay (payments)
```

Storefront with product and category management, authentication, database integration and a payment gateway.

![Next.js](https://img.shields.io/badge/Next.js%2015-111827?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-111827?style=flat-square&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-111827?style=flat-square&logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-111827?style=flat-square&logo=prisma&logoColor=white)
![Clerk](https://img.shields.io/badge/Clerk-111827?style=flat-square&logo=clerk&logoColor=white)
![Razorpay](https://img.shields.io/badge/Razorpay-111827?style=flat-square&logo=razorpay&logoColor=white)

<sub><b>Shows:</b> end-to-end web application architecture.</sub>

**[View project →](YOUR-SHALOM-HARVEST-URL)**

</td>
</tr>
</table>

## Experience

**Infrastructure & Technical Support Intern** · Kasplo<br/>
Exposure to email infrastructure: mail transfer agents, SMTP, DNS, SPF, DKIM, DMARC, deliverability and infrastructure troubleshooting.

**Def-Space Tech Intern, Generative AI Track** · Bharat Space Education Research Centre · Jun – Aug 2026<br/>
Built the MissionDoc AI retrieval-augmented generation prototype.

## Toolbox

| Area | Technologies |
| :--- | :--- |
| **Languages** | Python · JavaScript · TypeScript · Java · C++ |
| **Backend & Web** | Node.js · Express · FastAPI · Next.js · REST APIs |
| **Databases** | PostgreSQL · MySQL · ChromaDB |
| **Distributed & Infra** | Apache Kafka · Apache Spark · Docker · Linux · Git |
| **AI & ML** | PyTorch · Transformers · Multiple Instance Learning · RAG · Explainable AI |

## GitHub Activity

<div align="center">

<img src="https://streak-stats.demolab.com?user=Shreyas-9900&theme=github-dark-blue&hide_border=true" alt="GitHub contribution streak for Shreyas-9900" width="70%" />

<img src="https://github-readme-activity-graph.vercel.app/graph?username=Shreyas-9900&theme=github-compact&hide_border=true&area=true" alt="GitHub contribution activity graph for Shreyas-9900" width="100%" />

</div>

## Currently Exploring

Distributed systems · Backend engineering · Cloud and infrastructure · AI/ML systems · Scalable application architecture

---

<div align="center">

**Let’s talk about systems.**

[GitHub](https://github.com/Shreyas-9900) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/YOUR-LINKEDIN-USERNAME) &nbsp;·&nbsp; [Email](mailto:YOUR-EMAIL)

</div>
