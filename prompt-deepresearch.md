# Prompt — Deep Research: automação com IA para licitações públicas (B2G)

> Cole o bloco abaixo em uma ferramenta de deep research (ChatGPT Deep Research,
> Gemini Deep Research, Claude com busca, Perplexity etc.). O objetivo é gerar
> um relatório de P&D que depois vira documentação/aplicação neste repo.

---

## Papel

Você é pesquisador sênior de transformação digital no setor público brasileiro,
com experiência em licitações (Lei nº 14.133/2021), contratação de tecnologia,
arquitetura de soluções com IA e governança de dados. Produza uma **pesquisa
aplicada (P&D)** sobre como uma empresa privada de serviços/operações técnicas
pode usar IA, automação e integrações para participar e operar contratos
públicos (B2G) com mais eficiência e conformidade.

## Escopo

Empresa prestadora de serviços (operações técnicas, manutenção, facilities,
construção civil ou logística portuária) que quer:

1. Monitorar oportunidades compatíveis com seu portfólio (editais, atas,
   credenciamentos, dispensas, inexigibilidades) e decidir **go/no-go**.
2. Analisar editais e anexos rapidamente, extraindo requisitos, prazos, riscos
   e obrigações.
3. Organizar a documentação de habilitação e a proposta com checklist auditável.
4. Operar contratos públicos após a homologação (prazos, reajustes, medições,
   fiscalização, sanções, prestação de contas).

**Fora do escopo:** dar parecer jurídico definitivo, burlar regras, automatizar
decisão administrativa discricionária, inflar preços ou usar dados restritos.
Toda decisão final é **humana** (HITL).

## Perguntas de pesquisa obrigatórias

Responda cada uma com **fato + fonte + nível de confiança (alto/médio/baixo)**:

### 1. Marco legal e operacional

- Qual o fluxo end-to-end de uma contratação pública sob a Lei 14.133/2021
  (planejamento, edital, propostas, habilitação, julgamento, recursos,
  homologação, contrato, execução, pagamento)?
- Quais sistemas oficiais e portais um fornecedor precisa acompanhar? Cite
  PNCP, Comprasnet/Compras.gov.br, portais estaduais/municipais, bolsas de
  licitação, entre outros, com URLs oficiais.
- Quais documentos e certificações são mais frequentemente exigidos na
  habilitação (CNDs, FGTS, trabalhista, técnicos, catálogo eletrônico etc.)?
- Quais são as principais obrigações do contratado durante a execução
  (fiscalização, medição, atrasos, sanções, garantia, prestação de contas)?

### 2. Oportunidades de automação com IA

Para cada oportunidade, descreva: problema atual → solução com IA/automação →
dados de entrada → saída → risco → esforço → ganho esperado (horas/dia,
redução de erro, retrabalho):

- Monitoramento e triagem de editais (coleta, deduplicação, classificação por
  CNAE/setor, palavra-chave, valor, prazo, região).
- Leitura e sumarização de edital com citações (RAG sobre PDF/anexos).
- Extração estruturada de requisitos, prazos, penalidades e critérios de
  julgamento (JSON validado + revisão humana).
- Checklist de go/no-go e de habilitação (matriz de evidências).
- Análise de viabilidade/preço e comparação com editais anteriores.
- Redação assistida de propostas/planilhas e revisão de coerência.
- Gestão de contratos: calendário de obrigações, reajuste, medições, relatórios.
- Triagem de comunicações/impugnações e aprimoramento contínuo com feedback.

### 3. Arquitetura técnica recomendada

- Proponha uma arquitetura mínima escalável e **soberana/local-first** quando
  possível: ingestão (portal/API/CSV/PDF), OCR, indexação (RAG), agentes com
  tool-calling, schema validado (Pydantic), HITL, logging/auditoria e
  versionamento.
- Quais APIs e fontes públicas são utilizáveis com termos de uso adequados?
  Cite as limitações de scraping e CAPTCHA.
- Como garantir rastreabilidade de cada afirmação da IA até a página/artigo da
  fonte?
- Como desenhar trilha de auditoria para LGPD (dados pessoais de responsáveis,
  propostas, documentos) e retenção?
- O que **não** deve ser automatizado sem revisão humana e por quê?

### 4. Riscos, segurança e governança

- Riscos jurídicos, reputacionais e de dados (alucinação, vazamento, decisão
  de proposta baseada em regra revogada).
- Papel de LGPD, segurança da informação, controle de acesso RBAC, logs e
  backups.
- Vacâncias e obrigações para segregar informação pública de informação
  sensível da empresa.

### 5. Mercado e ferramentas (com fontes)

- Principais ferramentas de mercado para monitoramento de licitações e
  automação no Brasil (nacionais e internacionais), com o que realmente fazem
  e faixa de custo quando pública.
- O que é viável construir internamente (open-source) versus comprar.
- Perfis de contratos públicos comuns em serviços/operações técnicas e quais
  indicadores de produtividade/redução de retrabalho medir.

## Formato de saída obrigatório

1. **Sumário executivo** (≤ 1 página, sem jargão).
2. **Mapa do processo licitatório** (tabela: etapa · atores · documentos/sistemas · dor · automação possível · risco · ganho).
3. **Catálogo de oportunidades** (tabela priorizada: ID · oportunidade · tipo de IA/automação · dados de entrada · saída · esforço S/M/G · risco · métrica de sucesso).
4. **Arquitetura proposta** (diagrama textual/mermaid + descrição de componentes).
5. **Matriz de rastreabilidade legal** (regra/artigo → fonte oficial → como a solução lida → quem revisa).
6. **Riscos e mitigação** (LGPD, segurança, alucinação, termos de uso, dependência de portal).
7. **MVP sugerido** (escopo mínimo em 4–6 semanas, com backlog e critérios de aceite).
8. **Glossário** (termos de licitação).
9. **Referências** (links oficiais, normas, artigos, ferramentas; listar data de acesso).

## Regras de evidência (obrigatórias)

- **Nunca inventar** lei, artigo, portal, custo ou case. Se não houver fonte, escreva "não confirmado".
- Toda afirmação legal deve citar **lei/artigo** e **URL oficial**.
- Separe explicitamente **fato**, **inferência** e **hipótese**.
- Priorize fontes oficiais (gov.br, PNCP, TCU, CGU, Compras.gov.br, Diário Oficial, legislativo) e documentação oficial de ferramentas.
- Preços/ferramentas: só incluir se houver página pública; caso contrário, declarar "não confirmado".
- Use português do Brasil, tom técnico e direto; sem marketing.

## Pergunta final

Ao final, liste **as 10 perguntas mais importantes que um gestor de IP&D ainda
deveria validar com o jurídico, com o comercial e com um órgão público antes de
construir o MVP**, ordenadas por risco.
