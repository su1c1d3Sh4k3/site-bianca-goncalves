---
name: project-site-bianca
description: "Site da psicóloga Bianca Gonçalves (CRP 04/55402), reformulado em nov/2026 como landing page para Google Ads; conversão = clique no WhatsApp"
metadata:
  node_type: memory
  type: project
  originSessionId: c58eed09-c451-4150-9534-d46606c77a10
  modified: 2026-11-10T11:49:13.931Z
---

Landing page single-file (HTML/CSS/JS puro) da psicóloga Bianca Gonçalves, terapia 100% online para mulheres 20–40 (TCC + Terapia do Esquema). Reformulada em 2026-11-09 para tráfego pago do Google Ads; o usuário quer acompanhamento "de ponta a ponta" com foco em conversão.

- Domínio: psibiancagoncalves.com.br. Deploy: Easypanel builda do GitHub su1c1d3Sh4k3/site-bianca-goncalves, branch master (Dockerfile node:20-alpine → server/server.js).
- Versão antiga preservada em `versao-antiga/` (noindex) e tag git `v1-site-antigo`.
- Estratégia completa de Ads + aprendizados em `ESTRATEGIA-GOOGLE-ADS.md`.
- Design: estilo Apple minimalista, fontes Fraunces + Inter (self-hosted em assets/fonts), terracota #A24F31 para CTAs, fundo #FBF8F4.
- `?tema=` (ansiedade, relacionamentos, dependencia, autoestima, limites, esquema, online) troca o H1 para casar com o grupo de anúncios.
- `window.SITE_CONFIG`: adsId AW-18565054671, adsConversion eOpYCOT5_7QdEM-BwZRF, whatsapp 5537999637595, ga4Id vazio.

**Restrições éticas (CFP), seguir sempre:** sem preço, sem "Dra.", sem promessas no imperativo, nome + CRP visíveis, e-Psi extinto (Res. CFP 09/2024). Google Ads: saúde mental é categoria sensível (sem remarketing/personalização).

**Exceção decidida pelo usuário (2026-11-09):** avaliações do Google (3 pacientes) exibidas em seção #avaliacoes com visual de card do Google, após alerta sobre a NT CFP 1/2022; não reverter sem pedido. Não inventar nota média/contagem.

**Painel /painel:** servidor Node sem dependências (server/server.js); login via env PAINEL_EMAIL/PAINEL_SENHA (já configurados no Easypanel e funcionando); dados vêm do script do Google Ads (server/google-ads-script.js; versão com token real em server/google-ads-script.local.js, gitignored) via POST /api/ads-ingest com header X-Token = INGEST_TOKEN; grava /app/data/ads.json; sem banco (usuário recusou). Segredos em .env.painel.local (gitignored). Painel mostra seção "Suas campanhas" com status por primaryStatus (commit 265513f).

Campanhas e próximos passos: ver [[google-ads-campanhas-bianca]]. Operação do navegador: ver [[chrome-google-ads-operacao]].

**Why:** site precisa converter tráfego pago respeitando o Código de Ética do psicólogo.
**How to apply:** toda alteração de copy/design deve servir à conversão para WhatsApp e passar no filtro ético acima.
