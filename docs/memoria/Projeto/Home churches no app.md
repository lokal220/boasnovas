---
tipo: projeto
tags:
  - projeto
  - home-church
  - app
  - mapa
  - check-in
  - presenca
  - relatorios
status: confirmado
atualizado: 2026-12-16
fontes:
  - "contexto-da-conversa (Quem e o quê; Decisões de produto: home church)"
  - "registro-25-11-2026 (Decisões do Yan: 3 visitas; Hierarquia da rede; Regras das home churches)"
  - "apostila Ekballo 2026-1, p. 20, 28, 29, 57 e 61 impressas"
  - "protótipo publicado, versão 4 (etapas 5 a 7, telas de home church, moderação, site, mapa dos processos e plano)"
---

# Home churches no app

O app novo vai ter as home churches com mapa e check-in. Está decidido: uma home church por líder; o endereço vira um pino no mapa; qualquer pessoa pode pedir para participar, e o líder aprova; depois de 3 visitas seguidas, a pessoa vira participante; e a home church pode ter Líder e Anfitrião. A apostila Ekballo também espera coisas do app: o cadastro completo de cada participante, a troca de "Visitantes para Participantes" e o "controle geral" da Coordenação de Home Churches. O [[Protótipo]] já mostra o caminho inteiro: achar no mapa, pedir, ser aprovado, marcar "Estou aqui" e a lista de presença do líder. Mas ele ainda usa a regra antiga de 2 visitas e não tem tela de relatório. Tudo o que está no protótipo é proposta, a confirmar.

## O que está decidido

| Assunto | Decisão | De onde |
|---|---|---|
| Módulo | "home churches, com mapa e check-in" | contexto, "Quem e o quê" |
| Quantas | "uma por líder" | contexto |
| Mapa | "o endereço vira um pino no mapa" | contexto |
| Entrar | "qualquer pessoa pode pedir para participar"; "o líder aprova" | contexto |
| Virar participante | "depois de 3 visitas seguidas a pessoa vira participante (decisão de 25/11, que substitui as 2 visitas de antes)" | contexto e registro |
| Papéis | "pode ter Líder e Anfitrião" | contexto |
| Função no app | "líder de home church" é uma das funções que a moderação liga | contexto |

Ver [[Regras das home churches]] e [[Decisões]].

## O que a apostila Ekballo pede do app

- **De visitante a participante:** "Visitantes tornam-se membros da Home Church e são incluídos no grupo de WhatsApp após 3 visitas seguidas (alterar no app de Visitantes para Participantes)." (p. 57 impressa)
- **O cadastro:** "orientamos a todos os participantes que baixem o app da Boas Novas e se preencha o cadastro completo, pois é através do cadastro que o líder poderá incluir o participante como membro da Home Church, o que é muito importante para o controle geral da Coordenação de Home Churches." (p. 57 impressa). Ver [[Coordenação de Home Churches]].
- **As faltas:** quem se ausenta "por 3 semanas seguidas sem justificativa plausível ou sem retorno ao líder, deverá ser desativado do grupo, mas não necessariamente da célula". Para voltar, "Tendo frequência como de um novo membro e desejar, poderá retornar ao grupo." (p. 57 impressa)
- **Nos avisos da semana:** o líder deve incentivar o aplicativo oficial, porque "por meio dele é possível acompanhar agendas, inscrições, conteúdos, comunicados e outras informações importantes" (p. 29 impressa).
- **Os relatórios:** o Secretário é "responsável por preencher os relatórios da Home Church" (p. 20 impressa); o Líder se compromete a "Atualizar os Relatórios da Home Church semanalmente" (p. 28 impressa); e o Discipulador faz "relatório mensal ao Ministro" (registro de 25/11/2026).
- **O checklist do líder** (p. 61 impressa): na véspera, mandar mensagem aos contatos enviados pela Consolidação e puxar a lista de presença no grupo; no dia, tirar a foto oficial; no dia seguinte, fazer o relatório e mandar mensagem a quem faltou. Ver [[Checklist do líder]].

## O caminho no protótipo (proposta, a confirmar)

1. **Achar no mapa** (etapa 5; linhas 1135-1142):
   - busca por bairro ou endereço, botão de usar a localização do celular e filtros "Perto de mim", Segunda, Terça, Quinta, Sexta e Sábado;
   - "perto de você", com as 7 home churches de exemplo, cada uma com distância, dia, hora, líderes e quantas pessoas;
   - "No mapa aparece só a região: a home church acontece na casa de alguém.";
   - "Tocar no ponto só mostra o cartão. Entrar é sempre um botão com o verbo escrito."
2. **Ver a home church** (linhas 1144-1155): líderes; anfitriões, "a home church acontece na casa deles"; "Louvor, palavra e comunhão. Crianças são bem-vindas."; o bairro e o aviso "O endereço completo aparece quando você entrar."; os participantes; botão de compartilhar.
3. **Pedir para participar:** o botão "Quero participar" manda o pedido: "O Rafael aprova pelo app e você recebe um aviso. Aprovado, o endereço completo aparece." Embaixo do botão: "Quem é novo passa pela aprovação do líder." (linhas 1154-1155 e 1719)
4. **Aprovado:** "O Rafael aprovou seu pedido. O endereço completo já aparece." (linha 1720)
5. **Minha home church** (etapa 6; linhas 1157-1168):
   - no dia, "hoje tem célula", com a hora, o endereço e o botão "Estou aqui";
   - nas primeiras visitas, "presença enviada", "aguardando o líder"; depois, "presença marcada";
   - um contador de visitas, que libera o "check-in direto";
   - os líderes ("chame pelo WhatsApp"), os próximos encontros e "quem participa";
   - "Sair da home church": "Você pode voltar quando quiser. O líder fica sabendo."
6. **O líder** (etapa 7; linhas 1170-1178):
   - um resumo com a média de presença ("de média nas últimas 4 terças", no exemplo de uma home church de terça) e o número de participantes;
   - a lista de presença do dia, aberta ou encerrada: "Quem chega toca em 'Estou aqui'.";
   - os "pedidos para participar", com o botão "Aceitar";
   - os participantes, com a última presença de cada um.
7. **A lista de presença** (linhas 1180-1185): quem marcou "Estou aqui" e a hora; o botão "Marcar" para quem não marcou; as "primeiras visitas", que o líder confirma; e "Encerrar lista". "O líder também marca quem esqueceu o celular."
8. **Editar a home church** (linhas 1187-1195): nome, dia, horário, "Na minha casa" ou "Casa de anfitrião", os anfitriões ("Os anfitriões também veem a lista de presença da casa deles."), o endereço e o ponto no mapa. "Cada líder tem uma home church." Ao salvar: "O ponto no mapa já foi atualizado."
9. **A moderação** (linhas 1340-1343 e 1360-1362):
   - o mapa com o ponto exato e uma tabela com líderes, dia, participantes e presença média;
   - o botão "Nova home church", que "Cadastra uma home church e escolhe o líder.";
   - a pendência "2 home churches novas", para "Conferir endereço e líderes antes de aparecer no mapa".
10. **No site:** a seção "seja família conosco", com mapa, busca por bairro e "Quero participar", que leva o pedido para o app (linhas 1503-1515). Ver [[Site Boas Novas]].

O caminho no mapa dos processos: "Acha no mapa" → "Quero participar" → "Líder aprova" (decisão do líder) → "1ª e 2ª visitas", "o líder confirma a presença" → "Check-in direto", "a partir da 3ª visita" (linha 1370).

No plano de construção, as home churches são a fase 5: "Mapa, pedido com aprovação do líder, check-in direto depois de 2 visitas, anfitriões e números para a moderação." Antes, a liderança decide "A ferramenta de mapa (a mesma da Vai de Lokal?)." (linha 1383)

## O pino no mapa: região ou ponto exato

- **Decidido:** "o endereço vira um pino no mapa" (contexto da conversa).
- **No protótipo** (proposta, a confirmar): quem procura vê só a região; o endereço completo aparece depois da aprovação; e "A moderação vê o ponto exato; as pessoas veem só a região." (linha 1362). Ao editar: "No mapa, as pessoas veem só a região. O endereço completo aparece para quem for aprovado." (linha 1192)
- **No site do protótipo**, o mapa desenha só os pontos, sem o círculo da região (linhas 1064 e 1507). Ver [[Site Boas Novas]].
- **O mapa ainda é um desenho:** o protótipo usa um "Mapa ilustrativo" (linha 1055). A ferramenta de mapa de verdade está em aberto.

## As visitas e o check-in: o que precisa mudar

1. **2 ou 3 visitas.** O protótipo diz "Nas 2 primeiras visitas, a presença vai para o líder confirmar." e "Depois de 2 visitas, o 'Estou aqui' é direto, sem esperar o líder." (linha 1015). A decisão de 25/11/2026 é de 3 visitas seguidas, a regra da apostila.
2. **Dois momentos ou um.** No protótipo, as visitas liberam o check-in direto. Na apostila, as 3 visitas seguidas fazem a pessoa virar participante e entrar no grupo do WhatsApp. Juntar os dois na 3ª visita é proposta, a confirmar (nota [[Regras das home churches]]).
3. **"Seguidas".** O contador do protótipo conta visitas ("de 2 visitas"), sem dizer se precisam ser seguidas.
4. **Quando a pessoa "participa".** No protótipo, ao aceitar o pedido, o líder vê "[nome] agora participa da HC Buritis." (linha 1725). Pela apostila, o visitante vira participante só depois das 3 visitas seguidas.
5. **As faltas.** O protótipo mostra a última presença de cada um, mas não avisa as 3 semanas seguidas de ausência.

## Relatórios

- **O que a apostila pede:** relatório semanal da home church (Secretário e Líder) e relatório mensal do Discipulador ao Ministro. Ver [[Secretário de Home Church]] e [[Discipulador]].
- **O que o protótipo tem:** a média de presença dos últimos 4 encontros para o líder; a presença média por home church para a moderação; e, nos números de exemplo do painel, "42 home churches; 31 marcaram presença esta semana" (linha 1343).
- **O que o protótipo não tem:** uma tela de relatório, a foto oficial, a mensagem para quem faltou e os contatos enviados pela Consolidação. Ver [[Checklist do líder]] e [[Consolidação]].

## Os papéis da home church no app

- **Líder de Home Church:** conta comum com a função ligada pela moderação; no protótipo, "para quem passou pelo Ekballo" (linha 1016). O registro de 25/11/2026 lista mais requisitos para ser líder. Ver [[Líder de Home Church]] e [[Perfis e permissões]].
- **Anfitrião:** aparece nos dados da home church e vê a lista de presença da casa dele. Ver [[Anfitrião]].
- **Líder em Treinamento e Secretário:** existem dentro de cada home church (registro de 25/11/2026), mas não têm função no protótipo. Ver [[Líder em Treinamento]].
- **Discipulador, Ministro, Pastor de Rede e Coordenação:** não aparecem no protótipo. Ver [[Hierarquia da rede]].
- **Os tipos** (masculina, feminina, mista e encontro online) não aparecem no protótipo. Ver [[Tipos de home church]].

## O que as fontes não dizem

- qual ferramenta de mapa vai ser usada;
- se quem não tem conta pode pedir para participar, ou se precisa criar a conta antes (no site do protótipo, o pedido vai pelo app);
- como uma home church online aparece no mapa;
- quem cadastra uma home church nova: no protótipo, a moderação "escolhe o líder", e o líder edita a dele;
- o que vai dentro do relatório semanal;
- como a multiplicação aparece no app. Ver [[Multiplicação]].

## Aberto

1. Atualizar o protótipo para 3 visitas seguidas, e decidir se o check-in direto e o virar participante acontecem juntos.
2. Se o app avisa as 3 semanas seguidas de ausência, e para quem.
3. Onde fica o relatório semanal, quem preenche (Líder ou Secretário) e quem lê.
4. Se o Secretário e o Líder em Treinamento ganham função no app.
5. A ferramenta de mapa ("a mesma da Vai de Lokal?").
6. O que a Coordenação de Home Churches vê no app.
7. Se o mapa do site mostra só a região, como o do app.

Essas perguntas também estão em [[Perguntas abertas]].

## Ligações

- [[Home churches]] e [[01 Home Church]]: o que é uma home church e o primeiro passo da Jornada.
- [[Regras das home churches]] e [[Checklist do líder]]: as 3 visitas, as faltas, o cadastro e a rotina do líder.
- [[Líder de Home Church]], [[Anfitrião]], [[Secretário de Home Church]] e [[Líder em Treinamento]]: os papéis dentro da home church.
- [[Coordenação de Home Churches]], [[Discipulador]] e [[Hierarquia da rede]]: quem acompanha os relatórios.
- [[Consolidação]]: os contatos que chegam ao líder.
- [[Perfis e permissões]] e [[Moderação do app]]: quem liga a função e quem vê o endereço.
- [[Protótipo]], [[App Boas Novas]] e [[Site Boas Novas]]: onde tudo isso aparece.
- [[App atual (InChurch)]]: o botão "Home Church" do app de hoje.
- [[Decisões]] e [[Perguntas abertas]].

## Fontes

- `docs/_trabalho/contexto-da-conversa.md`: "Quem e o quê" (home churches com mapa e check-in); "Decisões de produto" (home church, funções).
- `docs/_trabalho/registro-25-11-2026.md`: "Decisões do Yan" (3 visitas no lugar de 2); "Hierarquia da rede" (relatório mensal do Discipulador, papéis dentro da home church, requisitos do líder, tipos); "Regras das home churches".
- `docs/_trabalho/ekballo/apostila-ekballo-2026-1.txt`: p. 20 impressa (Secretário), p. 28 (compromissos do Líder), p. 29 (avisos e o app), p. 57 (regras: 3 visitas, 3 semanas, cadastro no app), p. 61 (anexo I, checklist).
- `docs/_trabalho/prototipo/prototipo-boasnovas.html` (proposta):
  - linhas 1014-1016: etapas 5 a 7;
  - linhas 1055 e 1064: o mapa ilustrativo e o círculo da região;
  - linhas 1135-1195: mapa, detalhe, minha home church, líder, presença e editar;
  - linhas 1340-1343 e 1360-1362: painel e home churches da moderação;
  - linhas 1370 e 1383: mapa dos processos e plano;
  - linhas 1503-1515: a seção do site;
  - linhas 1719-1727: o que cada botão faz.
- Lista geral das fontes: [[Fontes]].
