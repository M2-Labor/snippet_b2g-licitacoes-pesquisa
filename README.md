# b2g-licitacoes-pesquisa

![Banner](assets/banner.svg)

[![Docs CI](https://github.com/M2-Labor/snippet_b2g-licitacoes-pesquisa/actions/workflows/ci.yml/badge.svg)](https://github.com/M2-Labor/snippet_b2g-licitacoes-pesquisa/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE) ![Docs](https://img.shields.io/badge/docs-markdown-important) ![P&D](https://img.shields.io/badge/P%26D-em%20andamento-orange)

Pesquisa & Desenvolvimento sobre **automação com IA para licitações públicas
(B2G)**: mapa do processo (Lei 14.133/2021), catálogo de oportunidades de
automação, arquitetura proposta com RAG/agentes/HITL, riscos e MVP sugerido.

> **Honestidade:** este repositório é um **estudo/P&D**, não vivência
> profissional em licitações. Nenhum resultado deve ser tratado como parecer
> jurídico; decisões exigem revisão humana.

## Em 30 segundos

- **Problema:** B2G/licitações exige ler editais longos, cumprir prazos e documentar decisões com rastreabilidade.
- **Decisão:** estruturar a investigação como P&D: fluxo da Lei 14.133/2021, oportunidades de IA/automação, arquitetura com RAG/agentes/HITL, riscos e MVP.
- **Prova:** `prompt-deepresearch.md` pronto para gerar o relatório com fontes oficiais; escopo e entregáveis documentados.
- **Limitação:** pesquisa ainda não executada; estudo/P&D — não é vivência nem parecer jurídico.

## Como usar

1. Abra [`prompt-deepresearch.md`](prompt-deepresearch.md).
2. Copie o bloco e rode em uma ferramenta de deep research (ChatGPT, Gemini,
   Claude, Perplexity).
3. Salve o relatório gerado em `docs/relatorio.md` e preencha os gaps com
   fontes oficiais; este repo versiona o resultado.

## Entregáveis previstos

- [ ] `docs/relatorio.md` — pesquisa gerada e revisada
- [ ] `docs/matriz-oportunidades.md` — catálogo priorizado (esforço × risco × ganho)
- [ ] `docs/arquitetura.md` — arquitetura do MVP (ingestão → RAG → HITL → auditoria)
- [ ] `docs/backlog-mvp.md` — MVP de 4–6 semanas com critérios de aceite

## Escopo

- Monitoramento e triagem de editais (PNCP, Compras.gov.br, portais estaduais/municipais)
- Extração estruturada de requisitos e prazos de edital com citações
- Checklist de habilitação e go/no-go
- Gestão de obrigações contratuais e indicadores de rework

## Fora do escopo

- Dar parecer jurídico definitivo
- Automatizar decisão administrativa discricionária sem HITL
- Usar dados restritos ou burlar regras de portal

## Limitações

- Pesquisa em andamento; documentos acima ainda não gerados.
- Sem experiência prática anterior em contratos públicos/B2G — declarar como
  estudo/P&D em currículo, nunca como vivência.
