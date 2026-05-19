# Showroom Velocidade 🚗

> [🇺🇸 English](./README.md) | 🇧🇷 Português

> [!IMPORTANT]
> **Aviso:** O código-fonte deste projeto é fechado, pois trata-se de um produto SaaS comercial proprietário desenvolvido em sociedade. Este repositório funciona como um **estudo de caso arquitetural**.

![Next.js](https://img.shields.io/badge/Framework-Next.js_14-black.svg)
![TypeScript](https://img.shields.io/badge/Linguagem-TypeScript-3178C6.svg)
![Status](https://img.shields.io/badge/Status-SaaS_Comercial-brightgreen.svg)
![Model](https://img.shields.io/badge/Modelo-WaaS_(Website_as_a_Service)-blue.svg)

---

## Visão Geral

O **Showroom Velocidade** é uma plataforma SaaS comercial construída como um produto **Website-as-a-Service (WaaS)** voltado para concessionárias de veículos. O produto resolve uma lacuna concreta de mercado: concessionárias de pequeno e médio porte no Brasil não possuem infraestrutura digital acessível e performática para competir com as grandes redes de varejo automotivo. Cada concessionária recebe uma vitrine digital com identidade própria, gerenciada a partir de um backend administrativo compartilhado e multi-tenant.

---

## Desafios de Negócio

### 1. Gestão de Catálogo de Inventário

Concessionárias gerenciam inventários heterogêneos — múltiplas marcas, modelos, anos, versões e configurações de financiamento — que mudam constantemente. O desafio central foi construir um **sistema de catálogo flexível o suficiente para qualquer tipo de veículo**, mas simples o bastante para ser operado por equipes sem perfil técnico.

**Problema:** As equipes atualizavam páginas HTML estáticas manualmente ou dependiam de plataformas de classificados de terceiros (com altas taxas de comissão) para listar os veículos.

**Solução:** Um painel administrativo com campos dinâmicos e gerenciamento de imagens, permitindo que a equipe publique, atualize ou remova anúncios em menos de 60 segundos.

---

### 2. Geração de Leads & Automação via WhatsApp

No varejo automotivo brasileiro, o **WhatsApp é o principal canal de conversão**. A maioria das intenções de compra chega via mensagem direta, não por formulários. O sistema precisava reduzir o atrito entre o prospect visualizar um veículo online e iniciar o contato.

**Problema:** Formulários genéricos de "fale conosco" têm baixa taxa de conversão. Os prospects abandonam o fluxo antes de chegar à equipe de vendas.

**Solução:** Cada anúncio de veículo gera um **deep link do WhatsApp pré-preenchido e contextualizado** — contendo nome, ano e preço do veículo — de modo que o prospect abre uma conversa com a mensagem já escrita. Atrito medido: zero campos para o usuário preencher.

---

### 3. Performance como Requisito Comercial

Posicionamento em SEO e velocidade de página impactam diretamente o volume de leads em buscas locais ("*concessionária [cidade]*"). Um site lento é um passivo de negócio.

**Problema:** Construtores de sites por template (Wix, temas Shopify) entregam scores Lighthouse de 40–60 no mobile. Isso é inaceitável para mercados competitivos em SEO.

**Solução:** Atingir **100/100 no Lighthouse em mobile** através de:
- Geração Estática (SSG) para todas as páginas públicas
- Otimização de imagens via `next/image` com entrega WebP e AVIF
- Zero JavaScript client-side nas páginas de listagem (renderizado no servidor, sem hydration)
- Cache de borda (CDN) para todos os assets estáticos

---

### 4. Arquitetura SaaS Multi-Tenant

O produto atende múltiplas concessionárias a partir de um único deployment. Cada tenant recebe um namespace de dados isolado, suporte a domínio customizado e identidade visual independente (logo, paleta de cores, horário de funcionamento).

**Problema:** Gerenciar N deployments separados para N clientes é operacionalmente insustentável.

**Solução:** Um modelo de **infraestrutura compartilhada, dados isolados** usando schema de banco de dados multi-tenant com isolamento em nível de linha, combinado com um sistema de tematização guiado por configuração para que cada vitrine tenha identidade visual distinta sem duplicação de código.

---

## Arquitetura Técnica

```
┌─────────────────────────────────────────────────────────────────────┐
│                        SHOWROOM VELOCIDADE                          │
│                  Plataforma SaaS Multi-Tenant                       │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │               CAMADA DE VITRINE PÚBLICA                      │  │
│  │                                                              │  │
│  │   Next.js 14 (App Router)  ──────────────────────────────►  │  │
│  │   Geração Estática (SSG)                                     │  │
│  │   ├── /[slug]/             ← Home da concessionária          │  │
│  │   ├── /[slug]/vehicles/    ← Catálogo (SSG + ISR)            │  │
│  │   └── /[slug]/vehicles/[id]← Detalhe + CTA WhatsApp          │  │
│  │                                                              │  │
│  │   Lighthouse: 100 / 100 / 100 / 100 (mobile)                │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                              │                                      │
│                   API Routes (Next.js)                              │
│                              │                                      │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │                  CAMADA DE PAINEL ADMIN                      │  │
│  │                                                              │  │
│  │   Controle de acesso por perfil (Gerente / Vendedor)         │  │
│  │   ├── CRUD de veículos (publicar, editar, arquivar)          │  │
│  │   ├── Upload de imagens (multi-foto, conversão WebP auto)    │  │
│  │   └── Config do tenant (identidade visual, contato, horário) │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                              │                                      │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │                     CAMADA DE DADOS                          │  │
│  │                                                              │  │
│  │   PostgreSQL (multi-tenant, isolamento por linha)            │  │
│  │   ├── tenants          ← Uma linha por concessionária        │  │
│  │   ├── vehicles         ← FK tenant_id + schema de catálogo   │  │
│  │   └── media_assets     ← URLs de CDN por veículo             │  │
│  │                                                              │  │
│  │   Object Storage       ← Fotos dos veículos (WebP/AVIF)      │  │
│  └──────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

### Stack Tecnológica

| Camada | Tecnologia | Justificativa |
|---|---|---|
| **Frontend** | Next.js 14 (App Router) | SSG + ISR para score máximo no Lighthouse |
| **Linguagem** | TypeScript | Tipagem ponta a ponta no frontend e na API |
| **Estilização** | Tailwind CSS | Utilitário, com tematização multi-tenant via configuração |
| **Banco de Dados** | PostgreSQL | Isolamento por linha por tenant, catálogo relacional |
| **Armazenamento** | Object Storage (CDN) | Imagens servidas da borda, sem carga no servidor de origem |
| **Deploy** | Vercel / VPS Dedicado | Edge functions para API, CDN global para estáticos |

---

## Decisões Técnicas Relevantes

### Geração Estática em vez de SSR

Todas as páginas públicas de listagem são geradas estaticamente no momento do build e revalidadas via **Incremental Static Regeneration (ISR)**. Isso significa que cada acesso de um crawler de buscas ou de um comprador em potencial serve um arquivo HTML pré-construído — sem consulta ao banco de dados, sem computação de servidor, TTFB abaixo de 100ms globalmente.

### Geração de Deep Link para WhatsApp

Cada página de detalhe de veículo gera um link parametrizado do WhatsApp em tempo de renderização:

```
https://wa.me/[TELEFONE]?text=Olá, tenho interesse no [ANO] [MARCA] [MODELO] por R$ [PREÇO]
```

Esse padrão elimina o ciclo tradicional formulário → e-mail → resposta, conectando prospects diretamente à caixa de entrada do WhatsApp da equipe de vendas com uma mensagem pré-qualificada.

### Sistema de Tematização Multi-Tenant

Em vez de implantar instâncias Next.js separadas por tenant, a plataforma usa um **objeto de configuração injetado em tempo de requisição** baseado no subdomínio ou domínio customizado de entrada. Variáveis CSS, logos e metadados são resolvidos a partir da config do tenant, fazendo o mesmo código renderizar identidades visuais completamente distintas.

---

## Métricas de Negócio (Anonimizadas)

| Métrica | Resultado |
|---|---|
| **Score Lighthouse Mobile** | 100 / 100 / 100 / 100 |
| **Tempo médio para publicar um veículo** | < 60 segundos |
| **Canal de leads principal** | WhatsApp (primário), Ligação direta (secundário) |
| **Modelo de infraestrutura** | Multi-tenant (infra compartilhada, dados isolados) |

---

*Desenvolvido em sociedade comercial por Pedro Leanza. Todo o código-fonte é proprietário.*
