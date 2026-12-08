<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-escuro.svg">
  <img src="assets/banner-claro.svg" alt="Matheus Souto Leal, analista de processos e automação com IA" width="100%">
</picture>

<p>
  <a href="https://linkedin.com/in/matheussouto"><img src="https://img.shields.io/badge/LinkedIn-matheussouto-1C1B19?style=for-the-badge&logo=linkedin&logoColor=F59E0B" alt="LinkedIn"></a>
  <a href="mailto:msoutole@hotmail.com"><img src="https://img.shields.io/badge/Email-msoutole%40hotmail.com-1C1B19?style=for-the-badge&logo=gmail&logoColor=F59E0B" alt="Email"></a>
  <img src="https://img.shields.io/badge/Uberl%C3%A2ndia%2C%20MG-presencial%2C%20h%C3%ADbrido%20ou%20remoto-F59E0B?style=for-the-badge&labelColor=1C1B19" alt="Uberlândia, MG · presencial, híbrido ou remoto">
</p>

---

## Sobre

Ajudo empresas a transformar trabalho manual em automação que as pessoas de fato adotam. Entendo como a operação funciona, escolho a solução certa para ela — fluxo, robô ou agente de IA — e preparo os times para usar com governança.

São mais de 5 anos em automação, entre consultoria de TI, contact center e telecom, depois de 9 anos em atendimento, suporte e operação. Conheço a operação por dentro, porque comecei nela.

Sou licenciado em Computação pelo IFTM. A licenciatura me deu a visão de tecnologia como ferramenta de capacitação e letramento digital, e é a base do meu trabalho com treinamento e documentação. Em paralelo, desenvolvo a **Soulabs**, minha plataforma de produtos SaaS para pequenos negócios.

## Como eu trabalho

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Segoe UI, system-ui, sans-serif','primaryColor':'#FEF3C7','primaryBorderColor':'#F59E0B','primaryTextColor':'#1C1B19','secondaryColor':'#F3F2EF','tertiaryColor':'#FAFAF9','lineColor':'#8A867E','clusterBkg':'#FAFAF9','clusterBorder':'#DCD9D3'}}}%%
graph LR
    A[Operação real] --> B[Processo mapeado<br/>e documentado]
    B --> C{Solução certa}
    C --> D[Fluxo<br/>Power Automate]
    C --> E[Robô<br/>RPA · Node.js]
    C --> F[Agente de IA<br/>Copilot Studio]
    D --> G[Times capacitados<br/>e governança]
    E --> G
    F --> G
```

## O que eu entrego

| Área | Na prática |
|---|---|
| **Processos** | Análise, modelagem em BPMN, documentação (AGV, POP), levantamento de requisitos e especificação tela a tela para RPA. |
| **Automação** | Desenvolvimento e sustentação de automações em Node.js, Node-RED, Power Automate e Python. |
| **IA com governança** | Agentes no Copilot Studio com casos de teste de qualidade e segurança; gestão de artefatos, licenças, tokens e APIs. |
| **Capacitação** | Guias de boas práticas, workshops, documentação e gestão de comunidades de usuários. |
| **Dados** | Modelos de indicadores em Power BI (DAX, Power Query), ETL e PostgreSQL. |
| **Produto e software** | Sistemas web em TypeScript (NestJS, Next.js), com decisões registradas e testes automatizados. |

---

## Soulabs — produto próprio

> Plataforma SaaS de gestão para pequenos negócios de serviço, ligada a uma conta única da pessoa. Desenvolvimento em andamento, com piloto planejado. Código privado; demonstração sob pedido.

A ideia: o salão e o bar do mesmo bairro usam o mesmo ecossistema, e o cliente leva **uma conta só** (o app **Sou**) de um lugar para outro, decidindo o que cada estabelecimento vê dele.

| Produto | Para quem | O que faz |
|---|---|---|
| **Sou** | Cliente final | App web instalável (PWA) com conta única, entrada por código no e-mail, sem senha |
| **Sou Beleza** | Salões | Agenda, comandas e vitrine |
| **Sou Bar** | Bares e restaurantes | PDV, comandas, KDS para a cozinha e estoque |
| **Admin** | Operação da Soulabs | Governança da holding: estabelecimentos, faturamento e auditoria |
| **Sou Farol** | Times de TI | Gestão de entregas (em construção) |

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Segoe UI, system-ui, sans-serif','primaryColor':'#FEF3C7','primaryBorderColor':'#F59E0B','primaryTextColor':'#1C1B19','secondaryColor':'#F3F2EF','tertiaryColor':'#FAFAF9','lineColor':'#8A867E','clusterBkg':'#FAFAF9','clusterBorder':'#DCD9D3'}}}%%
graph LR
    subgraph Apps["Apps Next.js"]
        conta[Sou]
        beleza[Sou Beleza]
        bar[Sou Bar]
        admin[Admin]
    end
    sdk["@soulabs/sdk<br/>cliente tipado com Zod"]
    api["API NestJS<br/>guards de auth, tenant e permissão"]
    pg[(PostgreSQL)]
    conta --> sdk
    beleza --> sdk
    bar --> sdk
    admin --> sdk
    sdk --> api --> pg
```

**Como está construída**

- Monorepo TypeScript (pnpm + Turborepo): API NestJS com Drizzle ORM e PostgreSQL, apps em Next.js e pacotes compartilhados de contratos, SDK, autorização e componentes de UI.
- Multi-tenant: cada estabelecimento é isolado; um recurso de outro tenant responde como inexistente.
- Autorização RBAC + ABAC em políticas puras, testáveis fora da API.
- Contrato da API em OpenAPI, consumido pelos apps só pelo SDK tipado.
- Mais de 100 decisões de arquitetura registradas em ADRs antes de virarem código.
- Desenvolvimento com agentes de IA de código, guiado por regras do repositório, ADRs e verificações automáticas (lint, tipos, testes e testes de isolamento entre tenants).

---

## Trajetória

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Segoe UI, system-ui, sans-serif','cScale0':'#F59E0B','cScaleLabel0':'#1A1D23','cScale1':'#FEF3C7','cScaleLabel1':'#1C1B19','cScale2':'#F3F2EF','cScaleLabel2':'#1C1B19','cScale3':'#FEF3C7','cScaleLabel3':'#1C1B19','cScale4':'#F59E0B','cScaleLabel4':'#1A1D23','lineColor':'#8A867E'}}}%%
timeline
    2011–2013 : Callink · Jovem Aprendiz no suporte técnico e auditoria de vendas
    2013–2019 : Algar Tech e Algar Telecom · Suporte ao provedor de internet, atendimento premium, backoffice e ouvidoria
    2019–2020 : NetSupport · Gestão de demandas de microinformática
              : Positivo S+ · Suporte na operação da Algar TI
    2020–2025 : NTT DATA · Programador Júnior → Analista Programador em automação
    2026 : i9 Process / CALLINK · Processos e automação em contact center
         : Algar Telecom · IA LAB, CoE de Automações e IA
         : Soulabs · produto próprio
```

### Algar Telecom — Analista de Tecnologia II · IA LAB
*set/2026 – dez/2026*

Desenvolvedor do IA LAB, programa do CoE de Automações e IA que capacita profissionais de áreas de negócio a criar as próprias automações e agentes com governança.

| Entrega | O que é |
|---|---|
| **Guia de Boas Práticas de Power Automate** | Guia para participantes não técnicos, com regra de decisão entre fluxo e agente, exemplos e telas, acompanhado de um guia de prompts. |
| **Agente de suporte do programa** | Agente no Copilot Studio com persona e base de perguntas e respostas, validado em piloto interno com 21 casos de teste, incluindo recusas a pedidos de aprovação e a tentativas de contornar as regras. |
| **Extração das iniciativas da plataforma de inovação** | Script Python que consome a API da plataforma: login com 2FA via Playwright, renovação automática de token, execução retomável e saídas em JSON, CSV, XLSX e Markdown para triagem. |
| **Governança e comunidade** | Gestão de artefatos, licenças, tokens e APIs; ponto de contato com as áreas; comunidade no Viva Engage e grupo no Teams; apresentações e workshops. |

### i9 Process / CALLINK — Analista de Processos · Automação e Dados
*jan/2026 – set/2026 · PJ*

Analista de processos em contact center e automação inteligente, para operações de clientes bancários e de telecom.

| Entrega | Cliente / área | O que fiz |
|---|---|---|
| **Delivery Control** | CALLINK (interno) | Sistema de gestão de demandas para substituir o Planner: monorepo NestJS, schemas Zod compartilhados e visões para analista, gestor e diretoria. |
| **Modelo Power BI de indicadores** | Melhoria Contínua e Produtos | Modelo em star schema com mais de 140 medidas DAX, usado pela gestão das operações; migração do Planner para SharePoint Lists com fluxos Power Automate. |
| **Requisitos e AGV** | Bradesco Cartões PJ | Documento de requisitos e AGV de envio de faturas do atendimento PJ. |
| **Especificação para RPA** | Bradesco PJ | Especificação tela a tela da operação do sistema legado para o robô de um fornecedor externo. |
| **Procedimento de chargeback** | BV Financeira / Méliuz | POP e fluxograma do processo. |
| **Diagnóstico operacional** | Sofisa | Apresentações executivas, dashboard cruzando voz e chat, matriz de responsabilidades e plano de gestão documental com RAG. |
| **Business case de RPA** | Algar Telecom | Mapeamento, cronometria e business case em camadas (executivo, operacional e técnico) para o backoffice de contestação de fatura. |

### NTT DATA — Programador Júnior → Analista Programador
*ago/2020 – jun/2025*

Promovido a Analista Programador em 18 meses, no centro de automação de Uberlândia que atendia clientes da Europa e da América Latina.

| Projeto | Cliente | Meu papel |
|---|---|---|
| **Modernização de robôs financeiros** | Ambev | Reescrita em Node.js e Node-RED de robôs originalmente em C#, entre eles a conciliação VMV × SAP, que economiza 21 h/mês; sustentação do robô central de monitoramento em .NET. |
| **Automação do ciclo de testes** | Telefónica | Criação automática dos cadernos de teste e subida das evidências no HP ALM. |
| **Primeira automação** | BrasilSeg | Criação de casos de teste no ServiceNow e, depois, criação e execução com geração de evidências. |
| **Indicadores de testes** | Mapfre | Desenvolvimento no ETL do HP ALM para PostgreSQL em .NET, base dos relatórios de BI. |
| **Bots de reporte** | Interno | Bots em Copilot Studio e Power Automate para extrair e reportar resultados pelo Teams. |

### 2011 – 2020 · Atendimento, suporte e operação

Nove anos em suporte técnico e operação de telecom e contact center, de Jovem Aprendiz a backup de líder técnico: Callink, Algar Tech, Algar Telecom (Atendimento Premium: suporte, backoffice e ouvidoria), NetSupport e Positivo S+ (configuração de dados e voz em gerências Huawei, Fiberhome, Calix, Nokia e Zhone). É daí que vem a minha leitura de processos e de backoffice.

---

## Ferramentas e tecnologias

| Área | Ferramentas | Uso |
|---|---|---|
| Linguagens | JavaScript · TypeScript · Node.js | Principal |
| | Python | Scripts e automações |
| | C# · .NET | Sustentação |
| Back-end e web | NestJS · Next.js · Zod · Drizzle · APIs REST | Delivery Control e Soulabs |
| Automação e RPA | Power Automate · Node-RED · n8n · Playwright · Selenium | Profissional |
| IA | Copilot Studio · Claude Code · Codex · GitHub Copilot · Gemini | Profissional |
| Dados | Power BI (DAX, Power Query) · PostgreSQL · MariaDB · SQL | Profissional |
| Processos | BPMN · Bizagi · draw.io · Jira · Pipefy · Bitrix24 | Profissional |
| Plataformas | Microsoft 365 · SharePoint · Teams · ServiceNow · HP ALM · SAP | Profissional |

## Formação

**Licenciatura em Computação** — Instituto Federal do Triângulo Mineiro (IFTM), Campus Uberlândia Centro · 2016 – 2023

- TCC: *Os desafios tecnológicos e vivência por meio da Residência Pedagógica* (2023).
- Residência Pedagógica (CAPES), subprojeto Informática, nov/2020 – abr/2022: letramento digital, planejamento, aulas e videoaulas em escola pública municipal.

**Idiomas:** Português (nativo) · Espanhol (conversação) · Inglês (leitura e escrita técnicas)

## Vamos conversar?

Estou buscando oportunidades como **analista de processos, analista de automação, desenvolvedor de RPA ou analista de IA**, em Uberlândia ou remoto, CLT ou PJ. Também atuo com **capacitação e instrução em tecnologia**.

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Conectar-1C1B19?style=for-the-badge&logo=linkedin&logoColor=F59E0B)](https://linkedin.com/in/matheussouto)
[![Email](https://img.shields.io/badge/Email-Contato-1C1B19?style=for-the-badge&logo=gmail&logoColor=F59E0B)](mailto:msoutole@hotmail.com)

</div>
