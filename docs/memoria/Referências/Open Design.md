---
tipo: referencia
tags:
  - referencia
  - open-design
  - site
  - design
  - skills
status: aberto
atualizado: 2026-12-16
fontes:
  - "registro-25-11-2026 (Decisões do Yan: usar as skills do open-design; Skills do open-design para refinar o site; Onde está cada coisa: rodadas paradas na pausa)"
  - "docs/skills/brand-extract.SKILL.md e docs/skills/frontend-design.SKILL.md (cópias das duas skills já usadas)"
  - "workflows/wf_2c3ec68f-a5e-journal.jsonl (rodada de revisão do site, parada)"
  - "skill metodo-lokal: SKILL.md (orçamento de uso; ciclo de cada entrega) e references/tela-e-identidade.md, seção 3"
  - "orientação repassada na sessão de 16/12/2026 que escreveu esta nota, fora dos arquivos de trabalho: refinamento pausado (a confirmar)"
---

# Open Design

O open-design (github.com/nexu-io/open-design) é um conjunto de skills de design, isto é, de instruções prontas que a IA segue para desenhar telas. Em 25/11/2026 o Yan decidiu: "Para refinar o site, usar as skills do open-design". Duas já tinham sido usadas, a brand-extract e a frontend-design, e o registro do mesmo dia recomendou mais quatro, numa ordem, sempre dentro da referência visual da igreja. Em 16/12/2026 o refinamento está pausado: só volta se o Yan pedir, porque ele quer manter o site simples (a confirmar: a orientação não está escrita em nenhum arquivo do repositório). Por isso esta nota está como aberta.

## A decisão (25/11/2026)

- "Para refinar o site, usar as skills do open-design (github.com/nexu-io/open-design)." (registro, "Decisões do Yan")
- "Já usadas: brand-extract e frontend-design." (registro, "Skills do open-design para refinar o site")
- **O limite:** "a referência visual da igreja manda, e nenhum conteúdo é inventado." (registro, a mesma seção, "em todas as etapas"). Ver [[Identidade visual]].

## As duas skills já usadas

As cópias estão em `docs/skills/`. Em português, o que cada uma diz:
- **brand-extract:** monta um "Brand Kit" (cores, fontes, logo e tom de voz) a partir de um site, medindo a página de verdade em vez de adivinhar. O arquivo avisa contra o visual genérico de IA: "Inter, an indigo accent, a purple gradient" (a fonte Inter, um tom de anil e um degradê roxo), e pede que cada valor venha de algo medido.
- **frontend-design:** desenha e constrói telas com uma direção visual clara ("a clear design point of view"). Ela é "Adapted from Anthropic's official `frontend-design` skill for OpenDesign". Duas regras dela batem com as do projeto: usar os tokens de design que o projeto já tem como a fonte da verdade, e usar conteúdo honesto, marcando como exemplo ou pendente o dado que não se conhece, "instead of inventing claims".
- As fontes não dizem em qual trabalho cada uma foi usada.

## A ordem recomendada para o refinamento (proposta, a confirmar)

Do registro de 25/11/2026:
1. **plan-design-review:** "dá uma nota de 0 a 10 para cada dimensão do design e aponta o que parece genérico. É a linha de base."
2. **redesign-skill e impeccable-design-polish:** "levam o site ao nível premium sem quebrar o que funciona (auditar, criticar, polir, animar e deixar robusto)."
3. **web-design-guidelines** ("diretrizes de interface da Vercel"): "conferem telas, tipografia, cor, movimento e acessibilidade."
4. **emil-design-eng:** "cuida dos detalhes de toque e animação."

Essas quatro não estão copiadas no repositório; só as duas já usadas estão.

## A situação hoje: pausado

- **Pausado em 16/12/2026:** o refinamento só volta se o Yan pedir; ele quer manter o site simples. Esta orientação foi repassada na sessão que escreveu esta nota e não está escrita nos arquivos de trabalho (a confirmar com o Yan).
- **A rodada de revisão do site** parou na pausa de 25/11/2026. O registro lista, entre "os resultados parciais das rodadas paradas na pausa", a "revisão do site". O diário dela (`wf_2c3ec68f-a5e-journal.jsonl`) só mostra duas etapas começadas, "revisar: telas" e "revisar: identidade", sem nenhum resultado.
- **O que isso conversa com o método do Yan:**
  - "Workflow ou vários agentes só se ele pedir, porque o limite semanal é dividido com outras tarefas." (SKILL.md, "Orçamento de uso")
  - "Em tela que o cliente já usa, mude só o que foi nomeado." (tela-e-identidade.md, seção 3)
  - "Mudança visual passa por prévia (um Artifact com dados de exemplo), publicada e aprovada antes do código." (SKILL.md, "O ciclo de cada entrega")

## O que as fontes não dizem

- Em quais telas a brand-extract e a frontend-design foram usadas.
- Se alguma das quatro skills recomendadas chegou a ser testada.
- O que exatamente o Yan quer dizer com "manter simples": o que fica e o que sai do site.
- Se, voltando o refinamento, a ordem recomendada continua valendo.

Essas perguntas também estão em [[Perguntas abertas]].

## Ligações

- [[Identidade visual]]: a referência que manda em todo o visual.
- [[Site Boas Novas]] e [[Protótipo]]: o site que seria refinado.
- [[Site atual]]: o site de hoje, de onde vieram os textos.
- [[Método de trabalho]]: prévia antes do código e mudar só o que foi pedido.
- [[Decisões]] e [[Perguntas abertas]].

## Fontes

- `docs/_trabalho/registro-25-11-2026.md`: "Decisões do Yan (25/11/2026)" (usar as skills do open-design); "Skills do open-design para refinar o site (recomendação)" (as já usadas, a ordem e o limite); "Onde está cada coisa" (`workflows/`, rodadas paradas na pausa, "revisão do site").
- `docs/skills/brand-extract.SKILL.md`: descrição, "The trap to avoid".
- `docs/skills/frontend-design.SKILL.md`: descrição, aviso de adaptação e "Workflow", passos 1 e 3.
- `docs/_trabalho/workflows/wf_2c3ec68f-a5e-journal.jsonl`: etapas "revisar: telas" e "revisar: identidade", sem resultado.
- `.claude/skills/metodo-lokal/SKILL.md`: "Orçamento de uso" e "O ciclo de cada entrega", passo 3.
- `.claude/skills/metodo-lokal/references/tela-e-identidade.md`: seção 3, "Mudar só o que foi pedido".
- Orientação repassada na sessão de 16/12/2026 que escreveu esta nota, sem registro nos arquivos de trabalho: o refinamento está pausado e só volta se o Yan pedir (a confirmar).
- Lista geral das fontes: [[Fontes]].
