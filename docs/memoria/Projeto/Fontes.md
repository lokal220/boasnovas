---
tipo: projeto
tags:
  - projeto
  - fontes
  - indice
  - apostilas
  - referencias
status: confirmado
atualizado: 2026-12-16
fontes:
  - "arquivos de docs/_trabalho/, docs/marca/, docs/skills/ e seed/ (conferidos em 16/12/2026: nome, tamanho e conteúdo)"
  - "listas de fontes (frontmatter e seção Fontes) das notas da memória: as 54 guardadas até 25/11/2026 (commit 6ca5779) e as primeiras de 16/12/2026"
  - "protótipo, versão 5 de 16/12/2026 (comentário 'De onde vem cada texto'; publicação, ver a nota Protótipo)"
  - "registro-25-11-2026 (Decisões do Yan; Onde está cada coisa)"
  - "contexto-da-conversa (regra de qual fonte vale mais; links)"
  - "histórico do git (commits que guardaram cada arquivo)"
---

# Fontes

Esta nota é o índice de tudo o que a memória usa: os arquivos de trabalho em `docs/_trabalho/`, os materiais da igreja (apostila Ekballo, apresentação CULTURA BN, curso Imersão É Tudo Sobre Ele e a arte da Jornada BN 2026), a referência visual oficial, o site boasnovaschurch.com, o Instagram @boasnovaschurch e os demais. Para cada fonte, diz o que é, o tamanho, de onde veio e onde está. A regra de desempate é do Yan: quando as fontes discordam, valem as apostilas, depois o registro de 25/11/2026 e depois o contexto da conversa. Vários originais (os PDFs, a arte da Jornada, os prints do app atual e o mapa da VAI DE LOKAL) estão fora do repositório.

## Qual fonte vale mais quando discordam

**A regra, nas palavras das fontes:**
- O Yan, em 25/11/2026: "nas apostilas vai ter mais informações precisas do que as que eu passei" (registro de 25/11/2026).
- O registro: "Quando este arquivo e as apostilas discordarem, as apostilas mandam."
- O contexto da conversa: "Quando os dois discordarem, vale o mais novo. Quando o Yan e as apostilas discordarem, valem as apostilas, palavra dele." O "mais novo" é o registro.

**A ordem:**
1. **As apostilas.** A apostila Ekballo 2026-1 é a única que as fontes chamam de apostila. Tratar no mesmo nível os outros materiais oficiais da igreja (a apresentação CULTURA BN, o curso Imersão É Tudo Sobre Ele e a arte da Jornada BN 2026) é leitura nossa (proposta, a confirmar).
2. **O registro de 25/11/2026** (`registro-25-11-2026.md`).
3. **O contexto da conversa** (`contexto-da-conversa.md`).
4. **O `SPEC.md` e o código começado:** são o primeiro desenho, anterior às decisões de 25/11/2026, e perdem para os três acima. Ver [[Decisões]].

**Quando a regra não resolve:**
- **Dois materiais da igreja que discordam entre si:** nenhuma regra diz qual vale. Exemplos: os três textos de visão (CULTURA BN, apostila Ekballo e site atual) e o nome do passo 2 ("Tudo sobre Jesus" ou "Tudo sobre Ele"). Ficam em [[Perguntas abertas]].
- **O visual:** a referência visual oficial manda. O registro diz, sobre o refinamento do site: "a referência visual da igreja manda, e nenhum conteúdo é inventado"; o `SPEC.md` a chama de "Fonte da verdade". A exceção conhecida é o coração verde, em que a referência e o método discordam. Ver [[Identidade visual]].
- **O protótipo, a proposta do Staff e as recomendações do registro** são sugestões, nunca decisões. Ver [[Protótipo]] e [[Proposta do Staff]]. Exemplo: desde a versão 4, o protótipo mostra o meio-termo da troca de escala (direta antes de publicar, com aprovação depois), mas a decisão registrada é "A troca de escala é direta por enquanto, sem aprovação do líder" (registro de 25/11/2026); falta o Yan confirmar. Ver [[Escalas]].
- **Transcrição e original:** as transcrições da CULTURA BN e da Imersão foram feitas por leitura automática das imagens dos slides. Quando houver dúvida, conferir no PDF original (proposta, a confirmar). As notas já fizeram isso com a p. 7 da CULTURA BN.

**Discordâncias já resolvidas por essa regra:**
- "Kelly" e Kelle: vale Kelle, das apostilas. Ver [[Pastores Presidentes]].
- 2 e 3 visitas: valem 3 visitas seguidas, da apostila (p. 57 impressa). Desde 16/12/2026, todas as telas de home church do protótipo dizem 3 visitas seguidas (antes diziam 2). Ver [[Regras das home churches]].
- As visitas do Ministro: o registro resume "o ideal é uma vez por semana"; a apostila diz "pelo menos uma visita por semana". Vale a apostila. Ver [[Ministro]].
- As 3 faltas: o registro diz "sem justificativa e sem dar retorno ao líder"; a apostila diz "ou". Vale a apostila. Ver [[Regras das home churches]].

## Os arquivos de trabalho (`docs/_trabalho/`)

Tamanhos conferidos em 16/12/2026.

| Arquivo | O que é | Tamanho | De onde veio |
|---|---|---|---|
| `contexto-da-conversa.md` | "Resumo das decisões e pedidos do Yan desde o começo do projeto, para quem não viu a conversa (outras sessões, agentes, outra IA)" | 4,8 KB | escrito pela IA a partir da conversa com o Yan; guardado em 25/11/2026 (commit 6f79ee4) |
| `registro-25-11-2026.md` | "Salvamento de trabalho em andamento, antes da memória completa": decisões do Yan, hierarquia da rede, regras das home churches, ministérios, perguntas abertas, onde está cada coisa, proposta do Staff, Voluts, Kids e open-design | 15,2 KB | escrito pela IA em 25/11/2026, em cinco commits (c10c959, 7eb528b, 066cb72, 48b8902 e be1ca97) |
| `proposta-staff-escalas-2026-11-25.md` | "PROPOSTA DE MELHORIAS NO SISTEMA DE ESCALAS DO STAFF": 105 itens em 10 blocos | 9,7 KB | "Recebida pelo Yan da equipe do Ministério Staff em 25/11/2026 e repassada no chat. Texto copiado sem alteração." (commit 48b8902) |
| `cultura/cultura-bn-transcricao.json` | a apresentação CULTURA BN lida inteira: texto e descrição visual de cada uma das 56 páginas, e uma parte "organizado" com resumo, Jornada, vocabulário e dúvidas | 172 KB | leitura automática das imagens do PDF ("56 slides lidos", nenhum faltando); o PDF veio por upload na conversa; guardado em 25/11/2026 (commit c10c959) |
| `ekballo/apostila-ekballo-2026-1.txt` | o texto da apostila "Ekballo: enviados para fora", edição 2026-1 (63 páginas) | 129 KB | tirado do PDF que veio por upload na conversa; a página impressa é a página do PDF menos 1; guardado em 25/11/2026 (commit c10c959) |
| `tudo-sobre-ele/imersao-tudo-sobre-ele-transcricao.json` | o curso Imersão É Tudo Sobre Ele lido inteiro (149 slides), organizado por módulo, com a página de cada fato | 290 KB | leitura automática das imagens do PDF ("149 slides lidos", nenhum faltando); o PDF foi enviado pelo Yan; guardado em 25/11/2026 (commit be1ca97) |
| `prototipo/prototipo-boasnovas.html` | o protótipo clicável do app e do site, versão local, que bate com a publicada nos trechos conferidos em 16/12/2026 (1.952 linhas) | 558 KB | feito pela IA; a versão 4 foi guardada em 25/11/2026 (commit 6ca5779, 540 KB) e a versão 5 em 16/12/2026 (commit 7b32031), com dois ajustes no mesmo dia (commits ea9ff7f, as 3 visitas seguidas, e 90cec68, o cadastro em 4 passos); é proposta |
| `site-atual/textos-pt.txt` | os textos públicos do site atual, no formato "chave = texto" (1.260 linhas) | 74 KB | o site boasnovaschurch.com, da plataforma InChurch; segundo o comentário "De onde vem cada texto" do protótipo, é o "arquivo público de textos (boasnovaschurch.com/assets/s313/i18n/pt.json)"; guardado em 25/11/2026 (commit c10c959). "As entradas Projeto Vida, Joel Pereira, Tribe e Atitude são sobra de outra igreja." |
| `workflows/wf_bb305543-d07-journal.jsonl` | rodada de perfis e permissões, parada na pausa: desenhos "A: fiel ao mapa", "B: a igreja no domingo" e "C: o que pode dar errado", e o começo dos juízes | 151 KB | rascunho (proposta); ainda escreve "Kelly" |
| `workflows/wf_2c3ec68f-a5e-journal.jsonl` | rodada de revisão do site ("revisar: telas" e "revisar: identidade"): só o começo | 0,4 KB | rascunho, sem resultado |
| `workflows/wf_bdc2729b-f86-journal.jsonl` | rodada de leitura da Imersão (slides 1-19 e 20-38): só o começo | 0,4 KB | rascunho; a transcrição completa está em `tudo-sobre-ele/` |

O registro de 25/11/2026 descreve os três diários como "os resultados parciais das rodadas paradas na pausa". O commit que guardou parte desse material se chama "Guarda as decisões de 25/11 e o material caro de refazer" (c10c959).

## Os materiais da igreja

| Material | O que é | Onde está | Notas que citam (aprox.) |
|---|---|---|---|
| **Apostila Ekballo 2026-1** | "Ekballo: enviados para fora", curso de formação de líderes de home church: 63 páginas no PDF, quatro capítulos, as regras (p. 57 impressa) e o checklist (anexo I, p. 61 impressa) | texto em `docs/_trabalho/ekballo/`; o PDF (upload `53905837-Apostila_Ekballo_-_Lideres_de_Home_Church_-_2026-1.pdf`) está fora do repositório | 40 |
| **Apresentação CULTURA BN** | "um PDF de 56 páginas exportado do PowerPoint, em formato 2:1": missão, visão, valores, a Jornada BN (p. 7), crenças e doutrina | transcrição em `docs/_trabalho/cultura/`; o PDF (upload `056402f2-CULTURA_BN.pdf`) está fora do repositório | 27 |
| **Arte da Jornada BN 2026** | imagem com os 12 passos, as anotações à mão e a marca "BNC//26", enviada pelo Yan em 25/11/2026 | só fora do repositório (upload `cd5a0a73-image.jpg`); não há transcrição guardada | 18 |
| **Curso Imersão É Tudo Sobre Ele** | "TUDO_SOBRE_ELE_ATUALIZADO_leve.pdf", 149 slides em tela larga: o curso do passo 2 da Jornada | transcrição em `docs/_trabalho/tudo-sobre-ele/`; o PDF (upload `f00909fe-TUDO_SOBRE_ELE_ATUALIZADO_leve.pdf`) está fora do repositório | 9 |

Ver [[Ekballo]], [[Apresentação Cultura BN]], [[Jornada BN]] e [[Imersão É Tudo Sobre Ele]].

## Outras fontes dentro do repositório

- **`docs/marca/referencia-visual-boas-novas.html`:** a "Referência Visual Boas Novas", que o contexto chama de "Referência visual oficial".
  - Coleta de 23/11/2026, no Instagram público @boasnovaschurch: 12 posts e 36 capas de reels, com as cores medidas por pixel. Ver [[Identidade visual]].
  - 2,1 MB, com 32 imagens dentro do próprio arquivo.
  - Partes: quem fala, paleta medida, papéis do tipo, como se monta, a emoção vem da foto, a marca na tela, o que foi visto e pronto para código, além do "Sistema de escala" e de uma parte sobre o app que já existe.
  - A página diz: "Os mesmos arquivos estão na pasta imagens, ao lado deste arquivo." Essa pasta não está no repositório.
- **`docs/marca/simbolo-burst.svg`:** o símbolo da igreja, "vetorizado do arquivo oficial do site" (`SPEC.md`), 332 bytes.
- **`docs/skills/`:** `brand-extract.SKILL.md` e `frontend-design.SKILL.md`, as skills de design "Já usadas" (registro de 25/11/2026). Ver [[Open Design]].
- **`seed/lista-whatsapp-nov-dez-2026.txt`:** a lista da escala do altar no WhatsApp, de novembro e dezembro de 2026 (104 linhas). A memória usa só o formato: "Nenhum nome foi copiado." Ver [[Escala do altar]].
- **`seed/membros.json` e `seed/esperado.json`:** os dados iniciais do código das escalas, com nomes de pessoas. A memória não copia esses nomes.
- **`SPEC.md`:** o primeiro desenho do sistema de escalas, anterior às decisões de 25/11/2026. Ver [[Método de trabalho]].
- **`.claude/skills/metodo-lokal/`:** o método de trabalho do Yan. Ver [[Método de trabalho]].

## Fontes de fora do repositório

- **Site atual, boasnovaschurch.com:** feito na plataforma InChurch (rodapé "Copyrights © 2025 inChurch"). Os textos estão em `site-atual/textos-pt.txt`. Ver [[Site atual]].
- **Instagram @boasnovaschurch:** "Boas Novas / Lugar de pessoas improváveis", 97,2 mil seguidores na coleta de 23/11/2026. A bio traz os horários dos cultos. Foi a base da referência visual. Ver [[Boas Novas Church]] e [[Identidade visual]].
- **App atual (App BNC, da InChurch):** seis prints, `01-menu-mais.jpg`, `02-menu-mais-perfil.jpg`, `03-palavras.jpg`, `04-agenda-lista.jpg`, `05-agenda-destaque.jpg` e `06-home.jpg`. As notas citam o caminho `docs/referencias/app-bnc/`, mas essa pasta não está no repositório (nem em outra branch) em 16/12/2026. Ver [[App atual (InChurch)]].
- **Mapa da VAI DE LOKAL por perfil:** "arquivo enviado pelo Yan, fora do repositório"; as notas citam as seções 1 a 4 e 7. Ver [[VAI DE LOKAL - mapa por perfil]].
- **Sites lidos em 25/11/2026** (o que cada empresa afirma, não o que foi testado):
  - voluts.com.br, que redireciona para voluts.com: a ferramenta de escala do Staff. Ver [[Voluts]];
  - appmykids.com.br: o app de Kids usado hoje. Ver [[My Kids]];
  - github.com/nexu-io/open-design: as skills para refinar o site; o registro cita o endereço e as skills, mas não diz em que dia o site foi lido. Ver [[Open Design]].
- **Protótipo publicado:** https://claude.ai/artifact/DnQbJ9Lq4iPqTjoezaQFvs, aberto a qualquer pessoa que tenha o link. A versão publicada é a 5, de 16/12/2026, feita para o Yan apresentar ao pastor: capa de visão geral e 21 telas em 6 partes. Em 25/11/2026 o registro dizia "versão 2, já com o site". Ver [[Protótipo]].
- **A conversa com o Yan:** chega à memória só pelo contexto da conversa e pelo registro de 25/11/2026.

## Quanto cada fonte aparece nas notas

Contagem aproximada, feita por busca de palavras na lista de fontes do cabeçalho de 63 notas (uma nota conta uma vez por fonte). Não são só as de 25/11/2026: o histórico do git mostra 54 notas guardadas até essa data (commit 6ca5779); as outras 9 seriam das primeiras notas de 16/12/2026 (a confirmar). As notas escritas depois não entram na conta:

| Fonte | Notas |
|---|---|
| apostila Ekballo 2026-1 | 40 |
| registro de 25/11/2026 | 31 |
| protótipo | 30 |
| apresentação CULTURA BN | 27 |
| contexto da conversa | 25 |
| arte da Jornada BN 2026 | 18 |
| prints do app atual | 16 |
| site atual (`textos-pt.txt`) | 13 |
| referência visual oficial | 9 |
| curso Imersão É Tudo Sobre Ele | 9 |
| proposta do Staff | 4 |
| lista do WhatsApp do altar | 4 |
| `SPEC.md`, método, símbolo e mapa da VAI DE LOKAL | 1 cada |

## O que falta guardar (proposta, a confirmar)

As notas citam fontes que não estão no repositório. Guardar estas evitaria depender de uploads da conversa:
- os seis prints do app atual, no caminho que as notas já citam (`docs/referencias/app-bnc/`);
- a arte da Jornada BN 2026, que não tem transcrição;
- a pasta `imagens` da referência visual;
- o mapa da VAI DE LOKAL por perfil.

## Ligações

- [[Decisões]]: as decisões, com a fonte de cada uma.
- [[Perguntas abertas]]: o que as fontes não respondem, e onde elas discordam sem regra.
- [[Método de trabalho]]: a skill, o `SPEC.md` e o estado do repositório.
- [[Ekballo]], [[Apresentação Cultura BN]], [[Imersão É Tudo Sobre Ele]] e [[Jornada BN]]: os materiais da igreja.
- [[Identidade visual]] e [[Boas Novas Church]]: a referência visual e o Instagram.
- [[Site atual]] e [[App atual (InChurch)]]: o que existe hoje.
- [[Protótipo]], [[App Boas Novas]] e [[Site Boas Novas]]: o que está sendo proposto.
- [[Proposta do Staff]], [[Voluts]], [[My Kids]], [[Open Design]] e [[VAI DE LOKAL - mapa por perfil]]: as fontes de fora.
- [[Escala do altar]]: a lista do WhatsApp.

## Fontes

- Os arquivos listados acima, conferidos em 16/12/2026 (nome, tamanho em bytes, número de linhas e, nos arquivos JSON, os campos de resumo e de páginas faltando).
- As listas de fontes de todas as notas de `docs/memoria/`, no cabeçalho e na seção "Fontes".
- `docs/_trabalho/registro-25-11-2026.md`: "Decisões do Yan" (as apostilas valem mais); "Onde está cada coisa"; "Skills do open-design" (o limite); a frase de abertura.
- `docs/_trabalho/contexto-da-conversa.md`: a frase de abertura (qual fonte vale mais) e "Links".
- `docs/_trabalho/proposta-staff-escalas-2026-11-25.md`: o cabeçalho ("Recebida pelo Yan...").
- `SPEC.md`: seção 6 ("Fonte da verdade"; o símbolo burst).
- Histórico do git: commits c10c959, 7eb528b, 066cb72, 6f79ee4, 48b8902, be1ca97 e 6ca5779 (25/11/2026); 7b32031, ea9ff7f e 90cec68 (16/12/2026, versão 5 do protótipo e os dois ajustes).
- `docs/_trabalho/prototipo/prototipo-boasnovas.html`, versão 5: comentário "De onde vem cada texto" (de onde veio o `textos-pt.txt`).
- [[Protótipo]]: a publicação da versão 5 e quem abre o link (consulta ao artefato em 16/12/2026).
