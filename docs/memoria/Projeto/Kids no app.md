---
tipo: projeto
tags:
  - projeto
  - app
  - kids
  - check-in
  - etiqueta
  - retirada
  - lgpd
  - prototipo
status: proposta
atualizado: 2026-12-16
fontes:
  - "contexto-da-conversa (Quem e o quê: Kids; Decisões de produto: funções e Kids)"
  - "registro-25-11-2026 (Kids: inspiração no My Kids, seção inteira)"
  - "protótipo v5 de 16/12/2026 (telas do Kids iguais às da v4), etapas kids · família e kids · balcão"
  - "protótipo v5, telas kids e kids-balcao, etiqueta, mensagens dos botões do kids"
  - "protótipo v5, home, Mais, painel da moderação, pessoas e funções, registro de acessos"
  - "protótipo v5, mapa dos processos e ordem de construção"
  - "workflow wf_bb305543 (rascunhos de perfis A, B e C, não aprovados)"
  - "SPEC.md (seção 1, Produto)"
  - "skill metodo-lokal (Mensagem automática; Segredo e dado pessoal)"
---

# Kids no app

Esta nota mostra como o Kids aparece no app novo, tela por tela. A decisão é curta: o app terá o Kids "com check-in, controle dos pais e retirada", com "etiqueta na impressora de etiquetas", e o [[My Kids]], que a igreja usa hoje por fora, serve de inspiração. O Yan pediu para não construir ainda. Todo o resto é desenho do [[Protótipo]] e recomendação do registro de 25/11/2026, ainda sem aprovação: os pais fazem o check-in pelo app, a equipe confirma no balcão e imprime as etiquetas, a retirada é feita com um código e cada entrega fica registrada sem poder ser apagada. Faltam decidir as salas, as faixas de idade, a impressora e, principalmente, quem pode ver os dados das crianças. O ministério em si está em [[Kids]].

## O que está decidido

- **O módulo:** "Kids, com check-in, controle dos pais e retirada" (contexto da conversa, "Quem e o quê").
- **A etiqueta e a inspiração:** "**Kids:** etiqueta na impressora de etiquetas, controle dos pais e retirada. O My Kids, usado hoje por fora, serve de inspiração." (contexto da conversa, "Decisões de produto")
- **A função:** "equipe do kids" é uma das funções que a moderação liga nas contas comuns (contexto da conversa). Ver [[Moderação do app]] e [[Perfis e permissões]].
- **O momento:** "O Yan pediu para usar o My Kids como inspiração e trazer isso para dentro do app. **Ainda não construir.**" (registro de 25/11/2026)

## O caminho no protótipo

O mapa dos processos resume o Kids em cinco passos (tela "mapa dos processos"):

**Check-in** ("os pais, pelo app") → **Balcão confirma** ("e imprime as etiquetas") → **Na sala** ("alergias à vista da equipe") → **Retirada** ("só com o código do responsável") → **Registro de entrega** ("não se apaga").

Na versão 5, as duas etapas do Kids formam a parte "kids" (etapas 16 e 17 das 21) e trazem estas notas:
- **Etapa "kids · família", vista como membro:** "Os pais fazem o check-in dos filhos pelo app."; "Cada entrada gera um código de retirada. Só quem tem o código retira."; "Alergias e cuidados aparecem para a equipe na hora da entrada." Para que serve: "Dá segurança aos pais: eles fazem o check-in dos filhos pelo celular, e só quem tem o código retira a criança." Quem usa: "Pais e responsáveis." Como é hoje: "Hoje o Kids usa um app separado, o My Kids, que serviu de inspiração."
- **Etapa "kids · balcão", vista como equipe do kids:** "A equipe confirma a entrada e imprime as etiquetas: uma na criança e outra com o responsável, com o mesmo código."; "Na saída, confere o código do responsável."; "Toda entrega fica registrada (a quem, a hora e quem conferiu) e não pode ser apagada." Para que serve: "A tela da equipe na entrada da sala: confirma a chegada, imprime as etiquetas e confere o código na saída." Quem usa: "Equipe do Kids."
- **Na capa da versão 5**, em "o que muda para a igreja": hoje, "O Kids usa um app separado, o My Kids."; no app, "Check-in pelos pais, etiqueta impressa e retirada só com o código, dentro do app da igreja."

O passo "Na sala" não tem tela própria: as alergias aparecem no balcão, na hora da entrada.

## Tela por tela (protótipo, proposta)

Todos os nomes são de exemplo: o protótipo avisa, na capa e no painel, "dados de exemplo · nenhuma pessoa real". A família é a "Família Prado", e a pessoa da equipe é "Juliana Rocha".

### Por onde se chega

- **Quem tem conta:** pelo atalho "Kids" na home, entre Home church, Escala, Oração, Jornada e Contribua, ou pelo item "Kids" no menu do Mais.
- **Quem é da equipe do kids:** pelo cartão da função na home, que mostra "Equipe do kids · Balcão de entrada" e o lembrete "domingo · culto das 10h"; e pelo bloco "suas funções" do Mais, com "Equipe do kids" e "Balcão de entrada".
- **A moderação** (no protótipo, o perfil "pastores (moderação)"): pelo item "Kids" do menu do painel no computador, que abre direto o balcão.
- **Quem não tem a função:** vê o aviso "esta área é de quem tem a função “equipe do kids”" e "A moderação liga as funções em qualquer conta. O login continua o mesmo."

### Os pais: "seus filhos" (tela kids · família)

1. **Os filhos:** "Miguel · 4 anos", "Sala Maternal", com o alerta "alergia a amendoim"; e "Alice · 7 anos", "Sala Kids 2".
2. **O check-in:** um cartão "domingo, 29 nov · culto das 10h" com "Faça antes de chegar e só confirme no balcão." e o botão "Fazer check-in dos dois". Depois do toque: "Check-in feito. Leve as crianças até o balcão do kids."
3. **O código de retirada:** depois do check-in, aparece um QR com o código "4821" e a frase "Mostre este código na saída. Só quem tem o código retira as crianças." Um selo mostra "na sala desde 9:52" e, depois da saída, "entregues às 11:58".
4. **Quem pode retirar:** "Ana Luiza Prado · você" e "Carlos Prado · pai", os dois marcados como "autorizado".
5. **Mais uma pessoa:** o botão "Adicionar pessoa autorizada" explica: "Cadastra outra pessoa autorizada, com foto do documento conferida pela equipe."

### A equipe: o balcão de entrada (tela kids · balcão)

1. **O culto:** "kids · balcão de entrada", "domingo, 29 nov", "Culto das 10h · BN Estoril".
2. **As salas e a lotação:** Maternal "8 de 12", Kids 1 "10 de 15" e Kids 2 "6 de 15". São exemplos: as salas reais ainda não foram informadas.
3. **A busca:** "Buscar família ou código".
4. **Chegando agora:** a Família Prado com o selo "check-in feito no app", cada criança com a sala e a alergia à vista, e o botão "Confirmar entrada". Depois do toque: "Entrada confirmada. Miguel na Maternal, Alice na Kids 2.", e o selo muda para "na sala".

### As etiquetas (tela kids · balcão)

- Depois da entrada, a tela mostra as etiquetas: uma para cada criança e uma para o responsável. Todas têm o mesmo código, "4821", como diz o comentário do código: "a da criança e a do responsável têm o mesmo código".
- A da criança leva o nome, a sala, o código, a alergia (quando há) e "29/11 · 10h · BN Kids". A do responsável leva "Família Prado", "Responsável" e "Comprovante de retirada".
- O botão "Imprimir etiquetas" mostra "Imprimindo 3 etiquetas: Miguel, Alice e o comprovante do responsável." e vira "Etiquetas impressas".
- As etiquetas aparecem sempre em fundo claro, mesmo no tema escuro, porque são "papel impresso" (comentário do estilo das etiquetas).
- O protótipo não fala com nenhuma impressora: ele não tem nada conectado. O modelo da impressora é uma das decisões da fase do Kids.

### A retirada (tela kids · balcão)

1. A equipe digita o "Código do responsável" e toca em "Conferir código".
2. A tela responde: "Código confere. Miguel e Alice · responsável: Ana Luiza Prado."
3. O botão "Entregar as crianças" mostra "Crianças entregues. O registro foi guardado."
4. O registro fica na tela: "Entregues às 11:58 a Ana Luiza Prado · conferido por Juliana Rocha. Este registro não pode ser apagado."
5. O botão "Chamar responsável" explica: "Abre o WhatsApp do responsável cadastrado."

### Na moderação

- O painel mostra "64" "crianças com check-in no último domingo", com o selo "números de exemplo".
- Em "Pessoas e funções", Juliana Rocha aparece com a função de equipe do kids, e o registro de acessos mostra "Ligou “Equipe do kids” para Juliana Rocha" (exemplos).
- Na capa da versão 5, em "quem é quem no app", as funções são ligadas "pelos pastores": "Uma conta comum ganha uma função ligada pelos pastores: líder de home church, líder de escala, equipe do Kids, intercessão ou comunicação."

### No site

A seção do app no site ("baixe o aplicativo") diz: "Home churches no mapa, suas escalas, o check-in do kids, agenda, palavras e a sua Jornada BN num app só." Ver [[Site Boas Novas]].

## O que o protótipo tem e o que a recomendação pede

O registro de 25/11/2026 compara o protótipo com o que o site do My Kids diz que faz e recomenda o que trazer e onde ir além. Tudo é proposta, a confirmar. O que o My Kids faz está em [[My Kids]].

| Assunto | Protótipo (v4 e v5) | Recomendação (registro de 25/11/2026) |
|---|---|---|
| Cadastro da família | os filhos e a lista "quem pode retirar" na tela dos pais | "cadastro único da família com a lista de quem pode retirar" |
| Saída | confere só o código | "conferir o código e também se a pessoa está na lista" |
| Outra pessoa retirando | "Adicionar pessoa autorizada", "com foto do documento conferida pela equipe" | "retirada por outra pessoa autorizada na hora pelo app dos pais" (ir além) |
| Visitante | não tem tela para a criança visitante | "cadastro do visitante pelo site, por QR, sem baixar o app" |
| Salas | três salas de exemplo, com lotação | "salas por faixa etária montadas sozinhas em cada culto"; "capacidade por sala" (ir além) |
| Coordenação | a lotação das salas no balcão e um número de exemplo no painel | "painel em tempo real para a coordenação" |
| Chamar o responsável | abre o WhatsApp do responsável | "botão 'chamar o responsável' que avisa no celular dos pais" |
| Saúde | alergia, na tela e na etiqueta | "medicamentos e necessidades especiais" (ir além) |
| Relatórios | não tem | "relatórios, incluindo as famílias que deixaram de vir, que vão para a Consolidação" |
| Boas-vindas | não tem | "boas-vindas no WhatsApp com consentimento, seguindo as regras de mensagem automática do método" |
| Equipe | função ligada pela moderação, conta por conta | "perfis de acesso da equipe do kids"; "escala dos voluntários do kids integrada às escalas" (ir além) |
| Outros módulos | não tem ligação | "ligação com a Consolidação, as home churches e a Jornada" (ir além) |

Sobre a escala: o SPEC, que desenhou só as escalas, já dizia que o sistema "já nasce para vários ministérios (louvor, recepção, mídia, kids…)". Ver [[Escalas]].

Sobre as boas-vindas: o método diz que "Mensagem que não é aviso de serviço precisa de consentimento e saída registrados." e que rotina que manda WhatsApp sozinha só sobe em produção. Ver [[Método de trabalho]].

## Quem vê os dados das crianças

É o ponto mais sensível do módulo e ainda não foi decidido.

**No protótipo:** o balcão exige a função "equipe do kids", mas quem tem a moderação passa por todas as travas, inclusive a do balcão (a regra de acesso do protótipo). A função é ligada conta por conta e vale sempre, não só no dia em que a pessoa serve.

**Na recomendação do registro** (25/11/2026, "Cuidado com os dados (LGPD)"):
- "dado de criança só aparece para a equipe do kids em serviço naquele culto";
- "os pais veem só os próprios filhos";
- "toda consulta e toda mudança ficam registradas";
- "nada de dado de criança em log, em endereço de página ou em print".

**No método de trabalho:** "Dado pessoal fica fora de log, de URL e de foto de tela." e "Rota do cliente lista os campos que a tela usa, nunca espalha a linha inteira do banco."

**Nos rascunhos de perfis** (workflow wf_bb305543, 25/11/2026). Três desenhos foram escritos, mas a avaliação não terminou e nenhum foi aprovado. Ver [[Perfis e permissões]].
- **Desenho A:** "Dados das crianças (alergia, sala, quem pode retirar) nunca aparecem para líderes de escala. Proposta: só para quem da equipe do kids está escalado naquele culto e para a própria família. O poder de ver nasce da escala, como o do líder do dia."
- **Desenho B:** "Dados das crianças (nomes, alergias, quem pode retirar, código de retirada) nunca passam pelas telas de escala, nem para quem está escalado no kids. Ficam só no balcão do kids, que tem lista própria."
- **Desenho C:** "Crianças do kids (nome, sala, alergia, quem pode retirar): só para quem está escalado no kids naquele culto, durante o culto, para o líder do kids e para os pastores. A equipe digita o código do responsável e o servidor responde só “confere” ou “não confere”: a lista de códigos nunca vai para a tela. O botão “chamar responsável” só funciona para as crianças daquele culto." E, para os pastores: "o código de retirada do kids não aparece em nenhuma lista."
- **O desenho C detalha o balcão** como um poder que vem da própria escala ("estar escalado no kids naquele culto"): na janela do culto, ver as crianças com check-in feito (nome, sala e alergia), confirmar a entrada e imprimir as etiquetas, digitar o código e saber se confere, registrar a entrega e chamar o responsável. Não pode "ver a lista de códigos de retirada" nem "ver crianças fora do culto em que está escalado".
- **Nos três:** o secretário dos pastores fica, por sugestão, sem dados das crianças.
- **O Kids como ministério:** os rascunhos dizem que Kids e Comunicação "esperam o arquivo de ministérios" para virar ministério com equipe e líder. Ver [[Ministérios]].

Nesses rascunhos aparece "Kelly" para a pastora: o nome certo é Pra. Kelle. Ver [[Pastores Presidentes]].

## Pontos de atenção

1. **A retirada só pelo código.** No balcão do protótipo, o código basta. A lista "quem pode retirar" existe na tela dos pais, mas não entra na conferência da saída. A recomendação pede as duas coisas.
2. **Chamar o responsável.** O protótipo abre o WhatsApp; a recomendação fala em aviso no celular dos pais; o desenho C limita o botão às crianças daquele culto.
3. **A moderação no balcão.** O protótipo deixa a moderação abrir o balcão, e o menu do painel tem um item "Kids" que leva até ele. A recomendação limita os dados à equipe em serviço.
4. **Função fixa ou escala do dia.** O protótipo usa uma função ligada pela moderação; a recomendação e os rascunhos A e C ligam o acesso ao culto em que a pessoa está escalada.
5. **A busca por código.** O balcão do protótipo tem "Buscar família ou código". O desenho C propõe que a lista de códigos nunca apareça na tela.
6. **O que vai na etiqueta.** No protótipo, a etiqueta da criança leva a alergia. O site do My Kids, resumido no registro, diz que a etiqueta "leva nome, sala e código de segurança". As fontes não decidem se a alergia deve ir impressa.
7. **A etiqueta é obrigatória?** O My Kids trata a etiqueta como "opcional"; para o app novo, a etiqueta na impressora já está decidida.
8. **Duas etiquetas ou três.** A nota da etapa fala em "uma na criança e outra com o responsável"; na tela, com dois filhos, saem três (uma por criança e o comprovante). Não é contradição: é uma etiqueta por criança, mais a do responsável.

## O que as fontes não dizem

- Quais são as salas, as faixas de idade e a capacidade de cada sala.
- Em quais cultos e em quais unidades o Kids funciona.
- Qual impressora de etiqueta a igreja tem ou vai comprar.
- Como uma criança é cadastrada no app: quem cadastra, com quais dados e com qual autorização do responsável.
- Até que idade a criança fica no Kids.
- Como funciona o check-in de quem chega sem ter feito pelo app.
- Por quanto tempo os registros de entrega e de consulta ficam guardados.
- Se os cadastros das famílias que estão hoje no My Kids vêm para o app novo, e como.
- Quem lidera o Kids e quem forma a equipe hoje.

## Aberto

1. As salas, as faixas de idade e o modelo da impressora de etiqueta: é o que o plano pede para a liderança decidir antes da fase do Kids ("Salas, faixas de idade e o modelo da impressora de etiqueta.", tela "ordem de construção").
2. Se a saída confere só o código ou também a lista de quem pode retirar.
3. Quem vê os dados das crianças: só a equipe em serviço naquele culto, também o líder do kids, os pastores, a moderação ou o secretário.
4. Se a equipe do kids é uma função fixa ou um poder que vem da escala do dia.
5. Se o Kids vira ministério no app, com equipe, líder e escala junto com as outras.
6. Se "chamar o responsável" usa o WhatsApp ou um aviso do próprio app.
7. Quais itens da recomendação entram na primeira versão: visitante por QR, painel em tempo real, relatórios para a Consolidação e boas-vindas no WhatsApp.
8. A ordem do plano (o Kids como fase 4, depois das escalas) ainda está "para aprovação".
9. Quem liga a função "equipe do kids" numa conta: os pastores (moderação), como diz a capa da versão 5, ou o líder do Kids, como o líder de cada ministério coloca as pessoas na equipe.

Essas perguntas também estão em [[Perguntas abertas]].

## Ligações

- [[Kids]]: o ministério, o que se sabe dele e as perguntas sobre a liderança.
- [[My Kids]]: o app usado hoje por fora e o que o site dele diz que faz.
- [[Voluts]]: da mesma empresa do My Kids, usado pelo Staff nas escalas.
- [[Escalas]]: onde a escala dos voluntários do kids entraria.
- [[Consolidação]]: para onde iriam os relatórios das famílias que deixaram de vir.
- [[Perfis e permissões]] e [[Moderação do app]]: a função "equipe do kids" e quem vê dado de criança.
- [[Ministérios]]: se o Kids vira ministério no app.
- [[App atual (InChurch)]]: o app de hoje, que não faz o controle das crianças.
- [[App Boas Novas]] e [[Protótipo]]: o app novo e a prévia clicável onde estão estas telas.
- [[Site Boas Novas]]: a frase do site sobre o check-in do kids.
- [[Método de trabalho]]: as regras de dado pessoal e de mensagem automática.
- [[Decisões]] e [[Perguntas abertas]].

## Fontes

- `docs/_trabalho/contexto-da-conversa.md`: "Quem e o quê" (Kids com check-in, controle dos pais e retirada); "Decisões de produto" (função "equipe do kids"; etiqueta na impressora de etiquetas; My Kids como inspiração).
- `docs/_trabalho/registro-25-11-2026.md`: seção "Kids: inspiração no My Kids (pedido do Yan, 25/11/2026)" inteira ("Ainda não construir", o que o site do My Kids diz que faz, o que o protótipo já tem, a recomendação para trazer, onde ir além, cuidado com os dados).
- `docs/_trabalho/prototipo/prototipo-boasnovas.html`, versão 5 de 16/12/2026 (proposta; as telas do Kids não mudaram desde a versão 4):
  - capa: aviso de dados de exemplo, "o que muda para a igreja" e "quem é quem no app";
  - a equipe do kids nos perfis, nas funções e na lista de pessoas;
  - etapas "kids · família" e "kids · balcão" (notas, "para que serve", "quem usa" e "como é hoje");
  - a regra de acesso: a moderação passa por todas as travas;
  - aviso para quem não tem a função;
  - a etiqueta e o estilo das etiquetas;
  - cartão da função e atalho na home; o item "Kids" e o bloco "suas funções" no Mais;
  - telas kids · família e kids · balcão (entrada, etiquetas e retirada);
  - o menu, o painel e o registro de acessos da moderação;
  - o caminho do Kids no mapa dos processos;
  - a fase "Kids" da ordem de construção;
  - a frase do site sobre o app;
  - as mensagens de cada botão do Kids.
- `docs/_trabalho/workflows/wf_bb305543-d07-journal.jsonl`: rascunhos de perfis A, B e C (privacidade dos dados das crianças; o balcão do kids no desenho C; o secretário). Não aprovados.
- `SPEC.md`: seção 1, "Produto" (o sistema de escalas "já nasce para vários ministérios").
- `.claude/skills/metodo-lokal/SKILL.md`: seções "Mensagem automática" e "Segredo e dado pessoal".
- Lista geral das fontes: [[Fontes]].
