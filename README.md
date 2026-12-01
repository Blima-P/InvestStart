# 📈 InvestStart

> O ponto de partida para quem nunca investiu.

![CI](https://github.com/Blima-P/InvestStart/actions/workflows/ci.yml/badge.svg)
![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-TypeScript-61DAFB?logo=react&logoColor=black)
![Licença](https://img.shields.io/badge/licen%C3%A7a-MIT-green)

O **InvestStart** vai ser uma aplicação web que, a cada execução, coleta dados atualizados do mercado e sugere
oportunidades de investimento de forma **educativa**, considerando potencial de crescimento no curto e
longo prazo, nível de risco e o perfil do investidor iniciante.

**Hoje** só a fundação está pronta (fase 0): backend e frontend se comunicam, sobem com um comando no Docker e passam por lint, testes e build no CI. Coleta, análise e carteira ainda não foram implementadas.

> ⚠️ **Aviso:** o InvestStart é um projeto educacional/Pessoal e **não constitui recomendação de investimento**.
> Rentabilidade passada não garante rentabilidade futura. Consulte um profissional certificado antes de investir.

## 🚦 Status

| Fase | Situação |
|---|---|
| 0 – Fundação | ✅ Concluída (v0.1.0) |
| 1 – Coleta de dados | ⚪ Não iniciada |
| 2 – Motor de análise | ⚪ Não iniciada |
| 3 – Perfil e carteira | ⚪ Não iniciada |
| 4 – Frontend | ⚪ Não iniciada |
| 5 – Publicação | ⚪ Não iniciada |

Detalhes em [docs/PLANO.md](docs/PLANO.md).

## 🏗️ Arquitetura

```mermaid
flowchart LR
    navegador(["Navegador"])
    subgraph compose["Docker Compose"]
        frontend["<b>frontend</b><br/>React + TypeScript<br/>servido pelo nginx :8080"]
        subgraph backend["backend · FastAPI :8000"]
            api["api/<br/>rotas REST"]
            collectors["collectors/<br/>coleta de dados"]
            analysis["analysis/<br/>score e risco"]
            portfolio["portfolio/<br/>carteira sugerida"]
            db[("db/<br/>SQLite → PostgreSQL")]
        end
    end
    fontes(["brapi · BCB SGS · Tesouro<br/>CoinGecko · yfinance"])

    navegador --> frontend
    frontend -- "/api/* (mesma origem)" --> api
    api -.-> portfolio
    portfolio -.-> analysis
    analysis -.-> collectors
    collectors -.-> fontes
    collectors -.-> db

    classDef planejado stroke-dasharray: 5 5
    class collectors,analysis,portfolio,db,fontes planejado
```

Linhas e caixas tracejadas são o que está **planejado** (fases 1 a 3). O que existe hoje: o nginx serve o React e repassa `/api/*` para o FastAPI, então o navegador não precisa de CORS; a rota `/api/health` responde e o Docker Compose só sobe o frontend depois que ela fica saudável.

## 🎯 Público-alvo

Investidores iniciantes que não sabem por onde começar.

## 🧩 Mercados analisados (MVP)

| Classe | Exemplos |
|---|---|
| Ações B3 | PETR4, VALE3, ITUB4 |
| Fundos Imobiliários (FIIs) | HGLG11, MXRF11 |
| Tesouro Direto / Renda Fixa | Tesouro Selic, IPCA+, Prefixado, CDB |
| ETFs | BOVA11, IVVB11 |
| Criptomoedas | BTC, ETH, SOL |

## 🛠️ Stack

- **Backend:** Python 3.12 + FastAPI
- **Frontend:** React + TypeScript (Vite)
- **Banco de dados:** SQLite (MVP) → PostgreSQL
- **Fontes de dados:** brapi.dev, API do Banco Central (SGS), Tesouro Transparente, CoinGecko, yfinance

## ▶️ Como rodar

### Com Docker (um comando)

Pré-requisito: [Docker Desktop](https://www.docker.com/products/docker-desktop/).

```powershell
docker compose up --build
```

- Site: http://localhost:8080
- API e documentação: http://localhost:8000/docs

Para parar: `Ctrl+C` e depois `docker compose down`.

### Sem Docker (modo desenvolvimento)

Pré-requisitos: Python 3.12 e Node.js 20+. Use dois terminais.

**Backend**

```powershell
cd backend
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -e ".[dev]"
Copy-Item .env.example .env
uvicorn app.main:app --reload
```

A API sobe em http://localhost:8000 e a documentação fica em http://localhost:8000/docs.

**Frontend**

```powershell
cd frontend
npm install
npm run dev
```

O site abre em http://localhost:5173.
Mais detalhes em [backend/README.md](backend/README.md) e [frontend/README.md](frontend/README.md).

## 🗂️ Estrutura

```
InvestStart/
├── backend/             # API FastAPI: coleta, análise e carteira
├── frontend/            # interface em React + TypeScript (Vite)
├── docs/                # requisitos, regras, plano e decisões
└── docker-compose.yml   # sobe tudo com um comando
```

## 📚 Documentação

- [Requisitos](docs/REQUISITOS.md)
- [Regras de negócio](docs/REGRAS.md)
- [Plano de execução](docs/PLANO.md)
- [Decisões técnicas](docs/DECISOES.md)
- [Changelog](CHANGELOG.md)

## 👤 Autor

**Pedro Braga de Lima** · [GitHub](https://github.com/Blima-P) · [LinkedIn](https://www.linkedin.com/in/pedrobragadelima/) · [Portfólio](https://blima-p.github.io/Portfolio/)

## 📄 Licença

[MIT](LICENSE)
