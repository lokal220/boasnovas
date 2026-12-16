---
tipo: projeto
tags:
  - projeto
  - perfis
  - permissoes
  - acessos
  - moderacao
  - funcoes
  - lgpd
status: proposta
atualizado: 2026-12-16
fontes:
  - "contexto-da-conversa (Decisões de produto; Escalas: respostas do Yan)"
  - "registro-25-11-2026 (Decisões do Yan; Hierarquia da rede; Ministérios; Ainda abertas; Kids: cuidado com os dados)"
  - "protótipo publicado, versão 5 de 16/12/2026 (perfis, funções, área sem acesso, telas da moderação e capa)"
  - "workflows/wf_bb305543-d07-journal.jsonl (três desenhos de perfis, rodada parada)"
  - "SPEC.md (seções 1 e 5: o primeiro desenho)"
  - "skill metodo-lokal (Segredo e dado pessoal)"
---

# Perfis e permissões

Esta nota junta o desenho de quem pode o quê no [[App Boas Novas]]. O que está decidido é pouco e firme: um login só para todos, dois níveis de acesso (moderação e conta comum), cinco funções que a moderação liga nas contas comuns, os Pastores Presidentes como a moderação, com um secretário que eles podem autorizar, e a regra da VAI DE LOKAL de que "o servidor decide o que cada um vê pelo login". Nas escalas, o Yan decidiu que o líder do ministério coloca as pessoas na equipe, que quem está num ministério vê as escalas dele e que nada fica aberto sem login. O resto, como a lista do que cada perfil pode e quem vê cada dado, está no [[Protótipo]] e em três rascunhos de uma rodada que parou no meio, e é proposta, a confirmar. As maiores perguntas abertas são o que o secretário pode e se a moderação lê pedidos de oração e vê dados das crianças.

## O que está decidido

Do contexto da conversa ("Decisões de produto"):
- "Um login só para todos: e-mail e WhatsApp, com código no WhatsApp."
- "Dois níveis de acesso: moderação e conta comum. A moderação liga funções nas contas comuns: líder de home church, líder de escala, equipe do kids, intercessão e comunicação. Os pastores presidentes são a moderação e podem autorizar um secretário."
- "A hierarquia deve ser parecida com a da VAI DE LOKAL: poucos papéis, uma lista do que cada um pode, e o servidor decide o que cada um vê pelo login."

Das respostas do Yan sobre as escalas (25/11/2026):
- "quem manda em tudo são os Pastores Presidentes, que podem autorizar um secretário";
- "a montagem das escalas fica com a liderança de cada ministério";
- "o líder do ministério coloca as pessoas na equipe";
- "tudo fica dentro do app, só com cadastro: quem está no Staff vê as escalas do Staff";
- "nada fica aberto sem login" (registro de 25/11/2026);
- "Pastores de Rede ficam só na rede de home churches" (registro de 25/11/2026).

Em branco: "Secretário dos pastores: ainda não está definido. Fica em branco." (registro de 25/11/2026, "Ainda abertas")

Ver [[Moderação do app]], [[Pastores Presidentes]] e [[Decisões]].

## Os perfis no protótipo (proposta, a confirmar)

O protótipo tem sete perfis de exemplo, no painel "ver o app como", e seis funções, na tela "Pessoas e funções" da moderação. A "área" de cada função é um exemplo. Na versão 5, o perfil da moderação se chama "pastores (moderação)".

| Perfil | Nível | Função ligada | O que abre a mais |
|---|---|---|---|
| Visitante | sem conta | nenhuma | o site e o cadastro |
| Membro | conta comum | nenhuma | o app de todo mundo: home, palavras, agenda, home church, minha escala, kids da família, eventos, oração, contribua e mais |
| Líder de home church | conta comum | Líder de home church · "HC Buritis" | a área da home church: pedidos para participar, lista de presença, primeiras visitas e editar a home church |
| Líder de escala | conta comum | Líder de escala · "Altar" | montar a escala |
| Equipe do kids | conta comum | Equipe do kids · "Balcão de entrada" | o balcão de entrada e retirada das crianças |
| Intercessão | conta comum | Intercessão · "Pedidos de oração" | a fila dos pedidos de oração |
| (sem perfil próprio) | conta comum | Comunicação · "Agenda e palavras" | aponta para a mesma agenda que todos veem; o protótipo não tem tela própria para editar |
| Pastores (moderação) | moderação | Moderador · "Tudo do app" | o painel no computador e todas as áreas acima |

Como o protótipo decide:
- A pessoa abre uma área se tem a função dela **ou** se é moderador (regra que vale para todas as telas do protótipo).
- Sem a função, aparece: "esta área é de quem tem a função '...'" e "A moderação liga as funções em qualquer conta. O login continua o mesmo." (área sem acesso)
- No perfil, a conta aparece como "nível moderador" ou "conta comum", e as funções vêm em "suas funções", "ligadas pela moderação" (tela "Mais").

Na capa da versão 5, "quem é quem no app" resume quatro papéis: "Visitante" ("Sem conta. Vê o site, os horários dos cultos e acha uma home church."), "Membro", "Funções" ("Uma conta comum ganha uma função ligada pelos pastores") e "Pastores (moderação)" ("Os pastores presidentes e quem eles autorizarem, como um secretário. Ligam e desligam funções e acompanham tudo pelo computador.").

## Quem liga o quê (protótipo, proposta)

- **A moderação liga e desliga funções** em qualquer conta, na tela "Pessoas e funções". Ao ligar, o aviso diz: "Já vale no próximo acesso de [nome]."
- **O nível moderador:** "Só os pastores presidentes dão o nível moderador." (tela "Pessoas e funções")
- **A trava dos pastores:** "Ninguém tira a moderação dos pastores presidentes, e o app nunca fica sem moderador." (etapa "funções e acessos")
- **O registro:** "Toda mudança fica no registro de acessos." A tela "registro de acessos" avisa: "Nada aqui pode ser apagado."
- **Pedidos de função:** o painel da moderação mostra "3 pedidos de função" de "Líderes pedindo acesso à área deles".
- **A Jornada abre portas:** o Epicentro (passo 6) "libera as escalas"; o Ekballo (passo 11) "libera a função de líder de home church"; e no Batismo (passo 4) "A moderação confirma: membro é decisão da liderança, não do relógio." (etapa "jornada bn"). Ver [[Jornada BN]].
- **O líder de home church:** a função é "ligada pela moderação para quem passou pelo Ekballo, o passo 11 da Jornada." (etapa "líder de home church"). Ver [[Líder de Home Church]] e [[11 Ekballo]].
- **Anfitriões:** "Os anfitriões também veem a lista de presença da casa deles." (tela em que o líder edita a home church). Ver [[Anfitrião]].

## Quem vê cada dado

| Dado | Regra | De onde, e status |
|---|---|---|
| Escalas | "quem está no Staff vê as escalas do Staff"; nada aberto sem login | decidido (contexto e registro) |
| Endereço da home church | "No mapa aparece só a região"; o endereço completo aparece para quem o líder aprovou; "A moderação vê o ponto exato; as pessoas veem só a região." | protótipo: etapa "achar uma home church", tela de editar a home church e tela "Home churches" da moderação (proposta) |
| Participantes da home church | a lista mostra "o primeiro nome de cada participante" | protótipo: tela "minha home church" (proposta) |
| Pedidos de oração | "Só a equipe de intercessão e os pastores leem."; "Telefone e e-mail de quem pediu nunca aparecem aqui."; o pedido pode ir sem nome | protótipo: tela "pedidos de oração" e fila da intercessão (proposta) |
| Dados das crianças | "dado de criança só aparece para a equipe do kids em serviço naquele culto"; "os pais veem só os próprios filhos"; "toda consulta e toda mudança ficam registradas"; "nada de dado de criança em log, em endereço de página ou em print" | registro de 25/11/2026 (recomendação) |
| Gênero de quem serve | pedido para equilibrar homens e mulheres, "visível só para a liderança" | registro de 25/11/2026 (proposta) |
| Dados pessoais em geral | "dados pessoais só para quem precisa (LGPD)" | registro de 25/11/2026 (proposta) |

E a regra do método para qualquer dado pessoal: "Dado pessoal fica fora de log, de URL e de foto de tela." e o servidor manda para cada tela só os campos que ela usa, "nunca espalha a linha inteira do banco" (skill metodo-lokal, "Segredo e dado pessoal"). Ver [[Método de trabalho]].

## O servidor decide pelo login

- **A decisão:** "o servidor decide o que cada um vê pelo login" (contexto da conversa). A ideia vem da VAI DE LOKAL. Ver [[VAI DE LOKAL - mapa por perfil]].
- **No protótipo:** a função ligada "Já vale no próximo acesso" da pessoa (aviso ao ligar uma função na tela "Pessoas e funções").
- **Nos rascunhos** (proposta, a confirmar), o que isso quer dizer na prática:
  - "O pedaço vem sempre do login. A cada pedido, o servidor vê quem está logado e busca no banco os pedaços daquela conta [...]. Nada disso fica guardado na sessão: tirar alguém de uma equipe vale já no pedido seguinte."
  - "A tela nunca diz 'sou líder'." Ela pode pedir para ver um pedaço, mas o servidor confere se ele é daquela conta.
  - "o servidor trava, e a tela só esconde o botão".
  - "Errar para o lado fechado é o certo: o que ficar esquecido só fica fechado até alguém liberar."
  - Testes automáticos que travam essas decisões, por exemplo: nada da escala responde a quem não entrou com login, e ninguém tira a moderação dos pastores presidentes (desenho A, "regras de escopo").

## Os rascunhos de perfis (rodada parada; proposta, a confirmar)

**O que são:** três desenhos de hierarquia e acessos feitos por agentes antes da pausa de 25/11/2026: "desenho A: fiel ao mapa" (da VAI DE LOKAL), "desenho B: a igreja no domingo" e "desenho C: o que pode dar errado". Os dois juízes que iam comparar os desenhos começaram e não deixaram resultado. Nada disso foi decidido.

**O que os três têm em comum:**
- na conta ficam só os dois níveis já decididos; o resto é poder "dentro de um pedaço";
- o pedaço é o ministério junto com a unidade, por exemplo "Staff · BN Estoril", e dentro dele as equipes, como o Altar;
- os papéis no pedaço: líder do ministério (pode ser um casal, cada um com a própria conta), líder de equipe, líder do dia (o "(Rômulo líder)" da lista do WhatsApp, só naquele culto e naquele dia) e quem serve;
- a mesma pessoa pode ter vários papéis, por exemplo liderar uma equipe e servir em outro ministério;
- quem serve vê os colegas só pelo nome, sem telefone;
- quem procura alguém para convidar vê o nome, a foto e só o final do WhatsApp;
- pedidos de oração e dados das crianças nunca passam pelas telas de escala.

**Onde eles diferem: o secretário.**
- A e C: uma marca "secretaria" dentro da moderação, com uma lista fechada do que pode. O C resume: "cuida do cadastro, não do poder, e não lê pedidos de oração nem vê dados das crianças".
- B: o pastor dá a moderação a ele, "menos o poder de dar moderação", sem pedidos de oração nem dados das crianças; ou um papel com "uma lista curta do que pode".

**Quem pode o quê nas escalas, no desenho A** (resumo do quadro; "socorro" é quando falta o líder):

| Ação | Pastores | Secretário | Líder do ministério | Líder de equipe | Líder do dia | Quem serve | Sem conta |
|---|---|---|---|---|---|---|---|
| Ver escalas | todas | sugestão: todas, só ver | as do ministério | as do ministério; a da equipe completa | as do ministério; a do culto dele completa, no dia | as do ministério, só nomes | não |
| Montar ou alterar | como socorro | não | no ministério | só na equipe | não | só responde a própria | não |
| Colocar e tirar da equipe | como socorro | não | no ministério | só puxa quem já está no ministério | não | pode pedir para entrar e sair | não |
| Dar moderação | sim | não | não | não | não | não | não |
| Ver telefone | sim | sugestão: não, até o pastor liberar | de quem está no ministério | de quem está na equipe | de quem está no culto, no dia | não; só "chamar o líder" | não |
| Ler pedidos de oração e ver dados de crianças por liderar escala | oração sim; crianças pela regra do kids | não | não | não | não | não | não |

**O que ficou velho nos rascunhos:**
- põem o Pastor de Rede "acima dos líderes de ministério e abaixo da moderação". Em 25/11/2026 o Yan decidiu que os Pastores de Rede ficam só na rede de home churches. Ver [[Hierarquia da rede]];
- escrevem "Kelly". O nome certo, pelas apostilas, é Pra. Kelle (registro de 25/11/2026);
- tratam a troca como pergunta aberta. Depois, o Yan decidiu a troca direta por enquanto, e a [[Proposta do Staff]] pediu aprovação da liderança. Ver [[Escalas]].

## O primeiro desenho e o que mudou

- **O `SPEC.md`** tinha três tipos de pessoa: o voluntário "(sem senha)", que entrava "pelo link do grupo" ou "pelo link pessoal"; o líder "(com login e senha)"; e o admin, com "tudo do líder em todos os ministérios".
- **O que as decisões de 25/11/2026 mudaram:** um login só para todos e nada aberto sem login.
- **O que os rascunhos propõem para o código** (desenho A, "conflitos"; proposta): tirar o link do grupo e o link pessoal; uma tabela só de contas, com o nível; o admin vira moderação; o Altar vira uma equipe dentro de um ministério; o "(Rômulo líder)" vira líder do dia, e não líder do ministério.

## Pontos de atenção

1. **A moderação vê tudo?** No protótipo, quem tem a moderação abre todas as áreas. Na versão 5, a capa diz que a moderação são "Os pastores presidentes e quem eles autorizarem, como um secretário." Mas o próprio protótipo diz que só a intercessão e os pastores leem os pedidos de oração, e a recomendação do Kids limita os dados das crianças à equipe em serviço. Se o secretário receber a moderação inteira, leria os dois. Ver [[Moderação do app]].
2. **Quem liga a função de quem lidera escala.** A decisão diz que a moderação liga "líder de escala". As respostas de 25/11/2026 dizem que o líder do ministério coloca as pessoas na equipe. Os rascunhos sugerem dividir: a moderação liga os poderes grandes, e o líder do ministério cuida da equipe dele (proposta, a confirmar). Ver [[Líder de ministério]].
3. **O nome.** "Líder de escala" na lista de funções; "líder do ministério" nas respostas do Yan e no subtítulo da etapa do protótipo.
4. **Só o Ekballo basta?** No protótipo, a função de líder de home church é ligada para quem passou pelo Ekballo. O registro de 25/11/2026 lista mais requisitos: "ser nascido de novo e batizado, com bom testemunho"; "ser membro há pelo menos 6 meses"; "ser indicado por um líder de home church"; e ter feito a imersão Fundamentos BN e o curso Ekballo.
5. **O Epicentro trava ou só avisa?** O protótipo diz que ele "libera as escalas". A recomendação é só avisar no lançamento (registro de 25/11/2026). Ver [[06 Epicentro]].
6. **Uma conta por pastor.** No computador, a moderação aparece como uma conta só, "Moderação", com a legenda "pastores presidentes" (moldura da moderação). Os rascunhos seguem a regra de que cada pessoa tem o próprio login: no caso do casal que lidera junto, "Duas contas [...] login próprio (ninguém divide login, como na VAI DE LOKAL)" (desenho A). Uma conta para cada pastor é proposta, a confirmar.
7. **Quem ainda não tem lugar:** Discipulador, Ministro, a Coordenação de Home Churches, o Secretário de Home Church e a Comunicação, que não tem tela própria. Ver [[Coordenação de Home Churches]] e [[Secretário de Home Church]].
8. **Visitante com ou sem conta.** Na capa da versão 5, o "Visitante" está "Sem conta". Mas no cadastro quem escolhe "É minha primeira vez" ganha conta e "começa como visitante", e a tela "Pessoas e funções" mostra contas na etapa "visitante". A apostila Ekballo também trata visitante como uma situação dentro do app: "alterar no app de Visitantes para Participantes" (p. 57 impressa). Falta dizer se visitante é quem não tem conta ou uma etapa da conta (proposta, a confirmar).

## Aberto

1. O que o secretário dos pastores pode fazer, e se pode haver mais de um.
2. Se a moderação lê pedidos de oração e vê dados das crianças.
3. Quem liga a função de quem lidera e de quem serve numa equipe: a moderação ou o líder do ministério.
4. Quais requisitos a moderação confere antes de ligar a função de líder de home church.
5. Se o Epicentro trava a entrada nas escalas.
6. Pergunta 3 das escalas: existe quem só ajuda, marcando presença sem montar a escala? Resposta do Yan: "não sei ainda".
7. Como entram no app os níveis da rede acima do Líder de Home Church e a Coordenação.
8. O que a função Comunicação faz de fato.
9. Se "visitante" é quem ainda não tem conta ou uma etapa da conta, como na apostila Ekballo.

Essas perguntas também estão em [[Perguntas abertas]].

## Ligações

- [[Moderação do app]]: os dois níveis, o secretário e o registro de acessos.
- [[VAI DE LOKAL - mapa por perfil]]: de onde vêm as regras de acesso.
- [[Pastores Presidentes]]: quem é a moderação.
- [[Líder de ministério]], [[Escalas]] e [[Staff]]: quem monta e quem vê as escalas.
- [[Líder de Home Church]], [[Anfitrião]], [[Secretário de Home Church]] e [[Home churches no app]]: os papéis da home church no app.
- [[Kids no app]] e [[Intercessão]]: os dados mais sensíveis.
- [[Hierarquia da rede]] e [[Coordenação de Home Churches]]: o que ainda não tem lugar no app.
- [[Jornada BN]], [[06 Epicentro]] e [[11 Ekballo]]: os passos que abrem portas.
- [[App Boas Novas]], [[Protótipo]] e [[Método de trabalho]].
- [[Decisões]] e [[Perguntas abertas]].

## Fontes

- `docs/_trabalho/contexto-da-conversa.md`: "Decisões de produto" (login, níveis, funções, pastores presidentes, VAI DE LOKAL); "Escalas: respostas do Yan (25/11)".
- `docs/_trabalho/registro-25-11-2026.md`: "Decisões do Yan" (Pra. Kelle; Pastores de Rede só na rede); "Hierarquia da rede" (requisitos do líder); "Ministérios (escalas)" (moderação, líder, quem serve); "Ainda abertas" (pergunta 3, secretário, Epicentro); "Proposta do Staff" (gênero, LGPD); "Kids" (cuidado com os dados).
- `docs/_trabalho/prototipo/prototipo-boasnovas.html`, versão 5 (proposta):
  - painel "ver o app como" e capa ("quem é quem no app"): perfis de exemplo;
  - regra de quem abre cada área e a tela de área sem acesso;
  - etapas "jornada bn", "líder de home church" e "funções e acessos";
  - quem vê cada dado: etapa "achar uma home church", telas "minha home church", editar a home church, "pedidos de oração", fila da intercessão e "Home churches" da moderação;
  - tela "Mais": perfil e funções;
  - moldura da moderação, painel, "Pessoas e funções" (com o aviso "Já vale no próximo acesso") e "registro de acessos".
- `docs/_trabalho/workflows/wf_bb305543-d07-journal.jsonl`: desenhos A, B e C (resumo, papéis, regras de escopo, quadro, privacidade e conflitos); os juízes sem resultado.
- `SPEC.md`: seção 1 (pessoas) e seção 5 (segurança).
- `.claude/skills/metodo-lokal/SKILL.md`: seção "Segredo e dado pessoal".
- Lista geral das fontes: [[Fontes]].
