---
name: chrome-google-ads-operacao
description: Como operar o Google Ads da Bianca via Claude in Chrome — qual navegador escolher e peculiaridades da interface
metadata:
  node_type: memory
  type: reference
  originSessionId: c58eed09-c451-4150-9534-d46606c77a10
  modified: 2026-11-10T12:15:08.701Z
---

- Há 2 Chromes conectados à extensão: **Windows ("Browser 1") = o do usuário, com a conta da Bianca** — usar `select_browser` nele. O macOS é de outra pessoa (conta bruhdias09, contas BD MARKETING/Aesthetical Concept): não operar lá.
- URL direta: https://ads.google.com/aw/campaigns?ocid=8657597948&__c=9450797852&authuser=0
- O menu simplificado esconde "Palavras-chave"; /aw/keywords sem campaignId às vezes redireciona p/ visão geral. Funciona: /aw/keywords?campaignId=24443716299&... e /aw/locations. Tabelas: ler linhas com `.particle-table-row` (paginação de 10).
- Página de configurações da campanha (/aw/settings/campaign/search?campaignId=...) carrega seções sob demanda: rolar até elas e esperar.
- O aviso "Turn off ad blockers" fica no DOM mesmo com bloqueador desligado; usuário desativou 2 adblocks em 2026-11-09.
- Edições em rascunho só salvam clicando "Avançar"; Ctrl+A em campo vazio digita "a" (usar Home+Delete).
- Ferramentas do Chrome só carregam se o Claude for aberto com `claude --continue --chrome` (ou /chrome "Enabled by default"); /chrome no meio da sessão não basta.
- Negativas: /aw/keywords/negative?campaignId=... → "+ Palavras-chave negativas" → textarea uma por linha → Salvar.
- Não consigo abrir páginas chrome:// (ex.: chrome://extensions) — o usuário faz.
