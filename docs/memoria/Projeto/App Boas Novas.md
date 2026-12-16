---
tipo: projeto
tags:
  - projeto
  - app
  - inchurch
  - login
  - modulos
  - replit
status: confirmado
atualizado: 2026-12-16
fontes:
  - "contexto-da-conversa (Quem e o quê; Decisões de produto; Regras de trabalho)"
  - "registro-25-11-2026 (Decisões do Yan; Kids; Voluts; Ainda abertas)"
  - "protótipo publicado, versão 5 de 16/12/2026 (telas do app, mapa dos processos e ordem de construção)"
  - "referência visual oficial (sobre o app que já existe)"
  - "apostila Ekballo 2026-1, p. 29 e 57 impressas"
  - "SPEC.md (primeiro desenho do sistema de escalas)"
  - "skill metodo-lokal (Dinheiro; Mensagem automática)"
---

# App Boas Novas

O App Boas Novas é o app novo da Boas Novas Church, que vai substituir o app de hoje, o App BNC, feito na plataforma InChurch. O projeto começou como a escala dos homens do altar e virou "a reconstrução de todas as abas do app atual da igreja (App BNC, da plataforma InChurch), mais módulos novos": hierarquia e acessos, escalas, kids, home churches com mapa, agenda e palavras, pedidos de oração, unidades, contribua, eventos pagos, Jornada BN e o site da igreja. Já está decidido que haverá um login só para todos, com e-mail e WhatsApp e código no WhatsApp, e dois níveis de acesso, moderação e conta comum, com funções ligadas pela moderação. As telas existem só no [[Protótipo]] e são proposta. Em 25/11/2026 o Yan pediu: "Ainda não construir nada. Por enquanto, só recomendar como tudo vai ser construído."

## De onde veio

- **O começo:** "O projeto começou como a escala dos homens que servem no altar, que hoje é uma lista no WhatsApp. Virou a reconstrução de todas as abas do app atual da igreja (App BNC, da plataforma InChurch), mais módulos novos" (contexto da conversa). Ver [[Escala do altar]].
- **O app de hoje:** a referência visual diz que "A igreja já tem um app de membros (App Boas Novas Church, plataforma InChurch)" e que "O link da bio aponta para o App Boas Novas Church". A apostila Ekballo pede ao líder de home church "incentivar todos a utilizarem o aplicativo oficial da igreja", por onde "é possível acompanhar agendas, inscrições, conteúdos, comunicados e outras informações importantes" (p. 29 impressa). Ver [[App atual (InChurch)]].
- **A primeira ideia, superada:** em 23/11/2026, a referência visual sugeria "o sistema de escala como ferramenta de bastidor para voluntários e líderes (app web instalável), com um atalho 'servir' no App BNC". Em 25/11/2026 ficou decidido que "tudo fica dentro do app, só com cadastro" (contexto da conversa). Vale o mais novo.
- **O primeiro código:** o `SPEC.md` descreve um sistema só de escalas, com o altar como primeiro ministério, e deixa de fora "notificações automáticas (push/WhatsApp API), pagamentos, integração com o App BNC (InChurch)". O repositório já tem o começo desse código. As decisões de 25/11/2026 mudaram partes dele (ver "Discordâncias entre as fontes").
- **Onde vai ser construído:** "**Repositório:** lokal220/boasnovas, privado. O app vai ser construído no Replit, seguindo a skill metodo-lokal" (contexto da conversa). Ver [[Método de trabalho]].

## O nome

- O app de hoje aparece como "App BNC" (contexto da conversa; destaques do Instagram, segundo a referência visual) e como "App Boas Novas Church" (referência visual; apostila Ekballo, p. 57 impressa).
- No site do protótipo, a seção do app se chama "app boas novas" (seção "baixe o aplicativo" do site).
- As fontes não dão um nome oficial para o app novo. "App Boas Novas" é o nome usado nesta memória.

## O que está decidido

| Assunto | Decisão | De onde |
|---|---|---|
| O que o app faz | reconstrói "todas as abas do app atual" e acrescenta módulos novos | contexto |
| Login | "Um login só para todos: e-mail e WhatsApp, com código no WhatsApp." | contexto |
| Níveis | "Dois níveis de acesso: moderação e conta comum." A moderação liga funções: "líder de home church, líder de escala, equipe do kids, intercessão e comunicação." | contexto |
| Quem é a moderação | "Os pastores presidentes são a moderação e podem autorizar um secretário." | contexto |
| Como o acesso funciona | "poucos papéis, uma lista do que cada um pode, e o servidor decide o que cada um vê pelo login" | contexto |
| Escalas | "tudo fica dentro do app, só com cadastro"; "nada fica aberto sem login" | contexto e registro |
| Home church | uma por líder; endereço vira pino no mapa; qualquer pessoa pede para participar; o líder aprova; 3 visitas seguidas para virar participante; Líder e Anfitrião | contexto e registro |
| Kids | "etiqueta na impressora de etiquetas, controle dos pais e retirada"; o [[My Kids]] serve de inspiração | contexto |
| Eventos pagos | "Pix confirmado pelo banco, ingresso com QR" | contexto |
| Fluxograma | "mostra onde entra cada processo, inclusive os eventos pagos" | contexto |
| Jornada BN | membro no Batismo (passo 4), com pelo menos 3 meses de igreja | contexto |
| Fase 1 | "só o protótipo visual clicável, sem nada conectado ('o fundamento da casa')" | contexto |
| Construir | "Ainda não construir nada." | registro |

Ver [[Decisões]].

## Os módulos

O que cada módulo tem no protótipo é proposta, a confirmar.

| Módulo | No protótipo | Nota |
|---|---|---|
| Hierarquia e acessos | conta única, perfil com "suas funções", telas da moderação no computador e registro de acessos | [[Perfis e permissões]], [[Moderação do app]] |
| Escalas | disponibilidade do mês, minha escala, montar a escala, publicar e travar, substituição, frequência sem ranking | [[Escalas]], [[Staff]] |
| Kids | check-in pelos pais, código de retirada, balcão com etiquetas, registro de entrega | [[Kids no app]] |
| Home churches | mapa por região, pedido para participar, aprovação do líder, "Estou aqui", lista de presença | [[Home churches no app]] |
| Agenda | "Cultos fixos, cursos e eventos num lugar só."; filtros Tudo, Cultos, Cursos e Eventos; adicionar à agenda do celular e compartilhar | [[Cultos e agenda]] |
| Palavras | pregação em destaque, mais vistas, filtros (Domingo, Quarta profética, Fornalha) e aviso do "ao vivo" | "Os vídeos vêm do canal da igreja." |
| Eventos pagos | inscrição, Pix, confirmação do banco e ingresso com QR | [[05 Encontro com Deus]], [[Sub-marcas e eventos]] |
| Pedidos de oração | pedido com ou sem nome, contador de quantos oraram, fila da intercessão com "Orei" | [[Intercessão]] |
| Contribua | Pix da igreja; "nenhum pagamento passa pelo app" nesta primeira fase | |
| Unidades | a BN Estoril com endereço e horários; "A moderação cadastra cada unidade com endereço e horários, e ela aparece no mapa." | [[Unidades]] |
| Jornada BN | os 12 passos com as cores da arte; "você está aqui"; o que falta para virar membro | [[Jornada BN]], [[04 Batismo]] |
| Site da igreja | a primeira etapa do protótipo | [[Site Boas Novas]] |
| O resto do app atual | trilhas, bíblia, BN Culture, leituras, testemunhos, ao vivo, downloads e contato, no menu "Mais" | [[App atual (InChurch)]] |

## A conta única

**Decidido:** "Um login só para todos: e-mail e WhatsApp, com código no WhatsApp." (contexto da conversa)

**No protótipo** (proposta, a confirmar; etapa "entrar no app"):
- A abertura diz "Agenda, palavras, home churches, escalas e kids num app só.", com os botões "Criar minha conta" e "Já tenho conta".
- O cadastro tem uma pergunta por tela, "pensando em quem tem pouca familiaridade com celular". A etapa resume: "Cadastro em 4 passos curtos: e-mail, WhatsApp, o código que chega no WhatsApp e como a pessoa chegou na igreja."
  1. o e-mail ("Uma conta só serve para tudo: membro, líder ou moderação.");
  2. o WhatsApp ("Mandamos um código pelo WhatsApp para confirmar que é você. Avisos da escala e da home church também chegam por lá.");
  3. o código de 6 dígitos que chegou no WhatsApp;
  4. "como você chegou na boas novas?": "É minha primeira vez" (começa como visitante), "Já frequento os cultos" (começa na Jornada BN) ou "Já sou membro" ("A moderação confirma.").
- O mesmo login serve para todos. O que muda são as funções que a moderação liga. Ver [[Perfis e permissões]].

**Pontos de atenção:**
- A primeira tela do cadastro tem também o botão "Continuar com Google", que não está na decisão.
- Na versão 4, a etapa falava em "3 passos curtos", e as telas contavam quatro. A versão 5 corrigiu para os 4 passos.

## Como o app se organiza (protótipo, proposta)

- **Barra de baixo:** Home, Palavras, Agenda, Home church e Mais. A etapa "home" avisa a mudança: "Proposta: a barra de baixo troca 'Contribua' por 'Home church'. O Contribua vai para os atalhos e para o Mais."
- **Home:**
  - saudação e data;
  - atalhos em círculo, que "seguem o estilo dos destaques do Instagram da igreja": Home church, Escala, Kids, Oração, Jornada e Contribua;
  - um cartão para cada função da pessoa;
  - o culto do dia, com "Como chegar";
  - "seus próximos dias" (escala, home church, evento);
  - para quem ainda não é membro, o passo da Jornada;
  - "sua semana na bn": Tarde da benção (terça, 14h), Quarta profética (quarta, 19h30), Fornalha (sábado, 20h) e domingo (10h, 17h e 19h30).
- **Mais:** o perfil, com "nível moderador" ou "conta comum"; "suas funções", "ligadas pela moderação"; um menu com Trilhas, Kids, Bíblia, BN Culture, Leituras, Home church, Pedidos de oração, Testemunhos, Ao vivo, Meus ingressos, Jornada BN, Downloads, Unidades e Contato; e Tema e aparência, Avisos, Privacidade e Sair (tela "Mais"). Os itens que não têm tela no protótipo avisam: "mesma função do app atual, com a nova identidade."
- **Avisos:** uma lista com o sino na home, por exemplo "Escala de domingo" ("Recepção · Dom | 10h · aguardando você") e "12 pessoas oraram pelo seu pedido" (tela de avisos).
- **Moderação:** no computador, com menu lateral. Ver [[Moderação do app]].

## Dinheiro, prova e mensagens

**Decidido:** eventos pagos com "Pix confirmado pelo banco, ingresso com QR" (contexto da conversa).

**No protótipo** (proposta, a confirmar):
- **Eventos pagos:** "O pagamento é por Pix e só vale quando o banco confirma: a tela nunca decide sozinha que está pago." (etapa "eventos pagos"). Na inscrição: "Sua inscrição é confirmada quando o banco avisa que o Pix caiu. Pode fechar o app: o aviso chega mesmo assim." No ingresso: "Mostre este QR na chegada." e "o comprovante fica guardado na sua conta". O valor de R$ 120,00 é de exemplo: "A igreja define o valor de cada evento." (telas de inscrição e de ingresso)
- **Contribua:** "Nesta primeira fase, nenhum pagamento passa pelo app: o Pix vai direto para a conta da igreja." O QR é de exemplo: "A chave oficial entra na versão final." (etapa e tela "contribua")
- **Prova que não se apaga:** a entrega das crianças no Kids e o registro de acessos da moderação.
- **Mensagens:** "mensagem automática só sai com autorização da pessoa" (tela "mapa dos processos"). Nas escalas, o aviso vai "no app; WhatsApp depois" (mesma tela, processo das escalas).
- **As regras do método** valem para tudo isso: "'Pago' é fato, não estimativa: nada devido E o comprovante existe."; a rotina que manda WhatsApp ou e-mail sozinha só liga no app publicado; e "Mensagem que não é aviso de serviço precisa de consentimento e saída registrados." (skill metodo-lokal, seções "Dinheiro", "Mensagem automática"). Ver [[Método de trabalho]].

## A ordem de construção (proposta, a confirmar)

O protótipo propõe oito fases, cada uma "uma entrega pequena e completa, construída, testada e publicada antes da próxima": fundamento visual, base (conta única, moderador e funções), escalas, kids, home churches, agenda com palavras e eventos pagos, pedidos de oração e, por último, unidades, contribua e o resto do app atual. A tabela completa, com o que a liderança decide antes de cada fase, está em [[Protótipo]].

## As regras de trabalho

Do contexto da conversa ("Regras de trabalho (skill metodo-lokal)"):
- "A IA não publica o app nem mexe no banco. Quem roda o `db:push` é o dono."
- "Prévia visual aprovada antes de qualquer código. Um commit por entrega. No ambiente de nuvem, o trabalho vai numa branch com pull request."
- "Nada de emoji no que o cliente vê."
- "Toda entrega termina com a lista do que mudou e um roteiro de teste numerado."
- "Português claro, sem jargão. Nunca inventar dado. Opinião honesta."

Ver [[Método de trabalho]].

## Discordâncias entre as fontes

- **Quem entra nas escalas.** O `SPEC.md` deixa o voluntário entrar "sem senha", pelo link do grupo ou por um link pessoal, e só o líder e o admin com login e senha. As decisões de 25/11/2026 pedem um login só para todos e nada aberto sem login. Vale o mais novo. Os rascunhos de perfis listam o que muda no código. Ver [[Perfis e permissões]].
- **Pagamento e notificações.** O `SPEC.md` deixa de fora pagamentos e notificações automáticas, porque era só o sistema de escalas. O app inteiro tem eventos pagos com Pix e avisos.
- **Loja ou app instalável.** O site do protótipo mostra os botões "App Store" e "Google Play" (seção "baixe o aplicativo"). O `SPEC.md` previa, para as escalas, um "app instalável (PWA)", que se instala pelo navegador. As fontes não dizem qual dos dois caminhos o app novo segue.
- **Os dias de culto.** O `SPEC.md` usa a bio do Instagram: "Dom 10h, 17h e 19h30 | Terça 14h | Quarta 19h30". O protótipo acrescenta a Fornalha no sábado, às 20h, tirada dos prints do app atual. Ver [[Cultos e agenda]].
- **Os vídeos.** A etapa "palavras" diz "Os vídeos vêm do canal da igreja.", mas a tela "ordem de construção" deixa para a liderança decidir "de onde vêm os vídeos" (fase 6).

## O que as fontes não dizem

- o nome oficial do app novo;
- quando ele substitui o atual (o plano deixa essa decisão para a liderança: "Quando o app novo substitui o atual.");
- se os cadastros, inscrições e histórico que estão no InChurch vêm para o app novo;
- se o app vai para as lojas ou é instalado pelo navegador;
- quem recebe o Pix dos eventos e qual é a chave oficial da igreja;
- o que acontece com o contrato da InChurch.

## Aberto

1. O nome do app novo.
2. Quando ele substitui o App BNC, e o que vem do InChurch.
3. App de loja ou instalado pelo navegador.
4. Se o login com Google entra, além de e-mail e WhatsApp.
5. Quem recebe o Pix dos eventos e de onde vêm os vídeos.
6. A ordem das fases de construção.
7. Quando começar a construir, já que em 25/11/2026 a ordem foi "Ainda não construir nada".

Essas perguntas também estão em [[Perguntas abertas]].

## Ligações

- [[App atual (InChurch)]]: o app que o novo vai substituir.
- [[Protótipo]]: as telas, as versões e a ordem de construção.
- [[Site Boas Novas]]: o site novo, que faz parte do mesmo projeto.
- [[Perfis e permissões]] e [[Moderação do app]]: login, níveis e funções.
- [[Escalas]], [[Home churches no app]] e [[Kids no app]]: os módulos que mais mudam a vida da igreja.
- [[Jornada BN]], [[Cultos e agenda]], [[Unidades]], [[Intercessão]] e [[05 Encontro com Deus]]: o que os outros módulos mostram.
- [[My Kids]] e [[Voluts]]: as ferramentas de fora que o app novo quer trazer para dentro.
- [[Método de trabalho]]: como o app vai ser construído.
- [[Decisões]], [[Perguntas abertas]] e [[Fontes]].

## Fontes

- `docs/_trabalho/contexto-da-conversa.md`: "Quem e o quê" (o começo pelo altar, a reconstrução do App BNC, os módulos, o repositório, o Replit, a fase 1); "Decisões de produto" (login, níveis, funções, VAI DE LOKAL, home church, kids, eventos pagos, fluxograma, Jornada, escalas); "Regras de trabalho".
- `docs/_trabalho/registro-25-11-2026.md`: "Decisões do Yan" ("Ainda não construir nada"; 3 visitas); "Kids: inspiração no My Kids"; "Voluts".
- `docs/marca/referencia-visual-boas-novas.html`: seções "ecossistema" e "sobre o app que já existe".
- `docs/_trabalho/ekballo/apostila-ekballo-2026-1.txt`: p. 29 impressa ("incentivar todos a utilizarem o aplicativo oficial da igreja") e p. 57 impressa ("App Boas Novas Church: orientamos a todos os participantes que baixem o app").
- `docs/_trabalho/prototipo/prototipo-boasnovas.html`, versão 5 (proposta):
  - as etapas "entrar no app", "home", "agenda", "eventos pagos", "palavras", "pedidos de oração", "contribua" e "mais e funções";
  - as telas de cadastro, avisos, inscrição, ingresso, unidades e o menu "Mais";
  - as telas "mapa dos processos" e "ordem de construção";
  - a seção "app boas novas" do site.
- `SPEC.md`: seção 1 (dias fixos, pessoas, escopo, o que fica fora).
- `.claude/skills/metodo-lokal/SKILL.md`: seções "Dinheiro" e "Mensagem automática".
- Lista geral das fontes: [[Fontes]].
