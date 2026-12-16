---
tipo: projeto
tags:
  - projeto
  - decisoes
  - yan
  - historico
  - escalas
status: confirmado
atualizado: 2026-12-16
fontes:
  - "contexto-da-conversa (quem e o quê, decisões de produto, escalas: respostas do Yan, regras de trabalho)"
  - "registro-25-11-2026 (Decisões do Yan, Ministérios, Ainda abertas, proposta do Staff, Voluts, Kids, open-design)"
  - "histórico do git (ordem e mensagens dos commits de 25/11/2026)"
  - "SPEC.md (primeiro desenho, anterior às decisões de 25/11/2026)"
  - "referência visual oficial, coleta de 23/11/2026 (sobre o app que já existe)"
  - "protótipo, versão 4 (commit 6ca5779): fase 1 das escalas"
  - "protótipo, versão 5 (commit 7b32031, 16/12/2026) e os ajustes do mesmo dia (commits ea9ff7f e 90cec68): 3 visitas seguidas"
  - "notas da memória que citam decisões (Escalas, Staff, Escala do altar, Pastores Presidentes, Regras das home churches)"
---

# Decisões

Esta nota junta, em ordem de data, tudo o que o Yan decidiu no projeto. O Yan é o dono do projeto: "líder de home church" que "serve no altar da Boas Novas Church" (BN Estoril, Belo Horizonte) e "não é programador" (contexto da conversa). Quase todas as decisões com data são de 25/11/2026. As do começo do projeto não têm data exata: o contexto da conversa as resume "até 25/11/2026". Cinco decisões substituíram outras: as 3 visitas no lugar de 2, a grafia Kelle no lugar de "Kelly", as apostilas no lugar do que o Yan escreveu de memória, as escalas dentro do app no lugar de uma ferramenta à parte e a troca direta no lugar do primeiro desenho. Depois de 25/11/2026 as fontes não registram decisão nova. O meio-termo da troca, que o protótipo mostra desde a versão 4, ainda é proposta, a confirmar.

## Como ler esta nota

- **Vale:** a decisão está de pé.
- **Substituída:** a nota diz o que entrou no lugar, quando e de onde.
- **Proposta, a confirmar:** sugestão registrada, que o Yan ainda não aprovou.
- **A ordem dentro de 25/11/2026** segue os commits do repositório, porque o registro e o contexto não trazem horário.
- **Quando as fontes discordam:** "Quando os dois discordarem, vale o mais novo. Quando o Yan e as apostilas discordarem, valem as apostilas, palavra dele." (contexto da conversa). Ver [[Fontes]].

## O que vale hoje (resumo)

| Assunto | O que vale | Desde | No lugar de |
|---|---|---|---|
| Construir | "Ainda não construir nada. Por enquanto, só recomendar como tudo vai ser construído." | 25/11/2026 | o código começado a partir do `SPEC.md` |
| Fase 1 | "só o protótipo visual clicável, sem nada conectado" | antes de 25/11/2026 | - |
| Fonte que manda | as apostilas | 25/11/2026 | o que o Yan escreveu de memória |
| Pastora presidente | Pra. Kelle | 25/11/2026 | "Kelly" |
| Visitante vira participante | 3 visitas seguidas | 25/11/2026 | 2 visitas |
| Onde ficam as escalas | "tudo fica dentro do app, só com cadastro" | 25/11/2026 | ferramenta à parte; voluntário sem senha |
| Altar | "a escala do altar é um pedaço só, de quem cuida só do altar" | 25/11/2026 | o altar como ministério |
| Troca de escala | "direta por enquanto, sem aprovação do líder", com pedido de substituição | 25/11/2026 | troca aceita por outro voluntário e resolvida pelo líder |
| Pastores de Rede | "ficam só na rede de home churches" | 25/11/2026 | - |
| Kids | My Kids como inspiração, dentro do app; ainda não construir | 25/11/2026 | - |
| Site | refinar com as skills do open-design | 25/11/2026 | - |

## Antes de 25/11/2026 (sem data exata)

**O começo: a escala do altar.**
- "O projeto começou como a escala dos homens que servem no altar, que hoje é uma lista no WhatsApp." (contexto da conversa) Ver [[Escala do altar]].
- A referência visual, coletada em 23/11/2026, sugeria um caminho: "o sistema de escala como ferramenta de bastidor para voluntários e líderes (app web instalável), com um atalho 'servir' no App BNC". **Substituída** em 25/11/2026: "tudo fica dentro do app". Ver [[Escalas]].

**O primeiro desenho do código (`SPEC.md`).** Não é uma decisão registrada do Yan: é o "Contrato do projeto para todo mundo que mexe no código", primeiro arquivo do repositório (commit aa60890, que o git data de 25/11/2026, de manhã, antes dos commits das decisões do dia). Ali:
- o produto era só o "Sistema de escalas de voluntários", e ficava "Fora: notificações automáticas (push/WhatsApp API), pagamentos, integração com o App BNC (InChurch)";
- o voluntário entrava "sem senha", pelo "link do grupo" do ministério ou pelo "link pessoal";
- o altar era um ministério: "Homens que servem no altar", com 3 vagas por culto;
- na troca, "Outra pessoa do ministério aceita", e "O líder pode resolver".

As decisões de 25/11/2026 mudaram tudo isso: o app inteiro, login para todos, o altar como pedaço de um ministério e a troca direta. **Substituído.** Ver [[Método de trabalho]] e [[Escala do altar]].

**O projeto virou o app inteiro** (contexto da conversa):
- **Vale:** a reconstrução de "todas as abas do app atual da igreja (App BNC, da plataforma InChurch)", mais módulos novos: hierarquia e acessos, escalas, Kids, home churches, agenda e palavras, pedidos de oração, unidades, contribua, eventos pagos, Jornada BN e o site da igreja. Ver [[App Boas Novas]], [[Site Boas Novas]] e [[App atual (InChurch)]].
- **Vale:** "O app vai ser construído no Replit, seguindo a skill metodo-lokal". Ver [[Método de trabalho]].
- **Vale:** "Fase 1: só o protótipo visual clicável, sem nada conectado ('o fundamento da casa'), em um link para mostrar à liderança." O padrão pedido: "nível Instagram, Google, iFood", sempre dentro da referência visual da igreja. Ver [[Protótipo]] e [[Identidade visual]].

**Decisões de produto** (contexto da conversa):
- **Login:** "Um login só para todos: e-mail e WhatsApp, com código no WhatsApp."
- **Acessos:** "Dois níveis de acesso: moderação e conta comum." A moderação liga funções nas contas comuns: "líder de home church, líder de escala, equipe do kids, intercessão e comunicação". Os Pastores Presidentes "são a moderação e podem autorizar um secretário". Ver [[Moderação do app]] e [[Perfis e permissões]].
- **Hierarquia:** "parecida com a da VAI DE LOKAL: poucos papéis, uma lista do que cada um pode, e o servidor decide o que cada um vê pelo login." Ver [[VAI DE LOKAL - mapa por perfil]].
- **Home church:** "uma por líder"; "o endereço vira um pino no mapa"; "qualquer pessoa pode pedir para participar"; "o líder aprova"; "pode ter Líder e Anfitrião". Ver [[Home churches no app]].
- **Visitas:** a pessoa virava participante depois de 2 visitas. **Substituída** em 25/11/2026 por 3 visitas seguidas (ver abaixo).
- **Kids:** "etiqueta na impressora de etiquetas, controle dos pais e retirada. O My Kids, usado hoje por fora, serve de inspiração." Ver [[Kids]] e [[Kids no app]].
- **Eventos pagos:** "Eventos da igreja podem ser pagos: Pix confirmado pelo banco, ingresso com QR." Ver [[Sub-marcas e eventos]].
- **Fluxograma:** "mostra onde entra cada processo, inclusive os eventos pagos."
- **Formato da escala:** "Função · BN Unidade · Dia | hora". Ver [[Escalas]].

O contexto também traz fatos da igreja ditos pelo Yan (o membro no Batismo com 3 meses de igreja, a regra da véspera da escala). Eles estão nas notas da igreja, não aqui. Ver [[Jornada BN]] e [[Cultos e agenda]].

## 25/11/2026

Na ordem dos commits do dia.

**1. O método passa a valer no repositório** (commit 5e4c61e).
- "Adiciona a skill metodo-lokal em .claude/skills", com a frase: "Vale para todas as sessões deste repositório a partir de agora."
- **Vale.** Ver [[Método de trabalho]].

**2. As decisões guardadas no registro** (commit c10c959, "Guarda as decisões de 25/11 e o material caro de refazer"). A mensagem do commit traz o pedido do Yan: "guarde isso aí, mas ainda não construa nada". Seção "Decisões do Yan (25/11/2026)":
- **As apostilas valem mais.** "nas apostilas vai ter mais informações precisas do que as que eu passei". **Vale**, e substitui o que o Yan tinha escrito de memória sempre que os dois discordarem. Ver [[Fontes]].
- **Pra. Kelle.** "A pastora presidente é a Pra. Kelle (não 'Kelly'), como nas apostilas." **Vale**; o "Kelly" está **substituído**. Os rascunhos de perfis em `docs/_trabalho/workflows/` ainda escrevem "Kelly". Ver [[Pastores Presidentes]].
- **3 visitas seguidas.** "O visitante vira participante da home church depois de 3 visitas seguidas (regra da apostila Ekballo, p. 57). Isso substitui as '2 visitas' combinadas antes." **Vale.** Ver [[Regras das home churches]].
- **Pastores de Rede.** "Pastores de Rede ficam só na rede de home churches. Nos ministérios (escalas), cada ministério tem um líder e há alguém que cuida de cada líder, no modelo que Jetro aconselhou a Moisés (Êxodo 18:25)." **Vale.** O nome do cargo de quem cuida dos líderes de ministério continua aberto. Ver [[Pastor de Rede]] e [[Modelo Jetro]].
- **Site.** "Para refinar o site, usar as skills do open-design (github.com/nexu-io/open-design)." **Vale.** A ordem das skills que o registro sugere é recomendação (proposta, a confirmar). Ver [[Open Design]] e [[Site Boas Novas]].
- **Não construir.** "Ainda não construir nada. Por enquanto, só recomendar como tudo vai ser construído." **Vale.**

**3. As respostas sobre ministérios e escalas** (registro, seção "Ministérios (escalas)", no mesmo commit; o contexto as repete em "Escalas: respostas do Yan (25/11)"). Todas **valem**:
- "quem manda em tudo são os Pastores Presidentes, que podem autorizar um secretário". O que o secretário pode fazer "Fica em branco".
- "a montagem das escalas fica com a liderança de cada ministério (exemplo: o Staff, cuja líder é a Uleica)".
- "o pedaço pode ser ministério e unidade juntos".
- "a escala do altar é um pedaço só, de quem cuida só do altar". Em qual ministério ele fica continua aberto.
- "um ministério pode ser liderado por um casal".
- "o líder do ministério coloca as pessoas na equipe".
- "tudo fica dentro do app, só com cadastro: quem está no Staff vê as escalas do Staff"; e "nada fica aberto sem login".
- Nesse commit, a troca ainda era pergunta: "a troca é direta ou precisa de aprovação?" (pergunta 4 das escalas).
- Ver [[Escalas]], [[Staff]], [[Líder de ministério]] e [[Unidades]].

**4. Kids com inspiração no My Kids** (commit 7eb528b).
- "O Yan pediu para usar o My Kids como inspiração e trazer isso para dentro do app. Ainda não construir."
- **Vale.** A lista do que trazer e os cuidados com os dados das crianças são recomendação (proposta, a confirmar). Ver [[My Kids]], [[Kids]] e [[Kids no app]].

**5. A troca direta e o pedido de substituição** (commit 066cb72, "Registra a troca direta e o pedido de substituição nas escalas").
- "A troca de escala é direta por enquanto, sem aprovação do líder."
- "Também entra o pedido de substituição: quem não puder servir no dia que confirmou pede a outro membro que serve na igreja para ficar no lugar."
- **Vale.** Responde à parte da troca da pergunta 4; o resto dela continua aberto.
- "Ainda é proposta, a confirmar: o substituto ser da mesma equipe (quem serve no altar substitui no altar)."

**6. O contexto da conversa é guardado** (commit 6f79ee4, "Guarda o contexto da conversa para outras sessões"). Não traz decisão nova: junta as anteriores "para quem não viu a conversa (outras sessões, agentes, outra IA)" (abertura do contexto da conversa).

**7. A proposta do Staff chega e conflita com a troca direta** (commit 48b8902).
- A equipe pede "que a liderança aprove ou recuse a troca (item 59)" e que "nada mude depois de fechada a escala sem autorização (item 9)". O registro anota: "Isso conflita com a troca direta que o Yan decidiu."
- **O meio-termo registrado** (proposta, a confirmar): "até a escala ser publicada, a troca é direta, entre voluntários habilitados e sem conflito de horário, e o líder é avisado; depois de publicada, a troca precisa de aprovação." E: "Ainda falta o Yan confirmar."
- **Também propostos** (proposta, a confirmar): lembrete primeiro pelo aviso do app e depois pelo WhatsApp, "com consentimento e saída fácil"; as fases 1 e 2 das escalas; "nada de ranking público de frequência".
- Ver [[Proposta do Staff]] e [[Escalas]].

**8. O Voluts** (commit be1ca97).
- O Yan informou que o Staff usa o Voluts. Não é decisão; é informação.
- O registro tira dos problemas do Voluts três regras para o app novo: "a escala nunca inclui uma data bloqueada ou não marcada pelo voluntário"; "cada marcação é gravada na hora"; "toda mudança fica registrada com quem fez" (proposta, a confirmar).
- "O que fica fora por enquanto: a parte musical (cifras e ensaios)." O registro não diz que essa escolha foi do Yan (proposta, a confirmar).
- Ver [[Voluts]].

**9. Protótipo versão 4 e a pausa** (commit 6ca5779, "Memória: mais notas e o protótipo com as escalas (pausa)").
- O commit guarda "a versão 4 do protótipo, com a fase 1 das escalas do Staff".
- **O protótipo já usa o meio-termo da troca** (proposta, a confirmar), nestas frases, que continuam na versão 5 (`docs/_trabalho/prototipo/prototipo-boasnovas.html`):
  - "Troca: antes de a escala ser publicada, é direta; depois de publicada, a liderança aprova." (etapa "minha escala")
  - "Depois de publicada, a escala trava: troca só com aprovação, e toda mudança fica registrada com quem fez." (etapa "montar a escala")
  - "Esta escala já foi publicada: a troca vai para a liderança aprovar." (folha "pedir substituição" da etapa "minha escala")
  - "Troca", "direta antes de publicar; aprovação depois" (tela "mapa dos processos")
- Isso não muda a decisão: até o Yan confirmar, **vale a troca direta**.
- **A pausa:** "Pausado a pedido do Yan para não passar do limite de uso". Ver [[Protótipo]] e [[Método de trabalho]].

**O que foi explicado, mas não decidido.** O Epicentro trava a entrada nas escalas ou só avisa? "Explicado ao Yan em 25/11." A recomendação é "no lançamento, só avisar e marcar de uma vez quem já serve hoje" e "Decidir depois se vira trava" (registro de 25/11/2026; proposta, a confirmar). Ver [[06 Epicentro]].

## Depois de 25/11/2026

- As fontes não registram nenhuma decisão nova até 16/12/2026.
- Em 16/12/2026 o trabalho foi retomado para terminar esta memória.
- No mesmo dia, o protótipo chegou à versão 5 (commit 7b32031, "Protótipo v5: capa de apresentação e para que serve cada tela"), feita "Para apresentar à liderança sem precisar explicar o jeito de usar", e foi publicada no mesmo link, aberto a qualquer pessoa que o tenha. Ela aplica uma decisão antiga: "home church passa a usar a regra das 3 visitas seguidas (25/11)". Não traz decisão nova. Ver [[Protótipo]].
- Ainda em 16/12/2026, dois ajustes no protótipo (commits ea9ff7f e 90cec68): a regra das 3 visitas seguidas em todas as telas de home church; o cadastro descrito em 4 passos (e-mail, WhatsApp, o código e como a pessoa chegou na igreja), que as telas já tinham; e, ao aprovar um pedido, a mensagem "Pedido de [nome] aprovado. Depois de 3 visitas seguidas, vira participante da HC Buritis.". Também não trazem decisão nova.

## O que foi substituído

| Antes | Depois | Quando | De onde |
|---|---|---|---|
| 2 visitas para virar participante | 3 visitas seguidas | 25/11/2026 | registro, "Decisões do Yan"; contexto, "Home church" |
| "Kelly" | Pra. Kelle | 25/11/2026 | registro, "Decisões do Yan" |
| o que o Yan escreveu de memória | as apostilas, quando discordam | 25/11/2026 | registro, "Decisões do Yan" |
| escala como ferramenta de bastidor, com atalho no App BNC | tudo dentro do app, só com cadastro | 25/11/2026 | referência visual (23/11/2026) e contexto |
| um sistema só de escalas, sem o App BNC | a reconstrução do app inteiro e do site | até 25/11/2026 | `SPEC.md` e contexto |
| voluntário sem senha, por link | "nada fica aberto sem login"; um login só para todos | 25/11/2026 | `SPEC.md`, registro e contexto |
| o altar como ministério | o altar como pedaço de um ministério | 25/11/2026 | `SPEC.md` e contexto |
| troca aceita por outro voluntário e resolvida pelo líder | troca direta por enquanto, com pedido de substituição | 25/11/2026 | `SPEC.md` e registro |
| código começado (commits "WIP"; a parte dos agentes ficou na branch `wip/escalas-agentes`, "para reaproveitar depois, se o plano novo pedir") | "Ainda não construir nada" | 25/11/2026 | git e registro |

**Já aplicado no protótipo.** A versão 5 passou o plano de construção e parte das telas para "3 visitas seguidas", e o ajuste do mesmo dia (commit ea9ff7f) trocou as frases que ainda diziam "2 visitas" (por exemplo, "Quem é novo passa pela aprovação do líder. Depois de 2 visitas, o check-in é direto." virou "Quem é novo passa pela aprovação do líder. Depois de 3 visitas seguidas, o check-in é direto."). Juntar o check-in direto e a virada para participante na 3ª visita, como a lista de presença agora mostra ("Depois de 3 visitas seguidas confirmadas, a pessoa vira participante e faz check-in direto."), é proposta, a confirmar. O mapa dos processos ainda diz "Check-in direto", "a partir da 3ª visita", enquanto as outras telas liberam o check-in direto depois da 3ª. Ver [[Regras das home churches]] e [[Home churches no app]].

## O que ainda espera o Yan

- Se aceita o meio-termo da troca, e se o substituto precisa ser da mesma equipe.
- Se o Epicentro trava a entrada nas escalas ou só avisa.
- O nome do cargo de quem cuida dos líderes de ministério: "o Yan vai buscar essa informação".
- O que o secretário dos pastores pode fazer.
- Em qual ministério fica a escala do altar.
- As perguntas 3 e 4 das escalas.
- O que a liderança decidir ao ver a versão 5 do protótipo, feita "Para apresentar à liderança": entra aqui com data e palavras de quem decidiu.
- A lista completa, por tema, está em [[Perguntas abertas]].

## Ligações

- [[Perguntas abertas]]: o que ainda não foi decidido.
- [[Fontes]]: de onde vem cada decisão e qual fonte vale mais.
- [[Método de trabalho]]: o método que o Yan mandou seguir e o estado do código.
- [[Escalas]], [[Staff]], [[Escala do altar]] e [[Líder de ministério]]: as decisões sobre as escalas.
- [[Proposta do Staff]] e [[Voluts]]: o pedido da equipe e a ferramenta de hoje.
- [[Regras das home churches]] e [[Home churches no app]]: as 3 visitas.
- [[Pastores Presidentes]], [[Pastor de Rede]], [[Modelo Jetro]] e [[Moderação do app]]: quem manda e quem cuida de quem.
- [[Kids]], [[Kids no app]] e [[My Kids]]: o pedido do Kids.
- [[Protótipo]], [[App Boas Novas]], [[Site Boas Novas]] e [[Open Design]]: onde as decisões aparecem.
- [[App atual (InChurch)]], [[Perfis e permissões]] e [[VAI DE LOKAL - mapa por perfil]]: o app de hoje e o modelo de acessos.
- [[06 Epicentro]]: a pergunta explicada, mas não decidida.

## Fontes

- `docs/_trabalho/contexto-da-conversa.md`: "Quem e o quê" (o Yan, o começo pelo altar, o app inteiro, Replit, fase 1); "Decisões de produto" (login, acessos, hierarquia, home church, Kids, eventos pagos, fluxograma, escala, respostas do Yan de 25/11); "Regras de trabalho"; a regra "vale o mais novo".
- `docs/_trabalho/registro-25-11-2026.md`: "Decisões do Yan (25/11/2026)"; "Ministérios (escalas)"; "Ainda abertas"; "Proposta do Staff para as escalas"; "Voluts"; "Kids: inspiração no My Kids"; "Skills do open-design".
- Histórico do git (`git log --all`), mensagens dos commits aa60890, f718cb6, fe54cbb, 5e4c61e, c10c959 ("guarde isso aí, mas ainda não construa nada"), 7eb528b, 066cb72, 6f79ee4, 48b8902, be1ca97 e 6ca5779. A primeira versão do registro (commit c10c959) ainda trazia a troca como pergunta.
- `SPEC.md`: seção 1 (produto, pessoas e escopo; "Fora: ...") e seção 3 (troca e dados iniciais do altar).
- `docs/marca/referencia-visual-boas-novas.html`: o "Caminho sugerido" na parte sobre o app que já existe (coleta de 23/11/2026).
- `docs/_trabalho/prototipo/prototipo-boasnovas.html` (versão 5 com os ajustes de 16/12/2026, proposta): etapas "minha escala" e "montar a escala", folha "pedir substituição" e tela "mapa dos processos" (troca); tela "ordem de construção" (plano, com "3 visitas seguidas"); telas de home church (3 visitas seguidas).
- Mensagens dos commits 7b32031 (versão 5 do protótipo), ea9ff7f e 90cec68 (ajustes), todos de 16/12/2026; diferenças entre a versão 4 (commit 6ca5779) e a atual.
- Consulta ao artefato publicado em 16/12/2026: o link está aberto a qualquer pessoa que o tenha.
- `docs/_trabalho/workflows/wf_bb305543-d07-journal.jsonl`: rascunhos de perfis ainda com "Kelly".
- Lista geral das fontes: [[Fontes]].
