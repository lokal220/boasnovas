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
  - "protótipo publicado, versão 5 de 16/12/2026 (arquivo local prototipo-boasnovas.html, telas e etapas citadas no texto)"
  - "histórico do repositório, commits c10c959 e 6ca5779 (25/11/2026) e 7b32031, ea9ff7f e 90cec68 (16/12/2026)"
  - "consulta ao artefato publicado em 16/12/2026"
  - "workflows/wf_2c3ec68f-a5e-journal.jsonl (rodada de revisão parada)"
---

# Protótipo

O protótipo é a prévia clicável do site e do app novos da Boas Novas Church, feita para a liderança ver e aprovar antes de qualquer código. É a fase 1 do projeto, "o fundamento da casa": telas que respondem ao toque, com dados de exemplo e sem nada conectado. Ele está publicado em um link e tem 21 etapas em 6 partes, que vão do site da igreja à ordem de construção, passando pela conta única, Jornada BN, eventos pagos, pedidos de oração, home churches, escalas, kids e a área da moderação. A versão publicada hoje é a 5, de 16/12/2026, feita "para apresentar à liderança sem precisar explicar o jeito de usar": abre com uma capa de visão geral e diz, em cada etapa, para que serve e quem usa. A versão 4, de 25/11/2026, tinha trazido a fase 1 das escalas pedida pelo Staff. Tudo o que aparece nele é proposta até a liderança aprovar, e algumas telas ainda mostram o que não foi decidido (o meio-termo da troca de escala, por exemplo).

## Onde está

- **Link publicado:** https://claude.ai/artifact/DnQbJ9Lq4iPqTjoezaQFvs, com o título "Protótipo Boas Novas" (contexto da conversa, "Links"; consulta ao artefato em 16/12/2026).
- **Quem abre:** na consulta de 16/12/2026, o link estava aberto para qualquer pessoa que o tenha.
- **Arquivo local:** `docs/_trabalho/prototipo/prototipo-boasnovas.html`, um arquivo só, com as fotos do site guardadas dentro dele.
- **A versão publicada é igual à local:** em 16/12/2026, depois da publicação da versão 5, foram comparados trechos do link com o arquivo local (a etapa "entrar no app", com o cadastro em 4 passos, e o "para que serve" das etapas de home church), e eles batem.

## O que é a fase 1, "o fundamento da casa"

- **O pedido do Yan:** "**Fase 1:** só o protótipo visual clicável, sem nada conectado ("o fundamento da casa"), em um link para mostrar à liderança. Padrão pedido: "nível Instagram, Google, iFood", sempre dentro da referência visual da igreja." (contexto da conversa)
- **No próprio protótipo**, o painel diz: "Protótipo navegável para a liderança ver e aprovar antes da construção. Cada etapa diz para que serve, quem usa e o que tocar. Toque em tudo: as telas respondem." E avisa: "dados de exemplo · nenhuma pessoa real" e "Nada aqui grava dados." A capa repete: "nada está ligado a dados reais e nada que você tocar é gravado."
- **Na tela "ordem de construção"**, a fase 1 é o "Fundamento visual": "Esta prévia: todas as telas clicáveis, sem nada conectado. A liderança vê, ajusta e aprova antes de qualquer código." O que a liderança decide antes: "Aprovar as telas e a ordem das fases."
- **Por que a prévia vem antes:** é a regra do método de trabalho. A prévia aprovada vira a especificação: "A prévia aprovada de cada tela é a especificação." (mesma tela). Ver [[Método de trabalho]].
- **O limite de 25/11/2026:** "Ainda não construir nada. Por enquanto, só recomendar como tudo vai ser construído." (registro de 25/11/2026)

## As versões

| Versão | O que as fontes dizem | De onde |
|---|---|---|
| 1 | as fontes não descrevem | — |
| 2 | publicada, "já com o site" | registro de 25/11/2026, "Onde está cada coisa" |
| versão local de 25/11 | com "missão, visão, valores e chamado no 'quem somos' do site"; "Ainda não foi publicada" naquele momento | registro de 25/11/2026 |
| 4 | "a versão 4 do protótipo, com a fase 1 das escalas do Staff"; já inclui o "quem somos" com missão, visão, valores e chamado; foi a publicada até a versão 5 | commit 6ca5779; consulta ao artefato em 16/12/2026 |
| 5 | publicada em 16/12/2026 no mesmo link, "para apresentar à liderança sem precisar explicar o jeito de usar"; no mesmo dia, dois ajustes: as 3 visitas seguidas em todas as telas de home church e o cadastro em 4 passos | commits 7b32031, ea9ff7f e 90cec68; consulta ao artefato em 16/12/2026 |

As fontes não dizem se a versão local com o "quem somos" foi a 3.

**O que a versão 4 mudou nas escalas** (comparação entre os commits c10c959 e 6ca5779):
- **Antes:** a etapa "minha escala" dizia "Quem passou pelo Epicentro, o passo 6 da Jornada, pode servir nas escalas."; o botão era "Pedir troca", com o aviso "A equipe da recepção vê o pedido e quem puder assume a sua escala."; o caminho no mapa dos processos era "Fez o Epicentro" → "Líder monta" → "Convite" → "A pessoa responde" → "Lembrete" → "Serve no culto".
- **Depois:** entram o calendário de disponibilidade do mês, a sugestão de escala, a publicação que trava a escala, o pedido de substituição para quem está habilitado e livre, a aprovação da troca depois de publicada e a frequência do mês sem ranking. O caminho passa a ser "Marca a disponibilidade" → "App sugere a escala" → "Líder revisa e publica" → "Aviso e confirmação" → "Troca" → "Serve no culto".
- A etapa "montar a escala" avisa a base: "a proposta de 105 itens do Staff. Isto é a fase 1; a parte inteligente completa vem depois." Ver [[Proposta do Staff]] e [[Escalas]].

**O que a versão 5 mudou** (commits 7b32031, ea9ff7f e 90cec68):
- **Capa de visão geral:** "um app e um site para a igreja inteira", com "o que muda para a igreja" (escalas, kids, home churches e o app da igreja, cada um com "hoje" e "no app"), "quem é quem no app" (Visitante, Membro, Funções e "Pastores (moderação)") e "tudo o que tem dentro", as 21 telas em 6 partes. O botão "Começar a apresentação" abre a primeira etapa.
- **Cada etapa explica a tela:** "para que serve", "Quem usa", "Como é hoje" (só quando há fonte) e "Experimente", antes do "como funciona na tela".
- **Etapas reordenadas em 6 partes:** o site da igreja; o app para todos; home churches; escalas dos voluntários; kids; liderança e pastores.
- **No celular,** uma faixa abaixo da barra mostra o "para que serve" e o botão "Entender esta tela".
- **O perfil da moderação** aparece como "pastores (moderação)".
- **Home church:** a regra das 3 visitas seguidas em todas as telas. Ao aprovar um pedido, a mensagem diz: "Depois de 3 visitas seguidas, vira participante da HC Buritis."
- **Cadastro:** "Cadastro em 4 passos curtos: e-mail, WhatsApp, o código que chega no WhatsApp e como a pessoa chegou na igreja."

**Cuidado com números de linha:** cada versão muda as linhas do arquivo (na versão 5, a maior parte dele desceu entre 60 e 120 linhas). Por isso esta memória cita a etapa ou a tela do protótipo, e não a linha.

## Como ele funciona

- **Capa:** antes das etapas, a visão geral (ver "O que a versão 5 mudou"). O botão "Ver a visão geral do app", no painel, volta para ela.
- **Tela dividida:** à esquerda, o painel com as etapas agrupadas nas 6 partes e, para cada etapa, o "para que serve", "Quem usa", "Como é hoje", "Experimente" e o "como funciona na tela"; no centro, o aparelho com a tela. No celular de verdade, "o app ocupa a tela e as etapas viram uma folha" (comentário no código), e a faixa "Entender esta tela" abre a explicação.
- **Ver o app como:** sete perfis de exemplo, todos fictícios: visitante, membro, líder de home church, líder de escala, equipe do kids, intercessão e pastores (moderação). Trocar o perfil mostra o que cada um vê. Ver [[Perfis e permissões]].
- **Área sem acesso:** quem abre uma área sem a função vê "esta área é de quem tem a função..." e "A moderação liga as funções em qualquer conta. O login continua o mesmo."
- **Tema:** automático, claro ou escuro.
- **Navegar:** botões "Anterior" e "Próxima", a lista de etapas e as setas do teclado.
- **O site em três tamanhos:** na etapa do site, botões no alto mostram a mesma página no celular, no tablet e no computador. Ver [[Site Boas Novas]].
- **Moderação no computador:** as telas da moderação aparecem numa moldura de computador, com menu lateral. Ver [[Moderação do app]].
- **A identidade:** as cores e letras vêm da referência visual oficial da igreja (comentário no começo do arquivo). Ver [[Identidade visual]].
- **Padrões de mercado usados**, segundo o painel ("padrão de excelência"): busca de grupos no mapa com pedido para participar (Church Center), check-in infantil com código de retirada (Planning Center Check-Ins), escala com confirmação e troca (Planning Center Services), destaques em círculo (Instagram) e mapa com cartão deslizante (iFood).

## As 21 etapas

Todas as etapas são proposta, a confirmar. A ordem e as partes são as da versão 5. O texto entre aspas é o "como funciona na tela" do painel.

| N | Parte | Etapa | Perfil | O que mostra |
|---|---|---|---|---|
| 1 | o site da igreja | o site · a porta de entrada | visitante | "O site novo da igreja, na mesma identidade do app."; "Planeje sua visita, pedido de oração e Pix abrem como no app, mas nada é enviado." Ver [[Site Boas Novas]] |
| 2 | o app para todos | entrar no app · uma conta só | visitante | "Uma conta só para tudo: membro, líder ou moderação. O que muda são as funções."; "Cadastro em 4 passos curtos: e-mail, WhatsApp, o código que chega no WhatsApp e como a pessoa chegou na igreja." |
| 3 | o app para todos | home · a semana da pessoa | membro | saudação, próximos dias, atalhos em círculo e "Sua semana na BN"; proposta de trocar "Contribua" por "Home church" na barra de baixo |
| 4 | o app para todos | jornada bn · 12 passos | membro | o Batismo (passo 4) faz membro e "A moderação confirma"; o Epicentro "libera as escalas"; o Ekballo "libera a função de líder de home church". Ver [[Jornada BN]] |
| 5 | o app para todos | agenda · cultos, cursos e eventos | membro | "Cultos fixos, cursos e eventos num lugar só." Ver [[Cultos e agenda]] |
| 6 | o app para todos | eventos pagos · inscrição, pix e ingresso | membro | "O pagamento é por Pix e só vale quando o banco confirma"; ingresso com QR; "O valor nesta prévia é de exemplo." |
| 7 | o app para todos | palavras · pregações | membro | destaques, mais vistas e séries; "Os vídeos vêm do canal da igreja." |
| 8 | o app para todos | pedidos de oração · com ou sem nome | membro | "Só a equipe de intercessão e os pastores leem." Ver [[Intercessão]] |
| 9 | o app para todos | contribua · pix da igreja | membro | "Nesta primeira fase, nenhum pagamento passa pelo app: o Pix vai direto para a conta da igreja." |
| 10 | o app para todos | mais e funções · o mesmo login | líder de home church | as funções aparecem no perfil; o menu traz o que existe no app atual |
| 11 | home churches | achar uma home church · mapa por localização | membro | "No mapa aparece só a região: a home church acontece na casa de alguém."; "Quem é novo pede para participar e o líder aprova." |
| 12 | home churches | participar e marcar presença · aprovação · estou aqui | membro | "Aprovado, o endereço completo aparece."; "Nas 3 primeiras visitas, a presença vai para o líder confirmar."; "Depois de 3 visitas seguidas, a pessoa vira participante (regra da apostila Ekballo)" |
| 13 | home churches | líder de home church · conta comum + função | líder de home church | "Uma home church por líder."; aprova pedidos, confirma as primeiras visitas, abre a lista de presença. Ver [[Home churches no app]] |
| 14 | escalas dos voluntários | minha escala · disponibilidade, confirmar e trocar | membro | calendário do mês; "A escala nunca coloca alguém numa data bloqueada ou que ele não marcou."; confirmar, "não consigo dessa vez" ou pedir substituição |
| 15 | escalas dos voluntários | montar a escala · líder do ministério | líder de escala | sugestão de escala, publicar e travar, troca com aprovação depois de publicada, frequência sem ranking. Ver [[Escalas]] |
| 16 | kids | kids · família · check-in dos filhos | membro | check-in pelos pais, código de retirada, alergias para a equipe. Ver [[Kids no app]] |
| 17 | kids | kids · balcão · entrada e retirada | equipe do kids | etiquetas com o mesmo código, conferência na saída, registro que "não pode ser apagado" |
| 18 | liderança e pastores | moderação · no computador | pastores (moderação) | "O painel é uma caixa de entrada: o que precisa de ação vem primeiro." |
| 19 | liderança e pastores | funções e acessos · quem pode o quê | pastores (moderação) | "Ninguém tira a moderação dos pastores presidentes, e o app nunca fica sem moderador." |
| 20 | liderança e pastores | mapa dos processos · onde entra cada coisa | pastores (moderação) | cada linha é um processo; em destaque, onde há decisão, dinheiro, prova e mensagem |
| 21 | liderança e pastores | ordem de construção · as fases | pastores (moderação) | as 8 fases, do fundamento visual ao resto do app atual |

O detalhe das telas está em [[App Boas Novas]], [[Home churches no app]], [[Kids no app]], [[Escalas]] e [[Moderação do app]].

## O mapa dos processos

Oito linhas, cada uma um processo do começo ao fim (tela "mapa dos processos"). A legenda marca quatro tipos de passo: "decisão do líder ou da moderação", "passa dinheiro", "fica como prova" e "sai mensagem".

| Processo | Passos |
|---|---|
| chegada | cria a conta (e-mail e WhatsApp) → conta como chegou → visitante ou em jornada |
| jornada bn | Home Church → Tudo sobre Jesus e Cultura BN → Batismo, "vira membro, com 3 meses de igreja" (decisão) → Encontro com Deus → Epicentro, "libera servir nas escalas" (decisão) → do passo 7 ao 12, "Ekballo libera liderar célula" (decisão) |
| home church | acha no mapa → quero participar → líder aprova (decisão) → 1ª a 3ª visitas, "o líder confirma a presença" (decisão) → check-in direto, "a partir da 3ª visita" |
| escalas | marca a disponibilidade → app sugere a escala → líder revisa e publica (decisão) → aviso e confirmação, "no app; WhatsApp depois" (mensagem) → troca, "direta antes de publicar; aprovação depois" (decisão) → serve no culto, "presença fica no histórico" (prova) |
| kids | check-in pelos pais → balcão confirma e imprime as etiquetas → na sala → retirada com o código → registro de entrega, que "não se apaga" (prova) |
| eventos pagos | inscrição → Pix (dinheiro) → banco confirma, "só então está pago" (dinheiro) → ingresso com QR (prova) → check-in no evento |
| oração | pedido → intercessão ora → "orei" → respondido, "pode virar testemunho" |
| moderação | liga funções (decisão) → registro de acessos, que "não se apaga" (prova) |

E a regra que fecha a tela: "Onde passa dinheiro, prova ou mensagem automática, as regras são mais rígidas: pagamento só vale quando o banco confirma, registro de prova não se apaga e mensagem automática só sai com autorização da pessoa."

O contexto da conversa pedia isso: "**Fluxograma:** mostra onde entra cada processo, inclusive os eventos pagos."

## A ordem de construção

A tela "ordem de construção" traz oito fases, marcadas como "ordem para aprovação". Cada fase diz o que a liderança decide antes.

| Fase | O que entra | A liderança decide antes |
|---|---|---|
| 1. Fundamento visual | esta prévia, sem nada conectado | aprovar as telas e a ordem das fases |
| 2. Base | "Conta única com e-mail e WhatsApp, moderador e funções, identidade visual em tudo." | "Quem são os moderadores e as primeiras funções." |
| 3. Escalas | "Minha escala, montar a escala, lembrar pendentes, importar a lista do WhatsApp. Começa pelo altar." | "Quantas pessoas por culto em cada ministério." |
| 4. Kids | "Família, check-in, etiquetas impressas, código de retirada, balcão e registro de entrega." | "Salas, faixas de idade e o modelo da impressora de etiqueta." |
| 5. Home churches | "Mapa, pedido com aprovação do líder, check-in direto depois de 3 visitas seguidas, anfitriões e números para a moderação." | "A ferramenta de mapa (a mesma da Vai de Lokal?)." |
| 6. Agenda, palavras e eventos pagos | "Cultos, cursos, pregações e inscrição paga por Pix, com ingresso no app." | "Quem recebe o Pix e de onde vêm os vídeos." |
| 7. Pedidos de oração | "Pedido com ou sem nome, fila da intercessão, 'orei' e testemunhos." | "Quem faz parte da intercessão." |
| 8. Unidades, contribua e o resto do app atual | "Unidades no mapa, Pix da igreja, trilhas, leituras, bíblia, BN Culture e o que mais existe hoje." | "Quando o app novo substitui o atual." |

"Depois, cada fase é uma entrega pequena e completa, construída, testada e publicada antes da próxima." (mesma tela). A ordem ainda não foi aprovada (proposta, a confirmar).

## Como foi conferido

O que as fontes mostram:
- **Tamanhos de tela:** o protótipo simula três aparelhos, celular (390 por 844), tablet (820 por 1180) e computador (1240 por 780), e se ajusta sozinho num celular de verdade.
- **Ajustes feitos depois de olhar as telas**, registrados em comentários no próprio arquivo:
  - no computador, "a grade crescia junto com a moldura de 1240px e empurrava o painel para a direita";
  - "sem isso, a fileira de dias das home churches alargava o site no celular";
  - "celular bem estreito (320px): o rodapé vira uma coluna para o @boasnovaschurch caber";
  - num celular ou tablet de verdade, "a classe 'computador' centralizava as janelas".
- **Cores e símbolo conferidos** (comentários no código): as cores da Jornada foram "medidas na arte" e escurecidas "até o texto branco passar de 4,5:1" de contraste; o símbolo da igreja foi redesenhado a partir do arquivo oficial do site, com sobreposição de 0,988 com o original.
- **Conforto:** respeita o ajuste do celular que reduz animações (no código, "prefers-reduced-motion") e tem tema claro e escuro.
- **Versão publicada:** conferida contra o arquivo local em 16/12/2026 (ver "Onde está").

O que as fontes **não** guardam:
- um roteiro de teste do protótipo, com o que foi testado e por quem;
- o resultado de uma revisão: a rodada "revisar: telas" e "revisar: identidade" começou e parou na pausa sem resultado (arquivo `wf_2c3ec68f-a5e-journal.jsonl`; o registro de 25/11/2026 lista a "revisão do site" entre as rodadas paradas);
- se a liderança já viu ou aprovou o protótipo.

## O que precisa ser atualizado

Pontos em que o protótipo mostra algo diferente do que foi decidido ou do que está nas fontes. Os itens 1 e 5 foram corrigidos na versão 5:
1. **As visitas da home church (corrigido na versão 5, falta um detalhe).** Até a versão 4, o protótipo usava 2 visitas: "Nas 2 primeiras visitas, a presença vai para o líder confirmar", "Depois de 2 visitas, o check-in é direto" e "check-in direto depois de 2 visitas" no plano. Em 25/11/2026 o Yan adotou as 3 visitas seguidas da apostila Ekballo, que "substitui as 2 visitas de antes" (contexto da conversa). A versão 5 trocou em todas as telas: "Nas 3 primeiras visitas, a presença vai para o líder confirmar." e "Depois de 3 visitas seguidas, a pessoa vira participante (regra da apostila Ekballo)" (etapa "participar e marcar presença"). **Falta acertar:** no mapa dos processos, a linha da home church diz "1ª a 3ª visitas", "o líder confirma a presença", e em seguida "Check-in direto", "a partir da 3ª visita"; as outras telas dizem que o check-in fica direto depois da 3ª visita. Ver [[Regras das home churches]] e [[Home churches no app]].
2. **A troca da escala.** O protótipo, desde a versão 4, mostra o meio-termo: "Troca: antes de a escala ser publicada, é direta; depois de publicada, a liderança aprova." (etapa "minha escala"). A decisão do Yan é "A troca de escala é direta por enquanto, sem aprovação do líder", e do meio-termo o registro diz "Ainda falta o Yan confirmar." Ver [[Escalas]].
3. **O Epicentro.** A etapa "jornada bn" diz que o Epicentro "libera as escalas". Se ele trava ou só avisa ainda está aberto, e a recomendação é só avisar no lançamento (registro de 25/11/2026). Ver [[06 Epicentro]].
4. **O login com Google.** A primeira tela do cadastro tem o botão "Continuar com Google" (etapa "entrar no app"). A decisão fala só em "e-mail e WhatsApp, com código no WhatsApp" (contexto da conversa).
5. **Três ou quatro passos (corrigido na versão 5).** A versão 4 dizia "Cadastro em 3 passos curtos", mas as telas contavam "passo 1 de 4" a "passo 4 de 4"; o quarto é "como você chegou na boas novas?". A versão 5 diz "Cadastro em 4 passos curtos".
6. **O nome da função.** "Líder de escala" na lista de funções e nos perfis; "líder do ministério" no subtítulo da etapa "montar a escala" e nas respostas do Yan de 25/11/2026. Ver [[Líder de ministério]].
7. **A conta da moderação.** No computador, a moderação aparece como uma conta só, "Moderação", com a legenda "pastores presidentes". Na versão 5, o perfil de exemplo se chama "pastores (moderação)", e a capa explica: "Os pastores presidentes e quem eles autorizarem, como um secretário." Ver [[Moderação do app]].

## Aberto

1. Se o pastor e a liderança já viram a versão 5, e o que pediram para mudar.
2. Quando os pontos que faltam (troca, Epicentro, login com Google, nome da função, conta da moderação e a 3ª visita no mapa dos processos) entram numa nova versão.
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
- `docs/_trabalho/registro-25-11-2026.md`: "Decisões do Yan" ("Ainda não construir nada"; troca direta); "Ainda abertas" (Epicentro); "Proposta do Staff para as escalas" (o meio-termo da troca, "Ainda falta o Yan confirmar"); "Onde está cada coisa" (versão 2 publicada, versão local com o "quem somos", rodadas paradas).
- `docs/_trabalho/prototipo/prototipo-boasnovas.html`, versão 5 (proposta):
  - comentários no código: layout, ajustes de tela, o símbolo e as cores da Jornada;
  - a capa de visão geral e o painel (perfis de exemplo, etapas em 6 partes, "para que serve" de cada etapa, tema, padrões de mercado, aparelhos simulados);
  - as 21 etapas e as telas de cadastro, área sem acesso e moldura da moderação;
  - as telas "mapa dos processos" e "ordem de construção".
- Histórico do repositório: commit c10c959 (protótipo guardado com o site) e commit 6ca5779 ("a versão 4 do protótipo, com a fase 1 das escalas do Staff"), comparados para ver o que mudou nas escalas; commits 7b32031 ("Protótipo v5: capa de apresentação e para que serve cada tela"), ea9ff7f (3 visitas seguidas em todas as telas) e 90cec68 (cadastro em 4 passos), de 16/12/2026.
- Consulta ao artefato publicado em 16/12/2026: título, link aberto e trechos da versão 5 comparados com o arquivo local.
- `docs/_trabalho/workflows/wf_2c3ec68f-a5e-journal.jsonl`: rodada "revisar: telas" e "revisar: identidade", parada sem resultado.
- Lista geral das fontes: [[Fontes]].
