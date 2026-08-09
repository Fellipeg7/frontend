# Frontend — Dashboard de Cripto

Front-end (React + Vite) de um dashboard para **bot de criptomoedas** — acompanhamento de operações, saldo, estratégias e performance.

> ⚠️ **Status: estrutura inicial** — os arquivos ainda estão sendo implementados (esqueleto com componentes planejados).

## 🗂️ Estrutura planejada

```
src/
├── components/
│   ├── dashboard/    → StatsCard, CurrencyBalance, PerformaceChart, RecentTrades, BotToggle
│   ├── layout/       → Header, Sidebar, MainLayout
│   └── ui/           → Button, Card, Table
├── pages/            → Dashboard, History, Settings, Strategies
├── data/             → mockData.js (dados de exemplo)
└── styles/           → global.css, variables.css
```

## 🚀 Rodar

```bash
npm install
npm run dev
```

## 🛠️ Stack

- React + Vite
- JavaScript (JSX)
- CSS Modules / variáveis
