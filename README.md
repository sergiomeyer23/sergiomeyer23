# Sérgio Meyer

**Data & Software Engineer | Python · SQL · TypeScript · Java (Spring Boot)**

📍 Cascavel, PR, Brasil

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Cascavel, PR, Brasil](https://img.shields.io/badge/Cascavel%2C_PR-Brasil_%F0%9F%87%A7%F0%9F%87%B7-555555?style=flat-square)

[Portfólio](https://sergiomeyer23.github.io/portfolio/) · [LinkedIn](https://www.linkedin.com/in/sergio-meyer-data) · [DEV Community](https://dev.to/srgio_meyer_323ec0782cee)

[](mailto:sergio.gabriel.meyer10@gmail.com)

Construo pipelines de dados, automações operacionais e aplicações backend/web que transformam dados brutos em decisões de negócio. Atuo na interseção entre **Engenharia/Análise de Dados** e **Engenharia de Software**, desenvolvendo desde coletores distribuídos e modelos analíticos em Python/SQL até APIs REST em Java (Spring Boot) e interfaces reativas em TypeScript/React — sempre com testes automatizados e integração contínua (CI/CD).

## 🚀 Foco Atual / Currently Working On

Pipelines de dados, automações e aplicações backend/web. A atividade pública recente inclui o **Mercavel**, com coleta automática de preços (TypeScript, React e GitHub Actions), e o **Cadence CRM** (TypeScript).

## Contribuições Open Source em Destaque

* **MotherML** ([Fork no Perfil](https://github.com/sergiomeyer23/MotherML)) — Framework de Machine Learning em Python; os metadados do projeto apontam para o grupo Bayer (Bayer-Group/MotherML):
  * **PR #91 (Model Registry), [commit](https://github.com/sergiomeyer23/MotherML/commit/dc9c1d8):** Correção na forma de derivar os nomes dos algoritmos no registro de modelos (remoção de prefixo), com testes. Incorporada ao histórico do projeto.
  * **Murcko Scaffold Grouping, [branch](https://github.com/sergiomeyer23/MotherML/tree/feat/murcko-scaffold-grouping):** Agrupamento baseado em estruturas químicas (*Murcko scaffolds*) para validação cruzada, com testes.

## Projetos em Produção e Estudos de Caso

| Projeto | Domínio | Arquitetura, Engenharia e Impacto | Stack Principal | Status |
| :--- | :--- | :--- | :--- | :--- |
| **[Science Fit](https://science-fit-nine.vercel.app/)** | Engenharia Full-Stack & Ciência do Esporte | Monorepo com engine fisiológica determinística (273 testes no Core e 126 na interface) para cálculo de TDEE/BMR, faixas hipertróficas MEV/MAV/MRV, e1RM ajustado por RIR e autorregulação de treino por débito de sono. | TypeScript · Next.js · PostgreSQL · Vitest | ✅ Online |
| **[Mercavel](https://github.com/sergiomeyer23/Mercavel)** ([App Online](https://sergiomeyer23.github.io/Mercavel/)) | Engenharia de Dados & Full-Stack | Comparador e rastreador diário de preços entre supermercados de Cascavel/PR. Coleta automatizada e paralelizada em 4 *shards* via GitHub Actions, pipeline de *entity resolution* em duas etapas (pareamento exato por EAN + heurística normalizada de marca/nome/gramatura) e testes automatizados. | TypeScript, React, Node.js, Supabase, Vitest, GitHub Actions | ✅ Ativo |
| **[weg_equity_pipeline](https://github.com/sergiomeyer23/weg_equity_pipeline)** | Engenharia de Dados & Finanças Quantitativas | Pipeline ETL modular que extrai demonstrativos regulatórios da CVM e cotações do Yahoo Finance para a WEG (`WEGE3.SA`), calcula múltiplos fundamentalistas, executa valuation por Fluxo de Caixa Descontado (DCF) e publica dashboard interativo com suporte a execução determinística (`--mock` e `--live`). | Python, Pandas, Streamlit, Pytest, GitHub Actions | ✅ Ativo |
| **[print-guard](https://github.com/sergiomeyer23/print-guard)** | Automação de Sistemas & Backend Python | Utilitário CLI para agendamento, auditoria de fila de impressão (spooler) e emissão de alertas em ambientes corporativos Windows. Utiliza banco SQLite local com controle de *lock/journal* para garantir idempotência e evitar impressões duplicadas, com releases versionadas (`v0.2.1` / `v0.3.0rc1`). | Python, SQLite, ReportLab, Windows Task Scheduler, Pytest | ✅ Ativo |
| **[expense-tracker-api](https://github.com/sergiomeyer23/expense-tracker-api)** | Engenharia Backend (REST API) | API REST para gestão financeira pessoal construída em arquitetura em camadas (`Controller`, `Service`, `Repository`), com validação estrita via DTOs, tratamento global de exceções, persistência relacional e ambiente conteinerizado. | Java 21, Spring Boot, Spring Data JPA, PostgreSQL, Docker Compose, JUnit 5 | ✅ Ativo |
| **[olist-sales-performance-analysis](https://github.com/sergiomeyer23/olist-sales-performance-analysis)** | Analytics Engineering & Business Intelligence | Análise de performance logística, SLA de entregas, satisfação de clientes (NPS/reviews) e concentração de Pareto sobre 96 mil pedidos reais do marketplace Olist, separando o motor de cálculo em Python da camada de visualização. | Python, Pandas, Plotly, Streamlit, Pytest, GitHub Actions | ✅ Ativo |
| **[automacao-planilha](https://github.com/sergiomeyer23/automacao-planilha)** | Automação Corporativa & ETL em Java | Ferramenta CLI que higieniza bases de vendas despadronizadas em Excel (`.xlsx`) e gera relatórios gerenciais consolidados com indicadores por categoria e produto, validada por suíte de testes no CI. | Java, Apache POI, JUnit, GitHub Actions | ✅ Ativo |
| **[FalowAI](https://github.com/sergiomeyer23/FalowAI)** | Produto Full-Stack & EdTech | Plataforma de aprendizado adaptativo de inglês com laboratório de pronúncia, dashboard de progresso e motor de gamificação com regras anti-farming de XP testadas no backend. | TypeScript, Next.js, Java, Spring Boot | 🔄 Em desenvolvimento |
| **[cadence-crm](https://github.com/sergiomeyer23/cadence-crm)** | CRM vertical | CRM para estúdios fitness com processamento em segundo plano para detectar queda de frequência, registrar pausas por lesão e automatizar fluxos de retenção. | TypeScript | ✅ Ativo |
| **[Mangos](https://github.com/sergiomeyer23/Mangos)** ([App Online](https://sergiomeyer23.github.io/Mangos/)) | Finanças para microempreendedores | Gestor de caixa com lançamentos em linguagem natural e IA opcional. | HTML | ✅ Online |

## Stack Técnica e Práticas de Engenharia

| Área | Tecnologias e Ferramentas |
| :--- | :--- |
| **Engenharia & Análise de Dados** | Python, Pandas, SQL (PostgreSQL, SQLite), ETL/ELT Pipelines, Data Cleaning & Entity Resolution, Power BI, Streamlit, Plotly |
| **Desenvolvimento Backend & Web** | Java 21, Spring Boot, Spring Data JPA, REST APIs, TypeScript, React, Next.js, Node.js, HTML5, CSS3 / Tailwind CSS |
| **Qualidade, Testes & DevOps** | GitHub Actions (CI/CD & Cron Workflows), Docker, Docker Compose, Pytest, JUnit 5, Mockito, Vitest, ESLint, Prettier, Git |

## 📊 Estatísticas do GitHub

![Sequência de contribuições](https://streak-stats.demolab.com/?user=sergiomeyer23)

## 📈 Atividade Recente

<!--ATIVIDADE:INICIO-->
- [Mercavel](https://github.com/sergiomeyer23/Mercavel), último envio em 27/11/2026
- [automacao-planilha](https://github.com/sergiomeyer23/automacao-planilha), último envio em 17/11/2026
- [cadence-crm](https://github.com/sergiomeyer23/cadence-crm), último envio em 15/11/2026
- [incident-triage-ai](https://github.com/sergiomeyer23/incident-triage-ai), último envio em 11/11/2026
- [portfolio](https://github.com/sergiomeyer23/portfolio), último envio em 08/11/2026
<!--ATIVIDADE:FIM-->

## Contato

* **Currículo:** [Dados](https://sergiomeyer23.github.io/portfolio/assets/curriculo-sergio-meyer-data.pdf) · [Software](https://sergiomeyer23.github.io/portfolio/assets/curriculo-sergio-meyer-software.pdf)
* **DEV Community:** [dev.to/srgio_meyer_323ec0782cee](https://dev.to/srgio_meyer_323ec0782cee)
* **Portfólio Completo e Estudos de Caso:** [sergiomeyer23.github.io/portfolio](https://sergiomeyer23.github.io/portfolio/)
* **LinkedIn:** [linkedin.com/in/sergio-meyer-data](https://www.linkedin.com/in/sergio-meyer-data)
* **E-mail:** [sergio.gabriel.meyer10@gmail.com](mailto:sergio.gabriel.meyer10@gmail.com)