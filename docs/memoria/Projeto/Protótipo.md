---
tipo: projeto
tags:
  - projeto
  - prototipo
  - app
  - site
  - fase-1
  - aprovacao
status: confirmado
atualizado: 2026-12-16
fontes:
  - "contexto-da-conversa (Quem e o quê: fase 1; Links)"
  - "registro-25-11-2026 (Decisões do Yan; Onde está cada coisa)"
  - "protótipo publicado, versão 4 (arquivo local prototipo-boasnovas.html, linhas citadas no texto)"
  - "histórico do repositório, commits c10c959 e 6ca5779 (25/11/2026)"
  - "consulta ao artefato publicado em 16/12/2026"
  - "workflows/wf_2c3ec68f-a5e-journal.jsonl (rodada de revisão parada)"
---

# Protótipo

O protótipo é a prévia clicável do site e do app novos da Boas Novas Church, feita para a liderança ver e aprovar antes de qualquer código. É a fase 1 do projeto, "o fundamento da casa": telas que respondem ao toque, com dados de exemplo e sem nada conectado. Ele está publicado em um link e tem 21 etapas, que vão do site da igreja à ordem de construção, passando pela conta única, Jornada BN, home churches, escalas, kids, eventos pagos, pedidos de oração e a área da moderação. A versão publicada hoje é a 4, de 25/11/2026, que trouxe a fase 1 das escalas pedida pelo Staff. Tudo o que aparece nele é proposta até a liderança aprovar, e algumas telas ainda mostram regras que foram trocadas depois (as 2 visitas da home church, por exemplo).

## Onde está

- **Link publicado:** https://claude.ai/artifact/DnQbJ9Lq4iPqTjoezaQFvs, com o título "Protótipo Boas Novas" (contexto da conversa, "Links"; consulta ao artefato em 16/12/2026).
- **Quem abre:** na consulta de 16/12/2026, o link estava aberto para qualquer pessoa que o tenha.
- **Arquivo local:** `docs/_trabalho/prototipo/prototipo-boasnovas.html`, um arquivo só, com as fotos do site guardadas dentro dele.
- **A versão publicada é igual à local:** em 16/12/2026 foram comparados dois trechos (a lista das etapas e o "quem somos" do site), e os dois batem com o arquivo local.

## O que é a fase 1, "o fundamento da casa"

- **O pedido do Yan:** "**Fase 1:** só o protótipo visual clicável, sem nada conectado ("o fundamento da casa"), em um link para mostrar à liderança. Padrão pedido: "nível Instagram, Google, iFood", sempre dentro da referência visual da igreja." (contexto da conversa)
- **No próprio protótipo**, o painel diz: "Protótipo navegável para a liderança ver e aprovar antes da construção. Toque em tudo: as telas respondem." E avisa: "dados de exemplo · nenhuma pessoa real" e "Nada aqui grava dados." (linhas 1688 e 1696)
- **No plano de construção** (linha 1383), a fase 1 é o "Fundamento visual": "Esta prévia: todas as telas clicáveis, sem nada conectado. A liderança vê, ajusta e aprova antes de qualquer código." O que a liderança decide antes: "Aprovar as telas e a ordem das fases."
- **Por que a prévia vem antes:** é a regra do método de trabalho. A prévia aprovada vira a especificação: "A prévia aprovada de cada tela é a especificação." (linha 1382). Ver [[Método de trabalho]].
- **O limite de 25/11/2026:** "Ainda não construir nada. Por enquanto, só recomendar como tudo vai ser construído." (registro de 25/11/2026)

## As versões

| Versão | O que as fontes dizem | De onde |
|---|---|---|
| 1 | as fontes não descrevem | — |
| 2 | publicada, "já com o site" | registro de 25/11/2026, "Onde está cada coisa" |
| versão local de 25/11 | com "missão, visão, valores e chamado no 'quem somos' do site"; "Ainda não foi publicada" naquele momento | registro de 25/11/2026 |
| 4 | "a versão 4 do protótipo, com a fase 1 das escalas do Staff"; é a publicada hoje e já inclui o "quem somos" com missão, visão, valores e chamado | commit 6ca5779; consulta ao artefato em 16/12/2026 |

As fontes não dizem se a versão local com o "quem somos" foi a 3.

**O que a versão 4 mudou nas escalas** (comparação entre os commits c10c959 e 6ca5779):
- **Antes:** a etapa "minha escala" dizia "Quem passou pelo Epicentro, o passo 6 da Jornada, pode servir nas escalas."; o botão era "Pedir troca", com o aviso "A equipe da recepção vê o pedido e quem puder assume a sua escala."; o caminho no mapa dos processos era "Fez o Epicentro" → "Líder monta" → "Convite" → "A pessoa responde" → "Lembrete" → "Serve no culto".
- **Depois:** entram o calendário de disponibilidade do mês, a sugestão de escala, a publicação que trava a escala, o pedido de substituição para quem está habilitado e livre, a aprovação da troca depois de publicada e a frequência do mês sem ranking. O caminho passa a ser "Marca a disponibilidade" → "App sugere a escala" → "Líder revisa e publica" → "Aviso e confirmação" → "Troca" → "Serve no culto".
- A etapa avisa a base: "a proposta de 105 itens do Staff. Isto é a fase 1; a parte inteligente completa vem depois." (linha 1018). Ver [[Proposta do Staff]] e [[Escalas]].

**Cuidado com as linhas citadas em outras notas:** a versão 4 acrescentou linhas no começo do arquivo. Notas escritas antes dela citam números de linha cerca de 10 abaixo dos atuais (por exemplo, as etapas do kids, que hoje estão nas linhas 1019 e 1020).

## Como ele funciona

- **Tela dividida:** à esquerda, o painel com as etapas e o "como funciona" de cada uma; no centro, o aparelho com a tela. No celular de verdade, "o app ocupa a tela e as etapas viram uma folha" (linha 7).
- **Ver o app como:** sete perfis de exemplo, todos fictícios: visitante, membro, líder de home church, líder de escala, equipe do kids, intercessão e moderação (linhas 959-967). Trocar o perfil mostra o que cada um vê. Ver [[Perfis e permissões]].
- **Área sem acesso:** quem abre uma área sem a função vê "esta área é de quem tem a função..." e "A moderação liga as funções em qualquer conta. O login continua o mesmo." (linha 1050)
- **Tema:** automático, claro ou escuro (linha 1694).
- **Navegar:** botões "Anterior" e "Próxima", a lista de etapas e as setas do teclado (linhas 1691 e 1826).
- **O site em três tamanhos:** na etapa do site, botões no alto mostram a mesma página no celular, no tablet e no computador (linhas 1656-1661). Ver [[Site Boas Novas]].
- **Moderação no computador:** as telas da moderação aparecem numa moldura de computador, com menu lateral (linhas 1336-1337). Ver [[Moderação do app]].
- **A identidade:** as cores e letras vêm da referência visual oficial da igreja (linha 8). Ver [[Identidade visual]].
- **Padrões de mercado usados**, segundo o painel (linha 1695): busca de grupos no mapa com pedido para participar (Church Center), check-in infantil com código de retirada (Planning Center Check-Ins), escala com confirmação e troca (Planning Center Services), destaques em círculo (Instagram) e mapa com cartão deslizante (iFood).

## As 21 etapas

Todas as etapas são proposta, a confirmar. O texto entre aspas é o "como funciona" do painel (linhas 1009-1031).

| N | Etapa | Perfil | O que mostra |
|---|---|---|---|
| 1 | o site · a porta de entrada | visitante | "O site novo da igreja, na mesma identidade do app."; "Planeje sua visita, pedido de oração e Pix abrem como no app, mas nada é enviado." Ver [[Site Boas Novas]] |
| 2 | entrar no app · uma conta só | visitante | "Uma conta só para tudo: membro, líder ou moderação. O que muda são as funções."; cadastro com e-mail, WhatsApp e o código que chega no WhatsApp |
| 3 | home · a semana da pessoa | membro | saudação, próximos dias, atalhos em círculo e "Sua semana na BN"; proposta de trocar "Contribua" por "Home church" na barra de baixo |
| 4 | jornada bn · 12 passos | membro | o Batismo (passo 4) faz membro e "A moderação confirma"; o Epicentro "libera as escalas"; o Ekballo "libera a função de líder de home church". Ver [[Jornada BN]] |
| 5 | achar uma home church · mapa por localização | membro | "No mapa aparece só a região: a home church acontece na casa de alguém."; "Quem é novo pede para participar e o líder aprova." |
| 6 | participar e marcar presença · aprovação · estou aqui | membro | "Aprovado, o endereço completo aparece."; "Nas 2 primeiras visitas, a presença vai para o líder confirmar." |
| 7 | líder de home church · conta comum + função | líder de home church | "Uma home church por líder."; aprova pedidos, confirma as primeiras visitas, abre a lista de presença. Ver [[Home churches no app]] |
| 8 | minha escala · disponibilidade, confirmar e trocar | membro | calendário do mês; "A escala nunca coloca alguém numa data bloqueada ou que ele não marcou."; confirmar, "não consigo dessa vez" ou pedir substituição |
| 9 | montar a escala · líder do ministério | líder de escala | sugestão de escala, publicar e travar, troca com aprovação depois de publicada, frequência sem ranking. Ver [[Escalas]] |
| 10 | kids · família · check-in dos filhos | membro | check-in pelos pais, código de retirada, alergias para a equipe. Ver [[Kids no app]] |
| 11 | kids · balcão · entrada e retirada | equipe do kids | etiquetas com o mesmo código, conferência na saída, registro que "não pode ser apagado" |
| 12 | agenda · cultos, cursos e eventos | membro | "Cultos fixos, cursos e eventos num lugar só." Ver [[Cultos e agenda]] |
| 13 | eventos pagos · inscrição, pix e ingresso | membro | "O pagamento é por Pix e só vale quando o banco confirma"; ingresso com QR; "O valor nesta prévia é de exemplo." |
| 14 | palavras · pregações | membro | destaques, mais vistas e séries; "Os vídeos vêm do canal da igreja." |
| 15 | pedidos de oração · com ou sem nome | membro | "Só a equipe de intercessão e os pastores leem." Ver [[Intercessão]] |
| 16 | contribua · pix da igreja | membro | "Nesta primeira fase, nenhum pagamento passa pelo app: o Pix vai direto para a conta da igreja." |
| 17 | mais e funções · o mesmo login | líder de home church | as funções aparecem no perfil; o menu traz o que existe no app atual |
| 18 | moderação · no computador | moderação | "O painel é uma caixa de entrada: o que precisa de ação vem primeiro." |
| 19 | funções e acessos · quem pode o quê | moderação | "Ninguém tira a moderação dos pastores presidentes, e o app nunca fica sem moderador." |
| 20 | mapa dos processos · onde entra cada coisa | moderação | cada linha é um processo; em destaque, onde há decisão, dinheiro, prova e mensagem |
| 21 | ordem de construção · as fases | moderação | as 8 fases, do fundamento visual ao resto do app atual |

O detalhe das telas está em [[App Boas Novas]], [[Home churches no app]], [[Kids no app]], [[Escalas]] e [[Moderação do app]].

## O mapa dos processos

Oito linhas, cada uma um processo do começo ao fim (linhas 1367-1380). A legenda marca quatro tipos de passo: "decisão do líder ou da moderação", "passa dinheiro", "fica como prova" e "sai mensagem".

| Processo | Passos |
|---|---|
| chegada | cria a conta (e-mail e WhatsApp) → conta como chegou → visitante ou em jornada |
| jornada bn | Home Church → Tudo sobre Jesus e Cultura BN → Batismo, "vira membro, com 3 meses de igreja" (decisão) → Encontro com Deus → Epicentro, "libera servir nas escalas" (decisão) → do passo 7 ao 12, "Ekballo libera liderar célula" (decisão) |
| home church | acha no mapa → quero participar → líder aprova (decisão) → 1ª e 2ª visitas, "o líder confirma a presença" (decisão) → check-in direto, "a partir da 3ª visita" |
| escalas | marca a disponibilidade → app sugere a escala → líder revisa e publica (decisão) → aviso e confirmação, "no app; WhatsApp depois" (mensagem) → troca, "direta antes de publicar; aprovação depois" (decisão) → serve no culto, "presença fica no histórico" (prova) |
| kids | check-in pelos pais → balcão confirma e imprime as etiquetas → na sala → retirada com o código → registro de entrega, que "não se apaga" (prova) |
| eventos pagos | inscrição → Pix (dinheiro) → banco confirma, "só então está pago" (dinheiro) → ingresso com QR (prova) → check-in no evento |
| oração | pedido → intercessão ora → "orei" → respondido, "pode virar testemunho" |
| moderação | liga funções (decisão) → registro de acessos, que "não se apaga" (prova) |

E a regra que fecha a tela: "Onde passa dinheiro, prova ou mensagem automática, as regras são mais rígidas: pagamento só vale quando o banco confirma, registro de prova não se apaga e mensagem automática só sai com autorização da pessoa." (linha 1380)

O contexto da conversa pedia isso: "**Fluxograma:** mostra onde entra cada processo, inclusive os eventos pagos."

## A ordem de construção

A tela "ordem de construção" (linha 1383) traz oito fases, marcadas como "ordem para aprovação". Cada fase diz o que a liderança decide antes.

| Fase | O que entra | A liderança decide antes |
|---|---|---|
| 1. Fundamento visual | esta prévia, sem nada conectado | aprovar as telas e a ordem das fases |
| 2. Base | "Conta única com e-mail e WhatsApp, moderador e funções, identidade visual em tudo." | "Quem são os moderadores e as primeiras funções." |
| 3. Escalas | "Minha escala, montar a escala, lembrar pendentes, importar a lista do WhatsApp. Começa pelo altar." | "Quantas pessoas por culto em cada ministério." |
| 4. Kids | "Família, check-in, etiquetas impressas, código de retirada, balcão e registro de entrega." | "Salas, faixas de idade e o modelo da impressora de etiqueta." |
| 5. Home churches | "Mapa, pedido com aprovação do líder, check-in direto depois de 2 visitas, anfitriões e números para a moderação." | "A ferramenta de mapa (a mesma da Vai de Lokal?)." |
| 6. Agenda, palavras e eventos pagos | "Cultos, cursos, pregações e inscrição paga por Pix, com ingresso no app." | "Quem recebe o Pix e de onde vêm os vídeos." |
| 7. Pedidos de oração | "Pedido com ou sem nome, fila da intercessão, 'orei' e testemunhos." | "Quem faz parte da intercessão." |
| 8. Unidades, contribua e o resto do app atual | "Unidades no mapa, Pix da igreja, trilhas, leituras, bíblia, BN Culture e o que mais existe hoje." | "Quando o app novo substitui o atual." |

"Depois, cada fase é uma entrega pequena e completa, construída, testada e publicada antes da próxima." (linha 1382). A ordem ainda não foi aprovada (proposta, a confirmar).

## Como foi conferido

O que as fontes mostram:
- **Tamanhos de tela:** o protótipo simula três aparelhos, celular (390 por 844), tablet (820 por 1180) e computador (1240 por 780) (linha 1702), e se ajusta sozinho num celular de verdade.
- **Ajustes feitos depois de olhar as telas**, registrados em comentários no próprio arquivo:
  - no computador, "a grade crescia junto com a moldura de 1240px e empurrava o painel para a direita" (linha 108);
  - "sem isso, a fileira de dias das home churches alargava o site no celular" (linha 625);
  - "celular bem estreito (320px): o rodapé vira uma coluna para o @boasnovaschurch caber" (linha 831);
  - num celular ou tablet de verdade, "a classe 'computador' centralizava as janelas" (linha 1667).
- **Cores e símbolo conferidos:** as cores da Jornada foram "medidas na arte" e escurecidas "até o texto branco passar de 4,5:1" de contraste (linhas 1117-1119); o símbolo da igreja foi redesenhado a partir do arquivo oficial do site, com sobreposição de 0,988 com o original (linha 948).
- **Conforto:** respeita o ajuste do celular de "menos movimento" (linha 590) e tem tema claro e escuro.
- **Versão publicada:** conferida contra o arquivo local em 16/12/2026 (ver "Onde está").

O que as fontes **não** guardam:
- um roteiro de teste do protótipo, com o que foi testado e por quem;
- o resultado de uma revisão: a rodada "revisar: telas" e "revisar: identidade" começou e parou na pausa sem resultado (arquivo `wf_2c3ec68f-a5e-journal.jsonl`; o registro de 25/11/2026 lista a "revisão do site" entre as rodadas paradas);
- se a liderança já viu ou aprovou o protótipo.

## O que precisa ser atualizado

Pontos em que o protótipo mostra algo diferente do que foi decidido ou do que está nas fontes:
1. **As 2 visitas da home church.** O protótipo usa "Nas 2 primeiras visitas, a presença vai para o líder confirmar" (linha 1015), "Depois de 2 visitas, o check-in é direto" (linha 1155) e "check-in direto depois de 2 visitas" no plano (linha 1383). Em 25/11/2026 o Yan adotou as 3 visitas seguidas da apostila Ekballo, que "substitui as 2 visitas de antes" (contexto da conversa). Ver [[Regras das home churches]] e [[Home churches no app]].
2. **A troca da escala.** O protótipo mostra o meio-termo: "Troca: antes de a escala ser publicada, é direta; depois de publicada, a liderança aprova." (linha 1017). A decisão do Yan é "A troca de escala é direta por enquanto, sem aprovação do líder", e do meio-termo o registro diz "Ainda falta o Yan confirmar." Ver [[Escalas]].
3. **O Epicentro.** A etapa da Jornada diz que o Epicentro "libera as escalas" (linha 1013). Se ele trava ou só avisa ainda está aberto, e a recomendação é só avisar no lançamento (registro de 25/11/2026). Ver [[06 Epicentro]].
4. **O login com Google.** A primeira tela do cadastro tem o botão "Continuar com Google" (linha 1086). A decisão fala só em "e-mail e WhatsApp, com código no WhatsApp" (contexto da conversa).
5. **Três ou quatro passos.** A etapa diz "Cadastro em 3 passos curtos" (linha 1011), mas as telas contam "passo 1 de 4" a "passo 4 de 4"; o quarto é "como você chegou na boas novas?" (linhas 1085-1090).
6. **O nome da função.** "Líder de escala" na lista de funções e nos perfis; "líder do ministério" no subtítulo da etapa 9 e nas respostas do Yan de 25/11/2026. Ver [[Líder de ministério]].
7. **A conta da moderação.** No computador, a moderação aparece como uma conta só, "Moderação", com a legenda "pastores presidentes" (linha 1337). Ver [[Moderação do app]].

## Aberto

1. Se a liderança já viu o protótipo, e o que ela pediu para mudar.
2. Quando os pontos acima entram numa versão 5.
3. Se a ordem das 8 fases fica como está.
4. O roteiro de teste do protótipo, que o método pede em toda entrega.
5. Se o link deve continuar aberto para qualquer pessoa.

Essas perguntas também estão em [[Perguntas abertas]].

## Ligações

- [[App Boas Novas]] e [[Site Boas Novas]]: o que o protótipo mostra, por módulo.
- [[Perfis e permissões]] e [[Moderação do app]]: os perfis de exemplo e quem vê o quê.
- [[Home churches no app]] e [[Kids no app]]: as telas desses dois módulos.
- [[Escalas]], [[Staff]] e [[Proposta do Staff]]: a fase 1 das escalas que entrou na versão 4.
- [[Jornada BN]], [[06 Epicentro]] e [[Regras das home churches]]: as regras que o protótipo ainda precisa acompanhar.
- [[Identidade visual]] e [[Open Design]]: a referência visual e as ferramentas para refinar o site.
- [[Método de trabalho]]: por que a prévia vem antes do código.
- [[Decisões]] e [[Perguntas abertas]].

## Fontes

- `docs/_trabalho/contexto-da-conversa.md`: "Quem e o quê" (fase 1, "o fundamento da casa", "nível Instagram, Google, iFood"); "Decisões de produto" (login, 3 visitas, troca, fluxograma); "Links".
- `docs/_trabalho/registro-25-11-2026.md`: "Decisões do Yan" ("Ainda não construir nada"; troca direta); "Ainda abertas" (Epicentro); "Onde está cada coisa" (versão 2 publicada, versão local com o "quem somos", rodadas paradas).
- `docs/_trabalho/prototipo/prototipo-boasnovas.html` (proposta):
  - linhas 7-8, 108, 590, 625, 831: layout e ajustes de tela;
  - linha 948: o símbolo; linhas 1117-1119: as cores da Jornada;
  - linhas 959-967: perfis de exemplo; linha 1050: área sem acesso;
  - linhas 1009-1031: as 21 etapas;
  - linhas 1085-1090: cadastro;
  - linhas 1336-1337: moldura da moderação;
  - linhas 1367-1380: mapa dos processos;
  - linhas 1382-1384: ordem de construção;
  - linhas 1683-1697: painel do protótipo (perfis, etapas, tema, padrões de mercado);
  - linhas 1656-1661, 1702: aparelhos simulados.
- Histórico do repositório: commit c10c959 (protótipo guardado com o site) e commit 6ca5779 ("a versão 4 do protótipo, com a fase 1 das escalas do Staff"), comparados para ver o que mudou nas escalas.
- Consulta ao artefato publicado em 16/12/2026: título, link aberto e dois trechos comparados com o arquivo local.
- `docs/_trabalho/workflows/wf_2c3ec68f-a5e-journal.jsonl`: rodada "revisar: telas" e "revisar: identidade", parada sem resultado.
- Lista geral das fontes: [[Fontes]].
