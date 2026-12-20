<div align="center">

# Hi, I'm Laksh Chovatia 👋

**CS Undergrad @ IIIT Bangalore** &nbsp;|&nbsp; Backend & Full-Stack Developer &nbsp;|&nbsp; Cloud & DevOps Enthusiast

[**EMAIL**](mailto:chovatiyalaksh83@gmail.com) &nbsp;·&nbsp; [**LINKEDIN**](https://www.linkedin.com/in/laksh-chovatiya-9b824131b/) &nbsp;·&nbsp; [**GITHUB**](https://github.com/Laksh2717)

</div>

---

## 👨‍💻 About Me

I'm a third-year B.Tech student in Computer Science and Engineering at **IIIT Bangalore**. I like building backend-heavy systems that are reliable and carefully designed, and shipping them all the way to production.

- I work across the stack, from Spring Boot and Node.js backends to React and Next.js frontends
- I care about the full lifecycle: state machines, scheduled jobs, atomic transactions, CI/CD, containers and infrastructure as code
- I like building things from scratch to understand the magic behind the tools, such as my own Java ORM built on Reflection and JDBC
- Currently exploring cloud infrastructure, system design and deployment automation on AWS

---

## 🛠️ Tech Stack

**Languages**<br>
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

**Frontend**<br>
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![React Query](https://img.shields.io/badge/React_Query-FF4154?style=flat-square&logo=reactquery&logoColor=white)
![Recharts](https://img.shields.io/badge/Recharts-22B5BF?style=flat-square)

**Backend**<br>
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)
![OAuth2](https://img.shields.io/badge/OAuth2-4285F4?style=flat-square&logo=google&logoColor=white)

**Databases**<br>
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![DynamoDB](https://img.shields.io/badge/DynamoDB-4053D6?style=flat-square&logo=amazondynamodb&logoColor=white)

**DevOps & Cloud**<br>
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![AWS EC2](https://img.shields.io/badge/AWS_EC2-FF9900?style=flat-square&logo=amazonec2&logoColor=white)
![AWS Lambda](https://img.shields.io/badge/AWS_Lambda-FF9900?style=flat-square&logo=awslambda&logoColor=white)
![CloudWatch](https://img.shields.io/badge/CloudWatch-FF4F8B?style=flat-square&logo=amazoncloudwatch&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

---

## 🚀 Featured Projects

### 🌾 [DirectHarvest](https://github.com/Laksh2717/DirectHarvest)

`Java 21` `Spring Boot 3` `PostgreSQL` `Next.js 14` `TypeScript` `Docker` `Ansible` `AWS EC2` `GitHub Actions`

A farmer-to-buyer marketplace that removes middlemen. Instead of just buy or skip, buyers and farmers negotiate directly through an offer and counter-offer flow.

- 🤝 **Negotiation state machine** from offer to counter-offer to accepted order to pickup to rating
- ⏱️ **Scheduled jobs** for offer expiry (72h), order auto-activation (24h) and auto-completion (30 days)
- 🔐 **JWT and Google OAuth2** authentication, with Flyway migrations and Swagger API docs
- 🚢 **Production deployment** on EC2 with Nginx, Let's Encrypt HTTPS, Ansible provisioning (Vault-encrypted secrets), a CI/CD pipeline and CloudWatch monitoring

---

### 🚛 [FleetHub](https://github.com/Laksh2717/FleetHub)

`Node.js` `Express` `MongoDB` `Redis` `React 18` `Razorpay` `AWS Lambda` `DynamoDB` `Terraform`

A two-sided freight bidding marketplace. Shippers post loads, carriers compete with bids, and the platform manages the rest of the lifecycle: pickup, delivery, payment and ratings.

- ⚖️ **Bidding engine** where assigning one carrier auto-rejects all other bids in a single atomic transaction
- 🔔 **17 notification types** delivered instantly over SSE or on a schedule via Lambda and EventBridge
- ⚡ **Redis caching** with TTL-based invalidation on the most-used endpoint
- 💳 **Razorpay payments** in test mode with HMAC-SHA256 webhook verification
- 🏗️ **Infrastructure as Code**: Lambda, DynamoDB, EventBridge and IAM provisioned with Terraform

---

### 💸 [Financial Ledger API](https://github.com/punith1206/Financial-Ledger-API) &nbsp; 👥 *Team project*

`Python` `FastAPI` `SQLite` `Pytest` `Streamlit`

A wallet and transfer API built on a **double-entry ledger**. I contributed as a team member.

- 🔁 **Idempotent transfers** and reversals, safe to retry
- 🔒 **Concurrency-safe** transactions with immutable ledger entries
- ✅ **Ledger reconciliation**, plus a Streamlit demo UI

---

### 🧩 [MicroORM](https://github.com/Laksh2717/MicroORM)

`Java 17` `JDBC` `Reflection API` `MySQL` `Maven` `JUnit 5`

A from-scratch Java ORM with no Hibernate and no Spring Data. Annotate a plain class and it becomes a working SQL table.

- 🪞 **Reflection-based** metadata reading and dynamic SQL generation
- 🔎 **Fluent query builder** (`where`, `orderBy`, `find`) with a session cache
- 🌐 **Generic REST layer** so any language can use the same engine over HTTP
- 🧪 **25 JUnit tests** covering CRUD, schema auto-creation and caching

---

## 📫 Let's Connect

Open to internships and collaboration. Reach me on [LinkedIn](https://www.linkedin.com/in/laksh-chovatiya-9b824131b/) or at chovatiyalaksh83@gmail.com.
