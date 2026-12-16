---
tipo: projeto
tags:
  - projeto
  - metodo
  - metodo-lokal
  - replit
  - git
  - prototipo
  - codigo
status: confirmado
atualizado: 2026-12-16
fontes:
  - "skill metodo-lokal (.claude/skills/metodo-lokal/SKILL.md)"
  - "references da skill: dia-zero, ciclo-de-entrega, tela-e-identidade, licoes, regras-tecnicas"
  - "contexto-da-conversa (quem e o quê; regras de trabalho)"
  - "registro-25-11-2026 (Decisões do Yan; onde está cada coisa; skills do open-design)"
  - "SPEC.md, .replit e package.json (raiz do repositório)"
  - "git log --oneline --all e mensagens dos commits, conferidos em 16/12/2026"
  - "protótipo, versão 5 com os ajustes de 16/12/2026: ordem de construção"
  - "consulta ao artefato publicado em 16/12/2026"
---

# Método de trabalho

O projeto segue o método do Yan, guardado na skill metodo-lokal: "O jeito de construir sistema do Yan, tirado de meses fazendo a VAI DE LOKAL (app em produção, com cliente, parceiro e dinheiro de verdade) com o Claude Code". A ideia é simples. O dono decide vendo uma prévia antes do código. A IA constrói, confere e faz o commit. Só o dono publica o app e mexe no banco. O app vai rodar no Replit, e na nuvem cada trabalho vai numa branch com pull request. Hoje o projeto está parado de propósito na fase de prévia: em 25/11/2026 o Yan decidiu "Ainda não construir nada". O código começado antes disso (Express, React e Drizzle) ficou no repositório como trabalho em andamento, desenhado só para as escalas e anterior às decisões de 25/11/2026.

## A skill metodo-lokal

- **Onde está:** `.claude/skills/metodo-lokal/SKILL.md`, com 8 arquivos em `references/` e 6 modelos em `assets/`.
- **Desde quando vale:** entrou no repositório em 25/11/2026 (commit 5e4c61e), com a frase "Vale para todas as sessões deste repositório a partir de agora." O contexto da conversa repete: o app vai ser construído "seguindo a skill metodo-lokal".
- **A ideia central:** "Sistema em produção não é um teste que falha: é dinheiro errado no bolso de alguém ou prova que some quando o cliente reclama." O método existe para três coisas:
  1. "O dono decide, enxergando antes."
  2. "Nada quebra em silêncio."
  3. "O conhecimento não mora na cabeça de ninguém."
- **Cada regra vem com o porquê:** "Tudo aqui saiu de uma decisão do Yan ou de um erro que custou caro."

**Os arquivos de referência** (tabela "Onde está cada assunto" da skill):

| Quando | Arquivo |
|---|---|
| Projeto novo, ou sem `CLAUDE.md` | `references/dia-zero.md` |
| Cada entrega: plano, prévia, checagem, commit, fechamento | `references/ciclo-de-entrega.md` |
| Banco, dinheiro, rotas, cache, celular, testes | `references/regras-tecnicas.md` |
| Qualquer tela, landing ou painel | `references/tela-e-identidade.md` |
| Copy, mensagem, landing, post, roteiro | `references/texto-e-copy.md` |
| Assistente de IA | `references/assistente-de-ia.md` |
| WhatsApp, e-mail, régua de mensagens, CRM | `references/mensagens-e-whatsapp.md` |
| Área sensível, ou algo "óbvio demais" | `references/licoes.md` |

Os modelos em `assets/`: `CLAUDE.md.modelo`, `MENTALIDADE.md.modelo`, `verificar.sh.modelo`, `settings.json.modelo`, `post-merge.sh.modelo` e `banco-optional-exigido.ts.modelo`.

## As regras deste projeto

O contexto da conversa resume as regras de trabalho em cinco itens (aqui, o terceiro foi separado em dois):

1. **"Português claro, sem jargão. Nunca inventar dado. Opinião honesta."** A skill explica: "responda no idioma do negócio ('o cliente vai ver X', não 'o endpoint retorna Y')"; "Número sem fonte não entra em tela, copy, prévia nem roteiro de teste"; e "Quando ele estiver errado, discorde e explique o porquê."
2. **"A IA não publica o app nem mexe no banco. Quem roda o `db:push` é o dono."** O porquê, na skill: "Publicar é decisão de negócio. Comando no banco pode apagar dado sem volta".
3. **"Prévia visual aprovada antes de qualquer código."** Na skill: "A prévia aprovada é a especificação".
4. **"Um commit por entrega. No ambiente de nuvem, o trabalho vai numa branch com pull request."**
5. **"Nada de emoji no que o cliente vê."** O porquê: "É o único elemento que a marca não controla: cada aparelho desenha o seu." Emoji "fica só em texto que vira MENSAGEM (WhatsApp de compartilhar, frases prontas)". A referência visual aceita um coração verde por mensagem; essa discordância está em [[Identidade visual]].
6. **"Toda entrega termina com a lista do que mudou e um roteiro de teste numerado."**

**Como falar com o Yan** (skill):
- "Ele acompanha pelo celular (Remote Control). A mensagem final de cada resposta precisa se sustentar sozinha." Decisão para ele termina "com a pergunta e as opções escritas".
- "Antes de construir em cima de API, serviço ou ferramenta de fora, pergunte numa linha se ele já testou."
- "Arquivo entregue vem com caminho clicável".
- **Orçamento de uso:** "Workflow ou vários agentes só se ele pedir, porque o limite semanal é dividido com outras tarefas." Em 25/11/2026 o trabalho foi "Pausado a pedido do Yan para não passar do limite de uso" (commit 6ca5779).

## Quem faz o quê

| A IA | O dono |
|---|---|
| "Escreve o código, roda a checagem, faz commit e push na `main`" | "Faz Pull no Replit (ou onde estiver hospedado)" |
| "Escreve o comando de banco e entrega para ele rodar" | "Roda `db:push` quando a entrega pedir" |
| "Diz o nome e o uso de cada variável nova" | "Cadastra nos Secrets" |
| "Monta a prévia e o roteiro de teste" | "Aprova, testa no app e clica em Republish" |

(Tabela da skill.) Na nuvem, a primeira linha muda: "o trabalho vai num branch com pull request, e o dono revisa e faz o merge antes do Pull e do Republish."

## O ciclo de cada entrega

Resumo da skill (detalhes em `references/ciclo-de-entrega.md`):

0. **`git status` antes de tudo.** "Mudança que não é sua (outra sessão, outra ferramenta)? Pare e avise".
1. **Entender o pedido e mudar só o que foi nomeado.**
2. **Mais de 3 arquivos: plano no começo da resposta.** Esperar o OK quando o plano encostar em banco, dinheiro, prova ou rota que já existe.
3. **Mudança visual passa por prévia** (um Artifact com dados de exemplo), aprovada antes do código. "Dados de exemplo realistas, nenhuma pessoa de verdade."
4. **Construir** com comentário que explica o porquê e testes que travam a decisão.
5. **Checar:** `bash verificar.sh` (tipos, testes e build). "Com qualquer falha, não faça commit. Nunca altere o `verificar.sh` para passar."
6. **Commit e push:** um commit por entrega, só os seus arquivos, mensagem por stdin; "o que já subiu nunca se reescreve".
7. **Fechar a entrega:** cada arquivo tocado, se precisa de `db:push`, o commit a reverter, o que não foi verificado e o roteiro de teste numerado, que começa com "No Replit, faça o Pull e o Republish".
8. **Atualizar a MENTALIDADE** quando houver decisão nova ou lição.

## A prévia: o protótipo

- **A fase 1 do projeto:** "só o protótipo visual clicável, sem nada conectado ('o fundamento da casa'), em um link para mostrar à liderança", no padrão "nível Instagram, Google, iFood", sempre dentro da referência visual da igreja (contexto da conversa).
- **Onde está:** o link publicado (https://claude.ai/artifact/DnQbJ9Lq4iPqTjoezaQFvs) e a versão local `docs/_trabalho/prototipo/prototipo-boasnovas.html`. O registro de 25/11/2026 chama o link de "versão 2, já com o site"; o commit 6ca5779 guarda "a versão 4 do protótipo, com a fase 1 das escalas do Staff"; e o commit 7b32031, de 16/12/2026, a versão 5, "Para apresentar à liderança sem precisar explicar o jeito de usar". A versão 5, com dois ajustes do mesmo dia (commits ea9ff7f e 90cec68), foi publicada no mesmo link, aberto a qualquer pessoa que o tenha. Ver [[Protótipo]].
- **O plano de construção, dentro do próprio protótipo** (proposta, a confirmar): "Primeiro o fundamento: esta prévia clicável, sem nada conectado. Depois, cada fase é uma entrega pequena e completa, construída, testada e publicada antes da próxima. A prévia aprovada de cada tela é a especificação."

| Fase do plano | O que traz | "A liderança decide antes" |
|---|---|---|
| Fundamento visual | "todas as telas clicáveis, sem nada conectado" | "Aprovar as telas e a ordem das fases." |
| Base | "Conta única com e-mail e WhatsApp, moderador e funções, identidade visual em tudo." | "Quem são os moderadores e as primeiras funções." |
| Escalas | "Minha escala, montar a escala, lembrar pendentes, importar a lista do WhatsApp. Começa pelo altar." | "Quantas pessoas por culto em cada ministério." |
| Kids | "Família, check-in, etiquetas impressas, código de retirada, balcão e registro de entrega." | "Salas, faixas de idade e o modelo da impressora de etiqueta." |
| Home churches | "Mapa, pedido com aprovação do líder, check-in direto depois de 3 visitas seguidas, anfitriões e números para a moderação." | "A ferramenta de mapa (a mesma da Vai de Lokal?)." |
| Agenda, palavras e eventos pagos | "Cultos, cursos, pregações e inscrição paga por Pix, com ingresso no app." | "Quem recebe o Pix e de onde vêm os vídeos." |
| Pedidos de oração | "Pedido com ou sem nome, fila da intercessão, 'orei' e testemunhos." | "Quem faz parte da intercessão." |
| Unidades, contribua e o resto do app atual | "Unidades no mapa, Pix da igreja, trilhas, leituras, bíblia, BN Culture e o que mais existe hoje." | "Quando o app novo substitui o atual." |

Até a versão 4, a fase de home churches falava em "2 visitas"; a versão 5 passou para "3 visitas seguidas", a decisão de 25/11/2026, e o ajuste do mesmo dia (commit ea9ff7f) levou a regra a todas as telas de home church. Ver [[Decisões]].

## Identidade antes da primeira tela

- A skill pede: "Identidade antes da primeira tela. Cores (claro e escuro), fonte, logo e tom de voz vão numa prévia, e o dono aprova."
- Aqui, a identidade vem da referência visual oficial, `docs/marca/referencia-visual-boas-novas.html`, que o `SPEC.md` chama de "Fonte da verdade" do desenho (medida no Instagram da igreja em 23/11/2026). Ver [[Identidade visual]].
- As skills de design já usadas estão em `docs/skills/`: brand-extract e frontend-design (registro de 25/11/2026: "Já usadas: brand-extract e frontend-design").
- Para refinar o site, o Yan decidiu usar as skills do open-design. A recomendação do registro põe um limite em todas as etapas: "a referência visual da igreja manda, e nenhum conteúdo é inventado." Ver [[Open Design]] e [[Site Boas Novas]].

## Onde o app vai rodar: Replit

- **A decisão:** "O app vai ser construído no Replit" (contexto da conversa).
- **Como funciona, pela skill:** a IA faz push no GitHub; o dono faz Pull e Republish no Replit, liga o Postgres, cadastra os Secrets ("nome e uso de cada um, nunca o valor") e roda `npm run db:push` quando a entrega pedir. "A hospedagem cria commits vazios de 'Published your App' na `main`".
- **O que já está configurado** (arquivo `.replit`):
  - módulos Node.js 22, web e PostgreSQL 16;
  - o botão "Iniciar" roda `npm run dev` na porta 5000 (a 80 por fora);
  - a publicação usa "autoscale", com `npm run build` e `npm run start`.
- **Segredos:** "Não abra nem imprima arquivo de ambiente, chave ou certificado. Variável nova: diga o nome e o uso, e o dono cadastra." (skill)

## O repositório e as branches

- **Repositório:** lokal220/boasnovas, privado (contexto da conversa).
- **Na nuvem:** "a sessão trabalha numa cópia do repositório. Siga o jeito dela: o trabalho vai num branch com pull request, e o dono revisa e faz o merge antes do Pull e do Republish." (skill)
- **As regras do commit** (skill):
  - "Um commit por entrega", com mensagem em português que diz o que mudou e por quê;
  - "Só os seus arquivos: `git add <seus arquivos>` e depois `git commit -F - -- <seus arquivos>`";
  - "A mensagem do commit vai por stdin (`-F -`)";
  - "O que já subiu nunca se reescreve: nada de `--force` e nada de emendar commit publicado."
- **Como estava em 16/12/2026** (`git log --oneline --all`, depois de buscar o GitHub):
  - `main` (igual a `origin/main`): 5 commits, do primeiro desenho do código até a entrada da skill;
  - `wip/escalas-agentes` (no GitHub): o código parcial dos agentes, num commit à parte (1826257, ver abaixo);
  - `wip/salvamento-25-11` (no GitHub): um ponto de salvamento que para no commit do contexto da conversa (6f79ee4);
  - `memoria/cofre` (no GitHub): os mesmos 5 e mais 10, com o registro, o contexto, a proposta do Staff, as notas da memória e o protótipo versão 4;
  - a branch desta sessão de 16/12/2026 (também no GitHub) tem, além desses, os commits do dia: a versão 5 do protótipo (7b32031), dois ajustes nela (ea9ff7f e 90cec68, que também trazem notas) e mais notas da memória (b65a4ed, ad61781 e b0536cb);
  - uma consulta à API do GitHub em 16/12/2026 não mostrou nenhum pull request no repositório.

## O estado do código

**Os commits do código e do método, todos de 25/11/2026:**

| Commit | Mensagem | O que é |
|---|---|---|
| aa60890 | "Estrutura inicial: Express + Vite + React + Drizzle (Postgres/PGlite), contrato da API e SPEC" | o esqueleto, o `SPEC.md`, o schema e a primeira migração |
| 0aae98f | "Cliente: rotas, cliente HTTP e telas provisórias" | telas que só dizem "Em construção" |
| fe54cbb | "WIP: construção em andamento (schema e migração das escalas)" | "Ponto de salvamento automático enquanto os agentes trabalham; ainda não é uma versão utilizável." |
| f718cb6 | "WIP: autenticação, serviços e domínio em construção" | login, sessão, serviços (escalas, trocas, cultos, membros, ministérios) e regras de datas, turnos e cobertura |
| 1826257 | "WIP: código parcial dos agentes (workflow de escalas interrompido)" | só na branch `wip/escalas-agentes`: "Guardado num branch separado para reaproveitar depois, se o plano novo pedir." |
| 5e4c61e | "Adiciona a skill metodo-lokal em .claude/skills" | o método |
| c10c959 a 6ca5779 | 10 commits de documentação | registro, contexto, proposta do Staff, memória e protótipo |

Em 16/12/2026 vieram mais seis commits, até esta conferência, só de documentação e do protótipo (7b32031, b65a4ed, ad61781, b0536cb, ea9ff7f e 90cec68). O código não mudou desde 25/11/2026.

**O `SPEC.md`** ("SPEC — Escalas · Boas Novas Church"):
- "Contrato do projeto para todo mundo que mexe no código (pessoas e agentes)."
- O produto: "Sistema de escalas de voluntários da Boas Novas Church", com a "Primeira escala: homens que servem no altar".
- A arquitetura: Node e TypeScript; cliente em React 19, Vite, wouter e TanStack Query, com "CSS próprio com tokens (sem Tailwind)"; servidor em Express 5; pasta `shared/` com as tabelas (Drizzle), o contrato da API e as regras puras; banco PostgreSQL pelo `DATABASE_URL` e, sem ele, PGlite (Postgres embutido); testes com vitest, verificação de tipos com tsc e testes de ponta a ponta com Playwright.
- A seção 8, "Donos dos arquivos (fase de construção)", divide o código entre seis agentes, de A1 (domínio) a A6 (integração).

**Até onde o código chegou** (conferido em 16/12/2026, sem rodar nada):
- **na `main`:**
  - as rotas da API estão vazias: "implementado pelos módulos de rotas: publico, eu, auth, lider";
  - as telas são "Placeholder: tela em construção";
  - há um teste só, de saúde do servidor (`tests/api/saude.test.ts`);
  - o leitor da lista do WhatsApp, que o `SPEC.md` põe em `shared/dominio/whatsapp/`, não está;
- **na branch `wip/escalas-agentes`** (31 arquivos a mais, só servidor, regras e testes):
  - as rotas (`auth`, `eu`, `lider`, `publico`) e os limites de acesso;
  - importação e exportação da lista do WhatsApp, com o leitor da lista (`shared/dominio/whatsapp/parser.ts`);
  - lembretes, agenda do celular (.ics) e os textos no tom da igreja (`microcopy.ts`);
  - testes das regras (datas, turnos, cobertura, formato, texto, agenda) e da API (login, "minha escala", área pública);
  - as telas continuam provisórias;
- o `SPEC.md` cita regras de um protótipo anterior em `/home/user/escala-altar/SPEC.md`, que não está no repositório.

**Onde o código discorda das decisões.** O `SPEC.md` e o código são de antes de 25/11/2026: voluntário sem senha, por link; o altar como ministério; troca aceita por outro voluntário; e "Fora: ... integração com o App BNC (InChurch)". As decisões de 25/11/2026 valem mais. Ver [[Decisões]], [[Escalas]] e [[Escala do altar]].

**Onde o código se afasta da pilha da skill.** A skill usa testes com `node --test` e `tsx` e "Tailwind só como base"; o `SPEC.md` usa vitest e CSS próprio sem Tailwind. A skill pede: "Troque a pilha só com motivo concreto [...] Diga o motivo numa frase e peça o OK." O `SPEC.md` não registra o motivo. Registrar o motivo, ou voltar à pilha da skill, antes de retomar o código é proposta, a confirmar.

**Onde o código se afasta da regra do banco.** Na skill, "O `db:push` é manual, do dono." No `SPEC.md`, as migrações ficam em `server/db/migracoes`, "aplicadas no boot", e quem muda o schema roda `npm run db:generate` e faz commit da migração; o `package.json` não tem `db:push`. Decidir qual dos dois caminhos vale antes de retomar o código é proposta, a confirmar.

**Os arquivos-base que ainda não existem.** A skill manda ler `references/dia-zero.md` "antes de qualquer código num projeto novo", e o próprio arquivo acrescenta: "ou quando entrar num projeto que ainda não tem `CLAUDE.md`". Em 16/12/2026 o repositório não tem `CLAUDE.md`, `MENTALIDADE-<SISTEMA>.md`, `verificar.sh`, `.claude/settings.json` nem `scripts/post-merge.sh`. Criá-los antes de retomar o código é proposta, a confirmar.

## A entrevista do dia zero, com o que já se sabe (proposta, a confirmar)

A skill começa todo sistema com uma entrevista curta. As respostas que as fontes já dão:

| Pergunta da skill | O que as fontes dizem |
|---|---|
| "O que o sistema faz, para quem" | o app inteiro da igreja e o site; perfis de moderação e conta comum com funções ([[App Boas Novas]], [[Perfis e permissões]]) |
| "Passa dinheiro?" | sim: eventos pagos com Pix e contribua ([[Sub-marcas e eventos]]) |
| "Guarda prova?" | sim: no Kids, "Toda entrega fica registrada [...] e não pode ser apagada" (protótipo; [[Kids no app]]) |
| "Manda mensagem sozinho?" | lembretes de escala e boas-vindas pelo WhatsApp estão em proposta, com consentimento ([[Escalas]], [[Kids]]) |
| "Onde roda e quem publica?" | Replit; o Yan publica |
| "Marca" | a referência visual oficial ([[Identidade visual]]) |
| "Celular ou computador primeiro?" | o `SPEC.md` diz "celular primeiro" |
| "Já testou alguma ferramenta ou API para isso?" | a igreja usa o Voluts, o My Kids e o InChurch ([[Voluts]], [[My Kids]], [[App atual (InChurch)]]) |

Com essas respostas, as regras da skill que mais pesam são as de dinheiro ("Valor sempre em centavos"; "'Pago' é fato, não estimativa"), as de mensagem automática ("só sobe com `NODE_ENV=production`"; "Toda mensagem é reservada no banco antes de sair") e as de dado pessoal ("Dado pessoal fica fora de log, de URL e de foto de tela"), por causa das crianças e dos pedidos de oração. Ver [[Kids]], [[Intercessão]] e [[Escalas]].

## Esta memória

- **O que é:** um cofre tipo Obsidian em `docs/memoria`. O registro de 25/11/2026 se apresenta como "Salvamento de trabalho em andamento, antes da memória completa (cofre tipo Obsidian em `docs/memoria`, ainda não construído)".
- **Como foi feita:** as primeiras notas entraram em 25/11/2026 (commits 9135fef, f7a9473, d33a926 e 6ca5779). No último, o trabalho parou "a pedido do Yan", e a mensagem lista o que faltava: "as notas de ministérios, projeto, referências, a nota de início, a conferência de links e as notas do curso". Em 16/12/2026 o trabalho foi retomado para terminar a memória.
- **O formato de cada nota:**
  - cabeçalho com `tipo`, `tags`, `status` (confirmado, proposta ou aberto), `atualizado` e `fontes`;
  - título igual ao nome do arquivo e um parágrafo de abertura;
  - fatos citados entre aspas, com a fonte; sugestão marcada "(proposta, a confirmar)";
  - perguntas sem resposta numa seção própria, repetidas em [[Perguntas abertas]];
  - no fim, "Ligações" e "Fontes".
- **A relação com a MENTALIDADE da skill.** Para a skill, a MENTALIDADE "É a memória das decisões, com data, palavras do dono e porquê". Este projeto ainda não tem esse arquivo. Até ele existir, a nota [[Decisões]] guarda as decisões com data e fonte (proposta, a confirmar).

## Ligações

- [[Decisões]]: as decisões do Yan, inclusive "Ainda não construir nada".
- [[Perguntas abertas]]: o que a liderança decide antes de cada fase.
- [[Fontes]]: o índice das fontes e a ordem de quem vale mais.
- [[Protótipo]]: a prévia e o plano de construção.
- [[App Boas Novas]], [[Site Boas Novas]] e [[App atual (InChurch)]]: o que vai ser construído e o que existe hoje.
- [[Identidade visual]] e [[Open Design]]: a identidade antes da primeira tela e o refinamento do site.
- [[VAI DE LOKAL - mapa por perfil]] e [[Perfis e permissões]]: o modelo de acessos que vem da VAI DE LOKAL.
- [[Escalas]] e [[Escala do altar]]: onde o primeiro desenho do código discorda das decisões.
- [[Kids]], [[Kids no app]], [[Intercessão]] e [[Sub-marcas e eventos]]: onde pesam as regras de dado pessoal, mensagem e dinheiro.
- [[Voluts]] e [[My Kids]]: as ferramentas de fora que a igreja já usa.

## Fontes

- `.claude/skills/metodo-lokal/SKILL.md`: descrição; "A ideia central"; "Quem é o dono e como falar com ele"; "Quem faz o quê" (com a parte "Na nuvem"); "Começando um sistema do zero"; "O ciclo de cada entrega"; "As regras que não se negociam"; "Onde está cada assunto".
- `.claude/skills/metodo-lokal/references/`:
  - `dia-zero.md`: a entrevista (seção 1), a pilha padrão (seção 2), os arquivos-base (seção 4), o roteiro do Replit e a MENTALIDADE (seção 7);
  - `ciclo-de-entrega.md`: seções 1, 3, 5, 6 e 7;
  - `tela-e-identidade.md`: seção 1 ("Nada de emoji no que o cliente vê");
  - `licoes.md`: seção 1 (processo e trabalho com o dono).
- `docs/_trabalho/contexto-da-conversa.md`: "Quem e o quê" (repositório, Replit, skill, fase 1, padrão "nível Instagram, Google, iFood") e "Regras de trabalho (skill metodo-lokal)".
- `docs/_trabalho/registro-25-11-2026.md`: "Decisões do Yan" ("Ainda não construir nada"; open-design); "Onde está cada coisa" (versão 2 publicada, versão local); "Skills do open-design" ("Já usadas"; o limite).
- `SPEC.md`: seções 1 (produto e escopo), 2 (arquitetura), 6 (design, "Fonte da verdade"; "celular primeiro"), 7 (rotas) e 8 (donos dos arquivos).
- `.replit` e `package.json`: módulos, porta, publicação e scripts.
- `server/rotas/index.ts`, `client/src/telas/lider/TelaPainel.tsx` e `tests/api/`: o estado do código.
- Histórico do git (`git log --oneline --all`), mensagens dos commits aa60890, 0aae98f, fe54cbb, f718cb6, 1826257, 5e4c61e, 6ca5779 e 7b32031; branches `main`, `memoria/cofre`, `wip/escalas-agentes` e `wip/salvamento-25-11`; arquivos da branch `wip/escalas-agentes` (`git show --stat 1826257`); consulta à lista de pull requests do repositório em 16/12/2026.
- `docs/_trabalho/prototipo/prototipo-boasnovas.html` (versão 5 com os ajustes de 16/12/2026, proposta): tela "ordem de construção" (plano) e etapa "kids · balcão" (registro de entrega do Kids); mensagens dos commits 7b32031, ea9ff7f e 90cec68; consulta ao artefato publicado em 16/12/2026.
- `SPEC.md`, seção 2, e `package.json`: migrações "aplicadas no boot", `db:generate` e nenhum script `db:push`.
- Lista geral das fontes: [[Fontes]].
