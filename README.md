# 🛍️ Achadinhos Tech — Automação Mercado Livre → WhatsApp

> Pipeline completo de scraping, geração de link e envio automático de ofertas de tecnologia do Mercado Livre para grupos de WhatsApp.

---

## 📌 Visão Geral

Sistema de automação em **3 workflows n8n** que coleta produtos em promoção no Mercado Livre, gera legendas com IA e distribui automaticamente para grupos de WhatsApp. Utiliza Puppeteer para autenticação e scraping autenticado, Redis para persistência de sessão e AI Agent para geração de legendas otimizadas.

---

## ⚙️ Arquitetura — 3 Workflows em Pipeline

```
┌─────────────────────────────────────────────────────────┐
│  WORKFLOW 1: Coletar Link                               │
│  Schedule Trigger (agendado) ou Manual                  │
│       ↓                                                 │
│  Set Credenciais                                        │
│       ↓                                                 │
│  Puppeteer → Autenticação ML (captura cookies)          │
│       ↓                                                 │
│  Salvar Cookies no Redis                                │
│       ↓                                                 │
│  Testar Cookies (GET /ofertas)                          │
│       ↓                                                 │
│  IF Cookies válidos?                                    │
│    ├── SIM: Preparar headers → Setup Sheets             │
│    └── NÃO: Adicionar cookie manualmente (fallback)     │
│       ↓                                                 │
│  Gerar páginas e categorias ML                          │
│       ↓                                                 │
│  Loop Páginas → Jina AI (ler listagem) →                │
│    Extrair produtos do Markdown                         │
│       ↓                                                 │
│  Loop Produtos → Redis (get cookie) →                   │
│    Puppeteer (scraping detalhado) →                     │
│    Extrair preço e imagem do HTML                       │
│       ↓                                                 │
│  Google Sheets (salvar/atualizar produto)               │
└─────────────────────────────────────────────────────────┘
              ↓ (trigger por nova linha no Sheets)
┌─────────────────────────────────────────────────────────┐
│  WORKFLOW 2: Gerar Link                                 │
│  Google Sheets Trigger                                  │
│       ↓                                                 │
│  Get Cookie (Redis)                                     │
│       ↓                                                 │
│  HTTP Request → get-setcookies ML                       │
│       ↓                                                 │
│  merge-cookies → set-cookie (Redis)                     │
│       ↓                                                 │
│  HTTP Request → Gerar link ML                           │
│       ↓                                                 │
│  Atualizar link no Google Sheets                        │
└─────────────────────────────────────────────────────────┘
              ↓ (agendado)
┌─────────────────────────────────────────────────────────┐
│  WORKFLOW 3: Enviar Link                                │
│  Schedule Trigger                                       │
│       ↓                                                 │
│  Buscar ofertas não enviadas (Sheets)                   │
│       ↓                                                 │
│  Filtrar ofertas não enviadas                           │
│       ↓                                                 │
│  Loop Promoções                                         │
│       ↓                                                 │
│  AI Agent → Gerar legenda (Gemini)                      │
│       ↓                                                 │
│  Evolution API → Enviar imagem + legenda (WhatsApp)     │
│       ↓                                                 │
│  Aguardar intervalo → Marcar como enviado               │
└─────────────────────────────────────────────────────────┘
```

---

## 🧠 Destaques Técnicos

### Autenticação robusta com fallback
O workflow autentica no Mercado Livre via Puppeteer, valida os cookies com um request de teste real (`/ofertas`) e tem fallback manual para inserção direta de cookies no Redis — garantindo continuidade mesmo quando o fluxo de login muda.

### Scraping em duas camadas
1. **Jina AI** para leitura das páginas de listagem e extração do Markdown com os produtos
2. **Puppeteer autenticado** para scraping detalhado de cada produto (preço real, imagem, estoque)

### Gerenciamento de cookies em Redis
Os cookies de sessão do ML são armazenados e recuperados do Redis em cada etapa que exige autenticação — evitando re-logins desnecessários e rate limiting.

### Legenda gerada por AI Agent
O AI Agent (Gemini) analisa cada oferta e gera uma legenda otimizada para WhatsApp com preço atual, desconto percentual e CTA de compra — formatada para o grupo de ofertas.

---

## 🛠️ Stack Técnica

| Componente | Tecnologia |
|------------|-----------|
| Orquestração | n8n |
| Scraping / Autenticação | Puppeteer (headless browser) |
| Leitura de listagens | Jina AI |
| Sessão/Cookies | Redis |
| Geração de legenda | AI Agent + Google Gemini |
| Armazenamento | Google Sheets |
| WhatsApp | Evolution API |
| Trigger coleta | Schedule + Manual |
| Trigger link | Google Sheets Trigger |
| Trigger envio | Schedule |

---

## 📋 Funcionalidades

- ✅ Autenticação automática no Mercado Livre via Puppeteer
- ✅ Validação de cookies com request de teste real
- ✅ Fallback manual para cookies expirados
- ✅ Leitura de listagens por categoria via Jina AI
- ✅ Scraping autenticado de preço e imagem por produto
- ✅ Geração de link limpo via API do ML
- ✅ Legenda otimizada gerada por IA (preço + desconto + CTA)
- ✅ Envio de imagem + texto para grupo de WhatsApp
- ✅ Controle de envios (evita duplicatas)
- ✅ Intervalo configurável entre envios

---

## 📁 Arquivos
```
1 Coletar link.json   — Workflow 1: autenticação, scraping e coleta
2 Gerar Link.json     — Workflow 2: geração e atualização de link
3 Enviar link.json    — Workflow 3: legenda com IA e envio WhatsApp
```

---

*Projeto desenvolvido para o canal de ofertas tech @techsouls.ofertas*
