<p align="center">
  <img src="assets/banner-github-showcase.png" alt="Volte!Sempre: gestão, PDV e IA para o varejo" width="100%">
</p>

# Volte!Sempre

Plataforma de gestão, frente de caixa (PDV), estoque, financeiro e vendas online para o varejo, com um assistente de IA (o **Bento**) que faz o trabalho pesado de cadastro e análise. Funciona como aplicativo (PWA) no celular, tablet ou computador que a loja já tem.

**Já está em produção, com usuários reais.**

- Versão oficial para conhecer e testar: **https://appvoltesempre.vercel.app**
- Autor: João Davies

> Este repositório é uma **vitrine**: apresenta o produto, a arquitetura e as decisões de engenharia. O código-fonte do sistema é privado. Todas as telas abaixo usam dados fictícios de demonstração (marca "Volte"), nunca dados de clientes.

---

## O problema

O lojista raramente abandona um sistema por falta de vontade. Abandona pelo atrito diário: cadastro lento de mercadoria, catálogo grande que trava, validade e estoque sem controle, e um financeiro que não mostra quanto sobrou depois de descontos, taxas e contas a prazo.

A tese do Volte!Sempre: **a tecnologia se adapta ao ritmo do balcão**, sem hardware caro, sem implantação demorada e sem travar a venda na frente do cliente.

---

## Telas reais (dados de demonstração)

| Início (desktop) | Início (mobile) |
|---|---|
| ![Início desktop](assets/screens/home-desktop.png) | ![Início mobile](assets/screens/home-mobile.png) |

| Frente de caixa (PDV) | Estoque com grade e lotes |
|---|---|
| ![PDV](assets/screens/pdv.png) | ![Estoque](assets/screens/estoque.png) |

| Bento: cadastro com IA | Financeiro |
|---|---|
| ![Bento](assets/screens/bento-ia.png) | ![Financeiro](assets/screens/financeiro.png) |

| Vitrine online da loja |
|---|
| ![Vitrine](assets/screens/loja-publica.png) |

---

## Módulos

- **PDV**: leitura por câmera ou código de barras, múltiplas formas de pagamento (Pix, cartão, dinheiro com troco, ficha/fiado), desconto em valor ou percentual, divisão de conta calculada em centavos inteiros, venda mesmo com estoque zerado (com aviso) e cobrança por link.
- **Estoque**: lotes com validade, produtos com grade/variações (tamanho, cor, numeração), carregamento sob demanda em 3 níveis (Setor, Marca, Produto paginado) e busca rápida por nome, SKU ou código de barras.
- **Controle de validades**: lotes ativos ordenados do mais próximo de vencer ao mais distante.
- **Financeiro**: faturamento, descontos concedidos, ticket médio, taxas de cartão, devedores, extratos de caixa, gráficos e relatório em PDF.
- **Fiado**: fichas de clientes devedores, abatimento e cobrança com link no WhatsApp.
- **Equipe**: acessos individuais por QR Code com permissões por módulo, sem exigir conta Google do funcionário.
- **Site próprio**: vitrine pública por loja com promoções VIP, entrega local e trava de estoque.
- **Planos e assinatura**: integração com Asaas (assinaturas, split e webhooks).
- **Notificações**: push por módulo e por perfil via OneSignal.
- **Bento (IA)**: ver abaixo.

---

## IA em produção: o Bento

A regra é **code first**: o que código determinístico resolve, não gasta IA.

- **Código**: XML de NF-e, CSV, JSON e SQL são interpretados no backend.
- **IA**: foto de produto, PDF escaneado, classificação de marca e setor, conversa em linguagem natural e consultoria financeira sobre os números da loja.
- **Segurança operacional**: toda alteração proposta aparece em um card e só é gravada após confirmação do operador.
- **Resiliência**: tarefas em segundo plano com histórico salvo, botão de interromper, retentativas e fallback entre modelos Gemini.

---

## Arquitetura (visão geral)

```mermaid
flowchart LR
  A[PWA React 19 + Vite] -->|Supabase Auth + RLS| B[(PostgreSQL)]
  A -->|RPCs transacionais idempotentes| B
  A -->|Bearer token| C[Rotas serverless Vercel]
  C --> B
  C --> D[Gemini com fallback de modelos]
  C --> E[Asaas: assinaturas, split, webhooks]
  C --> F[OneSignal: push por módulo]
```

Números verificáveis no repositório privado (contagem em 2026-12-18):

| Item | Quantidade |
|---|---|
| Telas (`src/pages`) | 27 |
| Componentes (`src/components`) | 31 |
| Rotas serverless (`api/`) | 12 |
| Tabelas PostgreSQL | 37 |
| Funções RPC | 43 |
| Políticas RLS | 84 |
| Migrations | 21 |

Detalhes em [docs/arquitetura-e-ia.md](docs/arquitetura-e-ia.md).

## Stack

React 19, Vite, Tailwind CSS 4, React Router, Framer Motion, Supabase (Auth, PostgreSQL, Storage, RLS), funções serverless na Vercel, Google Gemini, Asaas, OneSignal, PWA.

---

## Material de divulgação

O carrossel e o texto do lançamento no LinkedIn estão em [`assets/linkedin`](assets/linkedin) e [`linkedin/post-linkedin.md`](linkedin/post-linkedin.md).

## Licença e uso

Material de apresentação. O código-fonte do produto é proprietário e não está incluído.
