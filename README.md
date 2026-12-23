# 🗂️ Projetos Pessoais — hub central de projetos em IA, dados, automação e SaaS, organizado por Git Submodules

### AI Research · Agentic AI · SaaS · Intelligent Automation · Data Science · Open Source · Git Submodules

![submódulos](https://img.shields.io/badge/subm%C3%B3dulos-16-2a78d6)
![tipo](https://img.shields.io/badge/tipo-hub%20de%20projetos-4a5563)
![license](https://img.shields.io/badge/license-MIT-4a5563)

## Status

🔵 **Pesquisa / P&D — repositório ativo; ecossistema em evolução contínua.**

Este repositório funciona como o **hub central dos meus projetos pessoais e iniciativas de pesquisa e desenvolvimento**. Novos projetos, experimentos, agentes, ferramentas e produtos SaaS podem ser adicionados continuamente por meio de novos repositórios e submodules.

---

## Descrição / Contexto

Este repositório funciona como um **hub central dos meus projetos pessoais**, reunindo diferentes iniciativas desenvolvidas ao longo da minha trajetória em programação, dados, Inteligência Artificial, automação e desenvolvimento de produtos.

A organização é dividida em três grandes grupos:

### 1. Projetos de Terceiros e Estudos — Públicos

Reúne **submodules apontando para projetos da DIO, bootcamps, formações, comunidades e outros projetos externos**, utilizados para estudo, adaptação, experimentação e exploração técnica.

> **Nota técnica:** os itens desta categoria são referenciados via **Git Submodule apontando direto para o repositório original do autor**, fixado em um commit específico — não são forks no sentido do GitHub (não existe o badge "forked from" nem uma cópia própria do repositório). O histórico e a autoria originais ficam integralmente preservados. O mapa completo de cada submodule (pasta, repositório de origem e tipo) está na seção [Submódulos](#-submódulos).

Entre os conteúdos estão projetos relacionados a:

- Python;
- Data Science;
- Machine Learning;
- Inteligência Artificial;
- IA Generativa;
- Automação;
- APIs;
- Cloud;
- Segurança;
- Engenharia de Software;
- Desenvolvimento de agentes.

Também fazem parte dessa categoria **submodules e adaptações de ferramentas e projetos externos**, utilizados como base para estudar arquiteturas, testar tecnologias, modificar funcionalidades e desenvolver integrações próprias.

#### Evolution API

Um dos exemplos é a referência à **Evolution API** (submodule apontando direto para `EvolutionAPI/evolution-api`) como base para estudos e experimentações relacionados a WhatsApp e automação.

Os experimentos podem envolver:

- Integração com WhatsApp;
- Webhooks;
- APIs;
- n8n;
- AI Agents;
- CRM;
- Automação de atendimento;
- Gestão de leads;
- Memória contextual;
- Workflows comerciais.

#### DIO — Lab Open Source

Submodule apontando para `digitalinnovationone/dio-lab-open-source`, repositório do lab **"Contribuindo em um Projeto Open Source no GitHub"** da Digital Innovation One, usado como registro de estudo e prática de contribuição open source.

#### Case BI — Power BI Analyst

Submodule apontando para `julianazanelatto/power_bi_analyst`, fixado em um commit específico como referência de estudo de caso em análise de dados com Power BI. Mantido intocado — o pin não é atualizado automaticamente com o upstream.

Esses repositórios públicos têm principalmente caráter de **estudo, experimentação, extensão e integração**, mantendo a referência ao projeto original quando aplicável.

> Projetos de terceiros permanecem sujeitos às respectivas licenças e condições de uso. A presença de um submodule neste hub não implica autoria do projeto original — cada um mantém a atribuição ao autor/organização de origem.

### 2. Projetos Pessoais em Desenvolvimento e SaaS — Privados

Nesta categoria estão os projetos autorais que fazem parte da minha linha atual de **Pesquisa / P&D e desenvolvimento de produtos**, principalmente nas áreas de:

- Agentic AI;
- Multi-Agent Systems;
- AI Agents;
- n8n;
- CRM;
- Automação empresarial;
- Marketing Automation;
- RAG;
- SaaS;
- Financial Intelligence;
- Travel-Tech;
- Data Engineering;
- Sistemas proprietários de IA.

Entre as principais iniciativas estão projetos como:

- **ConectaAI** — SaaS de agentes de IA e central de serviços de IA para empresas;
- **JARVIS** — infraestrutura central de orquestração de IA e automação;
- **JhonesAI Ecosystem** — pesquisa em inteligência financeira, travel-tech e sistemas multiagente;
- **DDuas** — empresa em parceria de análise de dados e monitoramento para empresas, com o pipeline correspondente em **DDuas-Pipeline**;
- Outros produtos, agentes e infraestruturas em desenvolvimento.

> **Nota sobre a família ConectaAI:** por trás do nome existem três repositórios distintos, mantidos separados de propósito — `ConectaAI` (produto/SaaS público), `conectaAI_deploy` (repositório de deploy, privado) e `conecta-ai` (SaaS de agentes de IA para WhatsApp, privado). Os três estão referenciados como submodules independentes na seção [Submódulos](#-submódulos).

Esses projetos podem envolver:

- Código proprietário;
- Dados confidenciais;
- Estratégias de negócio;
- Arquiteturas experimentais;
- Produtos SaaS;
- Infraestrutura interna;
- Componentes comerciais.

Por isso, muitos permanecem em **repositórios privados** e não são publicados neste hub.

### 3. Projetos Pequenos e Auxiliares — Públicos

Também fazem parte do ecossistema pequenos scripts, notebooks e ferramentas desenvolvidos para resolver problemas específicos, testar tecnologias ou servir como componentes auxiliares.

Exemplos:

- Análise de rede;
- Scripts Python;
- Automação de tarefas;
- Processamento de arquivos;
- NLP;
- Computer Vision;
- Experimentos de dados;
- Integrações;
- Utilitários de desenvolvimento;
- Notebooks experimentais.

Esses projetos representam principalmente **experimentação rápida e desenvolvimento de componentes**, podendo alguns deles evoluir posteriormente para iniciativas maiores.

---

## 🧭 Origem do Projeto

O hub foi criado em março de 2026 para reunir, num único índice, repositórios que já existiam separados: primeiro sete submodules (estudos de terceiros apontando para o upstream e projetos próprios), depois os projetos autorais (JhonesAI Ecosystem, Jarvis, ConectaAI), OCR e Projetos Pequenos, o Conecta AI, o jhones-trader e, em agosto de 2026, uma reorganização dos submodules com o mapa abaixo. Em setembro de 2026 o GrokBot passou de submodule a pasta normal deste repositório.

---

## 🎯 Objetivo deste Hub

A ideia deste repositório é funcionar como um **índice central dos diferentes projetos que compõem minha trajetória técnica**, mantendo separados os projetos externos, os projetos autorais e os experimentos menores.

```mermaid
flowchart LR
    t1["Terceiros / Estudos"] --> t2["Experimentação"] --> t3["Projetos Autorais"]
    t3 --> t4["Pesquisa / P&D"] --> t5["SaaS / Produtos"] --> t6["Infraestrutura de IA"]
```

Alguns projetos são independentes, enquanto outros fazem parte de iniciativas maiores e podem futuramente ser integrados a sistemas como **ConectaAI, JARVIS e outras infraestruturas do ecossistema**.

---

## 🔬 Linha de Pesquisa / Desenvolvimento — o que este repositório demonstra

- Organização de múltiplos projetos;
- Git Submodules;
- Arquitetura modular;
- Experimentação técnica;
- Pesquisa aplicada;
- Desenvolvimento de produtos;
- Agentic AI;
- SaaS;
- Data Science;
- Automação;
- Engenharia de Software;
- Integração de sistemas;
- Evolução de projetos independentes para um ecossistema integrado.

---

## 🏗️ Arquitetura do Repositório

Os projetos são mantidos em repositórios independentes e conectados a este hub por meio de **Git Submodules** — cada pasta abaixo é um repositório próprio, fixado em um commit específico. A única exceção é `GrokBot/`, que é uma pasta normal deste repositório.

```mermaid
flowchart TB
    root["Projetos Pessoais"]
    subgraph terc["Terceiros / Estudos"]
        direction LR
        dio["DIO"]
        evo["Evolution API"]
        bi["Case BI"]
        ext["Outros projetos externos"]
    end
    subgraph aut["Projetos Autorais"]
        direction LR
        ai["AI"]
        data["Data"]
        auto["Automation"]
        saas["SaaS"]
        res["Research"]
    end
    subgraph peq["Projetos Pequenos"]
        direction LR
        scr["Scripts"]
        nb["Notebooks"]
        utl["Utilities"]
    end
    root --> terc
    root --> aut
    root --> peq
```

| Grupo | Como entra no hub |
|---|---|
| Terceiros / Estudos | submodule direto pro upstream, sem fork no GitHub |
| Projetos Autorais | submodule pro meu próprio repositório |
| Projetos Pequenos | submodule pro meu próprio repositório |

### Visão do ecossistema

```mermaid
flowchart LR
    pp["Projetos Pessoais"]
    pp --> os1["Open Source"] --> os2["Submodules / DIO"]
    pp --> pa1["Projetos Autorais"] --> pa2["SaaS / IA / Data"]
    pp --> ex1["Experimentos"] --> ex2["Scripts / Labs"]
    pa2 --> conecta["ConectaAI"]
    pa2 --> jarvis["JARVIS"]
    pa2 --> jhones["JhonesAI"]
    conecta --> eco["Ecossistema de IA"]
    jarvis --> eco
    jhones --> eco
```

---

## 🧩 Submódulos

| Pasta | Repositório | Tipo | Descrição |
|---|---|---|---|
| `evolution-api` | [EvolutionAPI/evolution-api](https://github.com/EvolutionAPI/evolution-api) | Terceiro — submodule direto (não é fork) | Evolution API — API open-source de integração com WhatsApp |
| `dio-lab-open-source` | [digitalinnovationone/dio-lab-open-source](https://github.com/digitalinnovationone/dio-lab-open-source) | Terceiro — submodule direto (não é fork) | Lab "Contribuindo em um Projeto Open Source no GitHub" da DIO |
| `power_bi_analyst` | [julianazanelatto/power_bi_analyst](https://github.com/julianazanelatto/power_bi_analyst) | Terceiro — submodule direto, **pin fixo intocado** (`b010c18`) | Case de estudo em análise de dados com Power BI |
| `ConectaAI` | [Dubbern/ConectaAI](https://github.com/Dubbern/ConectaAI) | Próprio — público | SaaS de agentes de IA |
| `conectaAI_deploy` | [Dubbern/conectaAI_deploy](https://github.com/Dubbern/conectaAI_deploy) | Próprio — privado, **intocado** | Repositório de deploy do ConectaAI |
| `conecta-ai` | [Dubbern/conecta-ai](https://github.com/Dubbern/conecta-ai) | Próprio — privado | SaaS de agentes de IA para WhatsApp |
| `Jarvis` | [Dubbern/Jarvis](https://github.com/Dubbern/Jarvis) | Próprio — público | Infraestrutura central de orquestração de IA e automação |
| `JhonesAI_Ecosystem` | [Dubbern/JhonesAI_Ecosystem](https://github.com/Dubbern/JhonesAI_Ecosystem) | Próprio — público | Multi-Agent Cognitive Investment & Travel & Financial Intelligence |
| `jhones-trader` | [Dubbern/jhones-trader](https://github.com/Dubbern/jhones-trader) | Próprio — privado | Sistema cognitivo de trading — 6 camadas, 30+ módulos Python |
| `DDuas` | [Dubbern/DDuas](https://github.com/Dubbern/DDuas) | Próprio — público | Empresa em parceria de análise de dados e monitoramento para empresas |
| `DDuas-Pipeline` | [Dubbern/DDuas-Pipeline](https://github.com/Dubbern/DDuas-Pipeline) | Próprio — privado | 🟢 Concluído — pipeline de credit scoring (feature engineering, treino Logistic/XGBoost, monitoramento IV/PSI/WOE em lote) entregue em consultoria de dados para a DDuas |
| `BootcampSantander` | [Dubbern/BootcampSantander](https://github.com/Dubbern/BootcampSantander) | Próprio — público | Projetos do bootcamp Santander |
| `ocr` | [Dubbern/OCR](https://github.com/Dubbern/OCR) | Próprio — público | Projeto de OCR |
| `projetos_pequenos` | [Dubbern/Projetos_Pequenos](https://github.com/Dubbern/Projetos_Pequenos) | Próprio — público | Scripts e utilitários menores |
| `saas-atendimento-frame` | [Dubbern/saas-atendimento-frame](https://github.com/Dubbern/saas-atendimento-frame) | Próprio — privado, **intocado** | Base do SaaS Conecta v1 |
| `Case-Embarcados` | [Dubbern/Case-Embarcados](https://github.com/Dubbern/Case-Embarcados) | Próprio — privado, **intocado** | Primeiro case de teste em sistemas embarcados |
| `GrokBot/` | pasta deste repositório (não é submodule) | Próprio | Camada de comunicação com o Grok (xAI) para uso complementar em projetos — ver [GrokBot/README.md](GrokBot/README.md) |

> Itens marcados **intocado** têm o pin do submodule mantido deliberadamente parado — não são atualizados automaticamente junto com os demais.

### Natureza dos projetos

Os projetos deste ecossistema podem possuir diferentes estágios:

- **🟢 Concluído** — projetos finalizados e mantidos como portfólio, referência técnica ou registro acadêmico.
- **🔵 Pesquisa / P&D** — projetos experimentais ou de pesquisa aplicada, geralmente em evolução contínua.
- **🟡 Em Desenvolvimento** — produtos, SaaS, agentes e sistemas que continuam sendo construídos e evoluídos.
- **⚪ Arquivado** — projetos finalizados que permanecem como registro histórico da evolução técnica.

---

## ⚙️ Funcionamento — como clonar

```bash
# Clonar o hub com os submodules públicos
git clone --recurse-submodules https://github.com/Yuri-Fernando/Projetos_Pessoais.git

# Ou, depois de um clone simples
git submodule update --init --recursive
```

Submodules que apontam para repositórios privados só são baixados por quem tem acesso a eles; para os demais, a pasta fica vazia, e o restante do hub funciona normalmente.

---

## 🛠️ Tecnologias

O hub em si é organização: **Git** e **Git Submodules** (`.gitmodules`). As tecnologias de cada projeto ficam no README de cada repositório referenciado; os temas cobertos estão listados nas três categorias acima (Python, Data Science, Machine Learning, IA generativa, agentes, n8n, APIs, cloud, segurança).

---

## 🗺️ Roadmap

- **Criação do hub e primeiros submodules** ✅ Concluída — março de 2026.
- **Projetos autorais, OCR, Projetos Pequenos, Conecta AI e jhones-trader** ✅ Concluída — março a agosto de 2026.
- **Reorganização dos submodules e mapa no README** ✅ Concluída — agosto de 2026.
- **Novos projetos, experimentos, agentes e produtos** ⏳ Contínua — adicionados por novos repositórios e submodules conforme surgem.

---

## 🕓 Histórico e Mudanças

| Data | O que mudou |
|---|---|
| 2026-03-25 | Commit inicial e primeiros 7 submodules; URLs migradas para a organização Dubbern; JhonesAI_Ecosystem, Jarvis e ConectaAI adicionados |
| 2026-04-01 | Submodules OCR e Projetos_Pequenos |
| 2026-06-30 | Conecta AI como submodule (`v0.1.0-beta`) |
| 2026-08-13 | jhones-trader como submodule |
| 2026-08-18 | Reorganização dos submodules e atualização do README |
| 2026-09-16 | GrokBot adicionado e convertido de submodule para pasta normal |

---

## 🧩 Relação com Outros Projetos — Pesquisa e Desenvolvimento

Este hub também representa uma camada de organização da minha linha contínua de **Pesquisa e Desenvolvimento em IA, automação, dados e SaaS**.

A dinâmica é:

```mermaid
flowchart LR
    i1["Ideia"] --> i2["Pesquisa"] --> i3["Protótipo"] --> i4["Experimentação"]
    i4 --> i5["Validação"] --> i6["Projeto"] --> i7["Produto / SaaS"]
```

Por isso, alguns projetos começam como pequenos experimentos, enquanto outros evoluem para infraestruturas maiores e proprietárias.

Os projetos de portfólio publicados diretamente em [github.com/Yuri-Fernando](https://github.com/Yuri-Fernando) (por exemplo, [championchip-rv32-sky130](https://github.com/Yuri-Fernando/championchip-rv32-sky130), [ThemisAI](https://github.com/Yuri-Fernando/ThemisAI) e [VisionBrain](https://github.com/Yuri-Fernando/VisionBrain)) são independentes deste hub.

---

## ⚠️ Limitações

- Vários submodules apontam para repositórios privados e não podem ser clonados publicamente;
- Itens **intocado** têm o pin parado de propósito e podem estar atrás do upstream;
- O hub não tem código próprio executável além do `GrokBot/`; não há testes nem CI neste repositório.

---

## Contexto / Observações — projetos de terceiros

Os submodules de terceiros (DIO, Evolution API, Case BI) apontam diretamente para o repositório original do autor, fixados em um commit específico — não são forks no sentido do GitHub. São mantidos principalmente para:

- Estudo;
- Experimentação;
- Aprendizado;
- Adaptação;
- Integração;
- Testes de novas tecnologias;
- Exploração de arquiteturas existentes.

Quando um projeto externo é utilizado como base, a referência e a licença original devem ser preservadas conforme as condições definidas pelo projeto de origem.

---

## Status

🔵 **Pesquisa / P&D — Ecossistema em evolução contínua.**

A estrutura foi criada para acompanhar a evolução de uma coleção de projetos independentes para um **ecossistema integrado de IA, automação, dados e software**, mantendo públicos os projetos que podem ser compartilhados e privados aqueles que envolvem propriedade intelectual, dados confidenciais ou produtos em desenvolvimento.

---

## 🤖 Autor

**Yuri Fernando Dubbern**

Engenharia Elétrica · Ciência da Computação · Inteligência Artificial ·
Sistemas Embarcados · Projeto de Hardware · Pesquisa e Desenvolvimento

[LinkedIn](https://www.linkedin.com/in/yuridubbern) · [GitHub](https://github.com/Yuri-Fernando) · [Lattes](http://lattes.cnpq.br/7151392692642166) · [Linktree](https://linktr.ee/yuri.f.dubbern)

---

## Licença

MIT — ver [LICENSE](LICENSE). Vale para o conteúdo próprio; cada submódulo mantém a licença do repositório de origem.
