---
tipo: referencia
tags:
  - referencia
  - vai-de-lokal
  - perfis
  - permissoes
  - acessos
  - metodo
status: confirmado
atualizado: 2026-12-16
fontes:
  - "contexto-da-conversa (Decisões de produto: hierarquia parecida com a da VAI DE LOKAL)"
  - "skill metodo-lokal: SKILL.md (abertura, 'Segredo e dado pessoal') e references/ (dia-zero.md seção 1; regras-tecnicas.md seções 4 e 8; licoes.md; tela-e-identidade.md)"
  - "mapa da VAI DE LOKAL por perfil (arquivo enviado pelo Yan, fora do repositório), seções 1 a 4 e 7, como citado nas notas Moderação do app, Pastores Presidentes, Escalas e Líder de ministério"
  - "rascunhos de perfis, rodada parada (workflows/wf_bb305543-d07-journal.jsonl): desenhos A, B e C"
  - "registro-25-11-2026 (Decisões do Yan; Ministérios)"
  - "protótipo, versão 5 (16/12/2026): tela 'mais', etapa 'funções e acessos' e capa 'quem é quem no app' (proposta)"
---

# VAI DE LOKAL - mapa por perfil

A VAI DE LOKAL é o app do Yan que está em produção, e é o modelo que ele escolheu para a hierarquia do app da igreja: "A hierarquia deve ser parecida com a da VAI DE LOKAL: poucos papéis, uma lista do que cada um pode, e o servidor decide o que cada um vê pelo login." (contexto da conversa). O "mapa por perfil" é um arquivo que o Yan enviou explicando quem é quem lá e o que cada um pode. Ele não está no repositório. Esta nota junta o que as outras notas e os rascunhos de perfis citam dele, e mostra como isso foi levado para a igreja. A decisão de seguir o modelo está tomada; o desenho de cada papel na igreja ainda é proposta, a confirmar.

## O que é a VAI DE LOKAL

- "uma rede de pontos de retirada de encomendas, em produção, com cliente pagando por Pix, parceiro recebendo repasse, WhatsApp oficial, assistente de IA e dezenas de telas. Quem construiu foi o Claude Code; quem decidiu, testou e publicou foi o Yan, dono do negócio, que não é programador." (skill metodo-lokal, abertura)
- O método de trabalho do projeto saiu de lá. Na entrevista do começo de um sistema, uma das perguntas é: "Quem são os perfis: cliente, parceiro, equipe, admin?" (dia-zero.md, seção 1)

## Os perfis de lá

Segundo os rascunhos de perfis, que leram o mapa:

| Perfil na VAI DE LOKAL | O que é |
|---|---|
| Administrador | "o dono e quem ele autorizar" |
| Parceiro responsável | manda só num pedaço: o escopo é "a agência DELE" |
| Equipe da agência | entra no mesmo painel do parceiro, com uma lista do que pode; "A equipe lê as avaliações, mas responder é do responsável"; a equipe tem teto de 10 pessoas |
| Cliente | vê só os próprios dados |
| Visitante | vê as páginas abertas |
| Equipe do Achados | outro produto, em outro endereço |

- Na conta, o papel tem quatro valores: "admin, parceiro, cliente, achados" (rascunho A). A equipe não é um papel: é "um campo no parceiro, não um papel novo".
- Lá, "cada papel é uma área com login próprio e tela de troca", e o parceiro tem uma agência só (rascunho A).

## As regras do mapa

Como as outras notas citam o mapa:
- **Poucos papéis:** "poucos papéis no banco". "Diferença de poder DENTRO de uma área (dono e funcionário da mesma agência) se resolve com um campo e uma lista de permissões, não com outro papel."
- **Lista do que pode:** "A trava é uma LISTA DO QUE PODE, não do que não pode." O que não está na lista fica fechado.
- **Quem barra é o sistema:** "Esconder um botão não protege nada." e "o servidor trava, e a tela só não oferece".
- **O pedaço vem do login:** "o escopo sempre pelo usuário logado"; o parceiro responsável manda "só num pedaço", e "o escopo vem do usuário logado".
- **Uma conta por pessoa:** "ninguém divide login".

**As cinco perguntas para começar (seção 7)**, já com a resposta da igreja (proposta, a confirmar; ver [[Escalas]]):

| Pergunta do mapa | Na igreja |
|---|---|
| "Quem manda em tudo?" | os Pastores Presidentes, a moderação, que podem autorizar um secretário |
| Quem manda "só num pedaço"? | o líder do ministério e quem cuida só de uma equipe, como a do altar |
| "Dentro desse pedaço, há quem só opera"? | pergunta 3 das escalas; resposta do Yan: "não sei ainda" |
| "Existe quem só consome (vê a própria escala, troca horário, recebe lembrete)?" | quem serve |
| "Algo fica fora de todos os papéis"? | nada da escala fica aberto sem login |

**As cinco camadas** (rascunho A, que as chama de "As cinco camadas da VAI DE LOKAL"): o papel na conta; a entrada; o servidor, pedido por pedido; a lista do que pode, "um arquivo só", usado pelo servidor e pela tela; e os menus, em que "a tela só deixa de mostrar o que o servidor negaria".

## O que o método do Yan diz sobre isso

- **Cada tela recebe só o que usa:** "Rota do cliente lista os campos que a tela usa, nunca espalha a linha inteira do banco." (SKILL.md, "Segredo e dado pessoal"). A lição por trás: "Chave Pix e documentos do parceiro indo para o celular de todo cliente" (licoes.md, seção 6; regras-tecnicas.md, seção 4).
- **Teste que trava a decisão:** entre os exemplos, "todas as rotas do arquivo são só do admin" (regras-tecnicas.md, seção 8).
- **O mesmo ajuste nos dois painéis:** "se cliente e parceiro têm a mesma coisa (notificações, configurações), o ajuste vale para os dois" (tela-e-identidade.md, seção 3).

## Como isso foi aplicado aqui

**Decidido** (contexto da conversa e registro de 25/11/2026):
- "Um login só para todos: e-mail e WhatsApp, com código no WhatsApp."
- "Dois níveis de acesso: moderação e conta comum."
- "A moderação liga funções nas contas comuns: líder de home church, líder de escala, equipe do kids, intercessão e comunicação."
- "Os pastores presidentes são a moderação e podem autorizar um secretário."
- Nos ministérios, o líder "coloca as pessoas na equipe", "o pedaço pode ser ministério e unidade juntos" e "nada fica aberto sem login".

**A tradução peça por peça** (rascunho A; proposta, a confirmar):

| VAI DE LOKAL | Igreja |
|---|---|
| Administrador | moderação (os Pastores Presidentes) |
| Equipe dentro do parceiro | o secretário, como um campo dentro da moderação, com uma lista menor e fechada |
| Parceiro responsável, "a agência DELE" | líder do ministério, "o ministério DELE, naquela unidade" |
| Equipe da agência | líder de equipe, como quem cuida só do altar |
| Cliente | quem serve: a própria escala e os nomes nas escalas do ministério |
| Visitante | pessoa sem conta: nenhuma escala |
| Equipe do Achados | sem equivalente; não criar |
| Filtro que tira o dinheiro da resposta para a equipe | filtro que tira telefone, e-mail, recados e passo da Jornada de quem não pode ver |
| "ocultar valores" | "ocultar telefones", para mostrar a tela a alguém |
| Convite com código no WhatsApp | convite que a pessoa aceita na própria conta (o número já foi confirmado no cadastro) |

**Onde o um para um não serve** (rascunho A, resumido):
1. Aqui, um login só junta vários "chapéus" (servir, liderar, moderar), sem troca de área.
2. A pessoa pode estar em vários pedaços ao mesmo tempo; o servidor confere se o pedaço pedido é dela.
3. O líder do dia tem poder só naquele culto e naquele dia.
4. O poder desce em cadeia: moderação, líder do ministério, líder de equipe, quem serve.
5. Quem serve vê quem serve com ele, mas sem telefone.
6. Lá, o sensível é dinheiro; aqui, "é telefone, pedido de oração e criança".
7. Um ministério pode ter dezenas de pessoas, sem o teto de 10.
8. Até dentro da moderação há dois tipos, "porque o secretário não precisa ler pedido de oração".

**No protótipo** (proposta, a confirmar): na tela "mais", o perfil mostra "nível moderador" ou "conta comum" e as "suas funções", "ligadas pela moderação"; na etapa "funções e acessos", "Toda mudança de acesso fica registrada." Na versão 5, publicada em 16/12/2026, o perfil da moderação aparece como "pastores (moderação)", e a capa, em "quem é quem no app", mostra quatro papéis: Visitante, Membro, Funções e "Pastores (moderação)". Ver [[Moderação do app]] e [[Protótipo]].

## O que está superado nos rascunhos

Os rascunhos são de uma rodada parada antes da apostila Ekballo chegar (eles escrevem "Kelly" e não citam a apostila). Os três desenhos (A, "fiel ao mapa"; B, "a igreja no domingo"; C, "o que pode dar errado") ficaram prontos, mas os juízes não terminaram, e nenhum foi escolhido.
- **A grafia:** os rascunhos escrevem "Kelly"; o certo é Pra. Kelle, como nas apostilas (decisão do Yan em 25/11/2026). Ver [[Pastores Presidentes]].
- **O Pastor de Rede:** os rascunhos o põem "acima dos líderes de ministério e abaixo da moderação", "desenhado e desligado até o PDF chegar". A decisão mais nova: "Pastores de Rede ficam só na rede de home churches." (registro de 25/11/2026). Ver [[Pastor de Rede]].
- **"O PDF" que os rascunhos esperavam:** eles não dizem qual é (o desenho C cita à parte "o PDF da cultura"). A hierarquia com os Pastores de Rede veio na apostila Ekballo, que já chegou; ver [[Hierarquia da rede]]. Que "o PDF" era a apostila é leitura nossa (a confirmar).

## O que não se sabe

- O texto inteiro do mapa: o arquivo está fora do repositório. Nenhuma nota cita as seções 5 e 6.
- O que o secretário dos pastores pode fazer.
- Quem liga a função de quem serve numa equipe: a moderação ou o líder do ministério.
- Se existe quem só opera dentro de um pedaço (pergunta 3 das escalas).
- Como os níveis da rede acima do Líder de Home Church entram no app.

Essas perguntas também estão em [[Perguntas abertas]].

## Ligações

- [[Perfis e permissões]]: o desenho completo de quem pode o quê no app.
- [[Moderação do app]] e [[Pastores Presidentes]]: o lugar do Administrador.
- [[Líder de ministério]]: o lugar do parceiro responsável.
- [[Escalas]] e [[Staff]]: as cinco perguntas aplicadas às escalas.
- [[Hierarquia da rede]] e [[Pastor de Rede]]: a rede de home churches, fora dos ministérios.
- [[Kids]] e [[Intercessão]]: os dados sensíveis daqui (criança e pedido de oração).
- [[Método de trabalho]]: o método que saiu da VAI DE LOKAL.
- [[App Boas Novas]] e [[Protótipo]].
- [[Decisões]] e [[Perguntas abertas]].

## Fontes

- `docs/_trabalho/contexto-da-conversa.md`: "Decisões de produto" (login, dois níveis, funções, pastores presidentes e a frase sobre a VAI DE LOKAL); "Escalas: respostas do Yan (25/11)".
- `docs/_trabalho/registro-25-11-2026.md`: "Decisões do Yan" (Kelle; Pastores de Rede só na rede); "Ministérios (escalas)".
- `.claude/skills/metodo-lokal/SKILL.md`: abertura (o que é a VAI DE LOKAL) e "Segredo e dado pessoal".
- `.claude/skills/metodo-lokal/references/dia-zero.md`: seção 1, "A entrevista".
- `.claude/skills/metodo-lokal/references/regras-tecnicas.md`: seção 4 (rota de cliente lista os campos) e seção 8 (testes que travam decisões).
- `.claude/skills/metodo-lokal/references/licoes.md`: seção 6, a chave Pix do parceiro no celular do cliente.
- `.claude/skills/metodo-lokal/references/tela-e-identidade.md`: seção 3, "O mesmo ajuste nos dois painéis".
- Mapa da VAI DE LOKAL por perfil (arquivo enviado pelo Yan, fora do repositório): seções 1 a 4 e 7, pelas citações em [[Moderação do app]], [[Pastores Presidentes]], [[Escalas]] e [[Líder de ministério]].
- `docs/_trabalho/prototipo/prototipo-boasnovas.html`, versão 5 (proposta): tela "mais" (cartão do perfil e "suas funções"), etapa "funções e acessos" e capa, "quem é quem no app".
- `docs/_trabalho/workflows/wf_bb305543-d07-journal.jsonl`: rascunhos de perfis (rodada parada). Desenho A: "PEÇA POR PEÇA (VAI DE LOKAL → igreja)", "ONDE O UM PARA UM NÃO SERVE", regras de escopo (as cinco camadas), privacidade ("ocultar telefones"); desenhos B e C: resumos.
- Lista geral das fontes: [[Fontes]].
