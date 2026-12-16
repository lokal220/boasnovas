---
tipo: indice
tags:
  - indice
  - inicio
  - projeto
status: confirmado
atualizado: 2026-12-16
fontes:
  - "contexto-da-conversa (Quem e o quê; Decisões de produto; Regras de trabalho; Links)"
  - "registro-25-11-2026 (Decisões do Yan; Onde está cada coisa)"
  - "histórico do git (branches e commits até 16/12/2026)"
  - "todas as notas de docs/memoria, listadas em 16/12/2026"
---

# 00 Início

Esta é a porta de entrada da memória do projeto do app e do site novos da Boas Novas Church. Foi escrita para quem chega sem contexto: outra sessão, outra IA ou um voluntário. Ela diz o que é o projeto, onde está cada coisa, qual fonte vale mais, como as notas são escritas e o que tem em cada nota. Para a situação mais recente, comece por [[Decisões]] e [[Perguntas abertas]].

## O projeto em 5 linhas

1. Um app e um site novos para a Boas Novas Church (BN Estoril, Belo Horizonte), no lugar do app de hoje, o App BNC, da plataforma InChurch, e do site atual. Ver [[App Boas Novas]] e [[Site Boas Novas]].
2. Começou como a escala dos homens que servem no altar, "que hoje é uma lista no WhatsApp", e virou o app inteiro: conta única, Jornada BN, home churches com mapa, escalas, Kids, pedidos de oração, eventos pagos e a moderação dos pastores (contexto da conversa).
3. O dono é o Yan, "líder de home church" que "serve no altar" e "não é programador" (contexto da conversa). Ele decide vendo uma prévia, antes do código. Ver [[Método de trabalho]].
4. A fase 1 é "só o protótipo visual clicável, sem nada conectado" (contexto da conversa). A versão 5 foi publicada em 16/12/2026, no mesmo link, para o Yan apresentar ao pastor. Ver [[Protótipo]].
5. Em 25/11/2026 a ordem foi "Ainda não construir nada. Por enquanto, só recomendar como tudo vai ser construído." (registro de 25/11/2026). Quando a liderança aprovar, o app será construído no Replit, seguindo a skill metodo-lokal. Ver [[Decisões]].

## Onde está cada coisa

- **O protótipo publicado:** https://claude.ai/artifact/DnQbJ9Lq4iPqTjoezaQFvs ("Protótipo Boas Novas"), aberto a qualquer pessoa com o link. Versão 5, de 16/12/2026: capa de visão geral e 21 telas em 6 partes. Ver [[Protótipo]].
- **O arquivo do protótipo:** `docs/_trabalho/prototipo/prototipo-boasnovas.html`, um arquivo só, de mais de 500 KB. Não leia inteiro: busque por trechos. A versão 4 está no commit 6ca5779. As notas citam o protótipo pela etapa ou pela tela, nunca pelo número da linha, porque as linhas mudam a cada versão.
- **O repositório:** lokal220/boasnovas, privado, no GitHub (contexto da conversa). As branches, como estavam em 16/12/2026:
  - `main`: só o primeiro desenho do código e a skill; não tem a memória nem o protótipo;
  - `memoria/cofre`: a memória até a pausa de 25/11/2026 (54 notas) e a versão 4 do protótipo;
  - `claude/wonderful-dijkstra-ckczfu`: a sessão de 16/12/2026, com a versão 5 do protótipo, os ajustes do mesmo dia (commits 7b32031, ea9ff7f e 90cec68) e as notas novas; nenhuma pull request aberta. a conferência das notas, esta nota e o ajuste do mapa dos processos (check-in direto a partir da 4ª visita) entraram no commit seguinte;
  - `wip/escalas-agentes` e `wip/salvamento-25-11`: código parcial e um ponto de salvamento antigos. Ver [[Método de trabalho]].
- **`SPEC.md`** (raiz): o "Contrato do projeto para todo mundo que mexe no código", primeiro desenho, anterior às decisões de 25/11/2026. Muito dele foi substituído: ver [[Decisões]].
- **As fontes de trabalho, em `docs/_trabalho/`:**
  - `contexto-da-conversa.md`: o resumo da conversa para outras sessões;
  - `registro-25-11-2026.md`: as decisões do Yan de 25/11/2026 e o que ficou aberto;
  - `proposta-staff-escalas-2026-11-25.md`: os 105 pedidos da equipe do Staff;
  - `ekballo/apostila-ekballo-2026-1.txt`: o texto da apostila Ekballo;
  - `cultura/cultura-bn-transcricao.json`: a transcrição da apresentação CULTURA BN;
  - `tudo-sobre-ele/imersao-tudo-sobre-ele-transcricao.json`: a transcrição do curso Imersão É Tudo Sobre Ele;
  - `site-atual/textos-pt.txt`: os textos em português do site de hoje;
  - `workflows/*.jsonl`: diários de rodadas paradas (rascunhos de perfis, revisão do site, leitura dos slides);
  - `prototipo/`: o protótipo.
- **A marca:** `docs/marca/referencia-visual-boas-novas.html` (a referência visual oficial) e `docs/marca/simbolo-burst.svg`. Ver [[Identidade visual]].
- **As skills:** `.claude/skills/metodo-lokal/` (o método do Yan) e `docs/skills/` (duas skills do open-design). Ver [[Método de trabalho]] e [[Open Design]].
- **Fora do repositório:** os PDFs das apostilas e dos cursos, os prints do App BNC, a arte da Jornada BN 2026 e o mapa da VAI DE LOKAL por perfil vieram pela conversa. As notas citam esses materiais pelo que já foi lido deles. Ver [[Fontes]].

## Qual fonte vale mais

Quando as fontes discordam, vale esta ordem (ver [[Fontes]]):

1. **As apostilas e os materiais da igreja:** Ekballo, CULTURA BN, Fundamentos, Tudo Sobre Ele. O Yan: "nas apostilas vai ter mais informações precisas do que as que eu passei" (registro de 25/11/2026).
2. **O registro de 25/11/2026** (`docs/_trabalho/registro-25-11-2026.md`).
3. **O contexto da conversa** (`docs/_trabalho/contexto-da-conversa.md`).
4. **O `SPEC.md` e o código começado**, que são anteriores às decisões.

O protótipo, a proposta do Staff e as recomendações do registro são sugestões, nunca decisões.

Três pontos que mais confundem:
- A pastora presidente é a **Pra. Kelle**, não "Kelly". Ver [[Pastores Presidentes]].
- O visitante vira participante da home church depois de **3 visitas seguidas** (apostila Ekballo, p. 57), e não 2. Ver [[Regras das home churches]].
- Os **Pastores de Rede** ficam só na rede de home churches, e não nos ministérios. Ver [[Pastor de Rede]].

E o que ainda espera o Yan: a troca de escala é "direta por enquanto, sem aprovação do líder" (decisão de 25/11/2026); o meio-termo que o protótipo mostra (direta antes de publicar, com aprovação depois) é proposta, a confirmar. Ver [[Escalas]] e [[Perguntas abertas]].

## Como as notas são escritas

- **Cabeçalho:** `tipo`, `tags`, `status`, `atualizado` e `fontes`. O `status` é:
  - `confirmado`: o conteúdo vem das fontes;
  - `proposta`: desenho ou sugestão que ainda precisa ser aprovado;
  - `aberto`: há mais pergunta do que resposta.
- **Título igual ao nome do arquivo**, seguido de um parágrafo de abertura e seções.
- **Citações entre aspas, com a fonte.** Nada é inventado: o que nenhuma fonte diz fica como pergunta.
- **"(proposta, a confirmar)"** marca sugestão que o Yan ainda não aprovou. **"(a confirmar)"** marca leitura nossa ou algo que não deu para conferir.
- **Perguntas sem resposta** ficam numa seção própria ("Aberto", "O que falta"...) e também em [[Perguntas abertas]]. Quando uma é respondida, a resposta vai para a nota de origem e para [[Decisões]].
- **No fim:** "Ligações", com os links entre as notas (o nome da nota entre colchetes duplos), e "Fontes", quando há.
- **Português do Brasil, frases curtas, sem emoji.**

## Índice das notas

### Projeto

- [[App Boas Novas]]: o app novo, módulo por módulo, e o que ele substitui do App BNC.
- [[Site Boas Novas]]: o site novo, seção por seção (a primeira etapa do protótipo).
- [[Protótipo]]: a prévia clicável: link, versões até a 5, as 21 etapas, o mapa dos processos e a ordem de construção.
- [[Decisões]]: tudo o que o Yan decidiu, com data, e o que substituiu o quê.
- [[Perguntas abertas]]: o que falta saber e decidir, a começar pela troca de escala.
- [[Fontes]]: de onde vem cada coisa e qual fonte vale mais.
- [[Método de trabalho]]: a skill metodo-lokal, o Replit, as branches e o estado do código.
- [[Perfis e permissões]]: quem pode o quê no app; o desenho dos perfis (proposta).
- [[Home churches no app]]: mapa, pedido para participar, aprovação do líder, 3 visitas seguidas e check-in.
- [[Kids no app]]: o Kids no app novo, tela por tela (proposta).

### Igreja

- [[Boas Novas Church]]: quem é a igreja, "lugar de pessoas improváveis", uma igreja em células.
- [[Missão, visão e valores]]: a missão, os três textos de visão e as duas listas de valores.
- [[Crenças e chamado]]: a seção "acreditamos" da CULTURA BN e o chamado.
- [[Doutrina]]: a seção "sobre doutrina" da CULTURA BN (Evangelho da Graça, Evangelho do Reino e os outros blocos).
- [[Cultos e agenda]]: os cultos fixos na BN Estoril e a agenda.
- [[Unidades]]: a BN Estoril, única unidade confirmada, e o que falta saber das outras.
- [[Sub-marcas e eventos]]: Seminário Teológico, Conferência Legado, A Promessa, Influenciadoras do Reino e os eventos pagos.
- [[Identidade visual]]: a marca: verde institucional, títulos em minúsculas, o símbolo "burst" e as cores da Jornada.
- [[Vocabulário BN]]: glossário das palavras da igreja e do app.

### Jornada BN

- [[Jornada BN]]: os 12 passos, do Home Church ao Seminário BN, em três blocos de quatro.
- [[01 Home Church]]: "Seja família conosco"; o começo da Jornada e as 3 visitas seguidas.
- [[02 Tudo sobre Jesus]]: "Conheça profundamente sobre Jesus"; o curso do passo e a dúvida do nome ("Tudo sobre Ele").
- [[03 Cultura BN]]: "Entenda nossa cultura"; a apresentação CULTURA BN.
- [[04 Batismo]]: "Um novo nascimento"; aqui a pessoa se torna membro.
- [[05 Encontro com Deus]]: "Tenha um encontro real com Cristo"; um evento com inscrição.
- [[06 Epicentro]]: "Torne-se um voluntário"; se trava ou só avisa a entrada nas escalas.
- [[07 Vida com Propósitos]]: "Entenda o seu propósito de vida"; um curso.
- [[08 Graça e Reino]]: "Entenda a nossa visão".
- [[09 Vida Abundante]]: "Conheça o estilo de vida do Reino"; abre os passos para liderar.
- [[10 Avance]]: "Torne-se um líder"; líder de quê ainda é pergunta.
- [[11 Ekballo]]: "Torne-se um discipulador"; o curso que forma líderes de home church.
- [[12 Seminário BN]]: "Entenda profundamente a Bíblia"; o último passo.
- [[BN School]]: a escola que oferece os cursos e as imersões da igreja.

### Cursos

- [[Ekballo]]: a apostila "Ekballo: enviados para fora" (edição 2026-1), do curso que forma líderes de home church; a fonte principal sobre a rede.
- [[Fundamentos BN]]: a imersão mensal e gratuita da BN School, requisito para Líder de Home Church.
- [[Apresentação Cultura BN]]: o PDF CULTURA BN, de 56 slides: missão, visão, valores, Jornada, crenças e doutrina.
- [[Imersão É Tudo Sobre Ele]]: o curso do passo 2, de 149 slides, com o índice dos módulos.

**Cursos/Tudo Sobre Ele** (os módulos do curso, na ordem dos slides):
- [[A Bíblia, a importância da palavra]]: p. 1 a 10; Jesus como centro das Escrituras e a estante da Bíblia.
- [[A queda do homem]]: p. 11 a 17; a queda e cinco versículos.
- [[A Encarnação de Deus conosco]]: p. 18 a 29 e 42 a 52; a concepção virginal, "Emanuel" e a teologia da encarnação.
- [[Narrativas e profecias do nascimento]]: p. 30 a 41; o nascimento em Lucas e em Mateus e as profecias.
- [[A juventude de Jesus]]: p. 53 a 61; o crescimento de Jesus (Lucas 2:52).
- [[Jesus é único]]: p. 62 a 78; a divindade de Cristo, a Trindade e a graça.
- [[Profecias da cruz e da ressurreição]]: p. 79 a 94; Isaías 53, o Salmo 22 e as contas de probabilidade.
- [[A plenitude dos tempos]]: p. 95 a 114; por que Jesus veio naquele tempo.
- [[O impacto do nascimento de Jesus]]: p. 115 a 130; o calendário, a cultura e o Reino inaugurado.
- [[Evidências históricas e arqueológicas]]: p. 131 a 149; Josefo, Tácito, Plínio, os Manuscritos do Mar Morto e as descobertas.

### Rede de home churches

- [[Home churches]]: o que é uma home church ("Igreja em Casa") e para que serve.
- [[Regras das home churches]]: as três regras da apostila (p. 57): 3 visitas seguidas, 3 faltas seguidas e cadastro completo no app.
- [[Hierarquia da rede]]: os cinco níveis, dos Pastores Presidentes ao Líder de Home Church, e os papéis dentro de cada grupo.
- [[Modelo Jetro]]: a base bíblica (Êxodo 18) dos chefes de mil, de cem, de cinquenta e de dez.
- [[Multiplicação]]: como uma home church gera outras e como o líder sobe de nível.
- [[Tipos de home church]]: masculina, feminina ou mista; online quando necessário.
- [[Checklist do líder]]: o Anexo I da apostila: a véspera, o dia e o dia seguinte do encontro.
- [[Cuidado pastoral]]: como o líder pastoreia o grupo (capítulo 3 da apostila).
- [[Ministério S.O.S]]: aconselhamento gratuito (Socorro, Oração e Sabedoria).

### Papéis

- [[Pastores Presidentes]]: Pr. Pedro e Pra. Kelle; o topo da rede e a moderação do app.
- [[Pastor de Rede]]: o líder de 1.000, só na rede de home churches.
- [[Ministro]]: o líder de 100.
- [[Discipulador]]: o líder de 50.
- [[Líder de Home Church]]: o líder de 10, a linha de frente; requisitos e tarefas.
- [[Líder em Treinamento]]: o LT, que pode virar líder quando a home church multiplicar.
- [[Secretário de Home Church]]: relatórios, a lista da semana e o grupo do WhatsApp.
- [[Anfitrião]]: quem oferece o espaço e acolhe.
- [[Coordenação de Home Churches]]: quem organiza a rede no dia a dia.
- [[Líder de ministério]]: quem monta as escalas e põe as pessoas na equipe.
- [[Moderação do app]]: o acesso dos pastores, que liga as funções nas contas.

### Ministérios

- [[Ministérios]]: as equipes em que se serve e as que ainda vão chegar.
- [[Escalas]]: a escala hoje e no app novo: disponibilidade, troca direta, pedido de substituição e o meio-termo a confirmar.
- [[Escala do altar]]: onde o projeto começou, a lista do WhatsApp dos homens do altar.
- [[Staff]]: os que servem no culto; a líder é a Uleica; usa o Voluts.
- [[Consolidação]]: quem recebe as pessoas no altar e manda os contatos aos líderes.
- [[Intercessão]]: os que oram; para onde vão os pedidos de oração.
- [[Kids]]: o cuidado das crianças nos cultos; hoje pelo My Kids.

### Referências

- [[App atual (InChurch)]]: o App BNC de hoje, pelos prints, pela apostila e pela referência visual.
- [[Site atual]]: o boasnovaschurch.com de hoje, pelo arquivo de textos.
- [[My Kids]]: o app das crianças usado hoje e o que trazer dele.
- [[Voluts]]: a ferramenta de escalas do Staff e as queixas da equipe.
- [[Proposta do Staff]]: os 105 pedidos da equipe do Staff para as escalas.
- [[VAI DE LOKAL - mapa por perfil]]: o modelo de hierarquia que o Yan escolheu e os rascunhos de perfis.
- [[Open Design]]: as skills de design para refinar o site.

## Fontes

- `docs/_trabalho/contexto-da-conversa.md`: "Quem e o quê" (o Yan, o começo pelo altar, o app inteiro, a fase 1, o repositório e o Replit) e "Links" (o protótipo).
- `docs/_trabalho/registro-25-11-2026.md`: "Decisões do Yan" ("Ainda não construir nada"; as apostilas valem mais).
- Histórico do git em 16/12/2026: branches `main`, `memoria/cofre`, `claude/wonderful-dijkstra-ckczfu`, `wip/escalas-agentes` e `wip/salvamento-25-11`; commits 6ca5779 (pausa de 25/11/2026, 54 notas, protótipo versão 4), 7b32031, ea9ff7f e 90cec68 (16/12/2026).
- A lista dos arquivos de `docs/memoria/`, feita em 16/12/2026, e a abertura de cada nota.
- As regras de escrita: [[Método de trabalho]] ("Esta memória") e [[Fontes]] ("Qual fonte vale mais quando discordam").

## Por onde começar

1. [[Protótipo]]: o que a liderança vai ver, e o link.
2. [[App Boas Novas]]: o que o app novo faz, módulo por módulo.
3. [[Jornada BN]] e [[Regras das home churches]]: o caminho da igreja e as regras que o app precisa seguir.
4. [[Escalas]]: a maior dor do projeto e a troca de escala que espera o Yan.
5. [[Fontes]]: antes de escrever qualquer coisa nova.

Depois, sempre: [[Perguntas abertas]], para saber o que ainda não foi decidido, e [[Decisões]], para saber o que já foi.
