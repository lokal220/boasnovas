---
tipo: referencia
tags:
  - referencia
  - voluts
  - escalas
  - staff
  - gileade
status: confirmado
atualizado: 2026-12-16
fontes:
  - "registro-25-11-2026 (Voluts: a ferramenta de escala que o Staff usa hoje, seção inteira)"
  - "registro-25-11-2026 (Proposta do Staff para as escalas: problemas da ferramenta atual)"
  - "proposta do Staff para as escalas, 25/11/2026, itens 86 a 92 (e 21, 22, 42, 53, 59, 75, 76 e 82)"
  - "site público do Voluts, voluts.com.br e voluts.com, lido em 25/11/2026 (resumo guardado no registro)"
  - "protótipo, versão 5 (16/12/2026): etapas 'minha escala' e 'montar a escala' e a capa 'o que muda para a igreja' (proposta)"
---

# Voluts

O Voluts é a ferramenta de escalas de voluntários que o Ministério Staff usa hoje, informado pelo Yan em 25/11/2026. É da Gileade Sistemas Ltda, do grupo DB1, a mesma empresa do My Kids. O que se sabe dele vem do site público, lido no mesmo dia, e dos problemas que a equipe do Staff relatou na proposta de 105 itens (itens 86 a 92). Para o app novo, esses problemas viraram três regras que nunca se quebram (proposta, a confirmar).

## Quem faz e onde

- "O site voluts.com.br redireciona para voluts.com, em espanhol. Lido em 25/11/2026." (registro)
- "Quem faz: a Gileade Sistemas Ltda, do grupo DB1. É a mesma empresa do My Kids." (registro). Ver [[My Kids]].

## O que o site afirma

Segundo o registro de 25/11/2026:
- escala automática "com um clique", baseada na disponibilidade e na preferência dos voluntários;
- "troca simples entre voluntários";
- aviso oficial pelo WhatsApp e lembretes no app;
- painel com indicadores;
- gestão de vários departamentos;
- pontos e reconhecimentos (gamificação);
- avaliação do serviço pelo voluntário;
- integração com música: Deezer, Spotify, Cifra Club e Holyrics;
- "planos por número de voluntários, de 20 a 50 (a moeda não está clara para o Brasil), com fidelidade de 12 meses e 14 dias de teste."

## O que o site não mostra

Também do registro:
- como o voluntário marca a disponibilidade;
- se a liderança aprova a troca;
- confirmação de presença e faltas;
- perfis de acesso;
- exportação de relatórios;
- os termos e a política de privacidade: "os dois links davam erro 404 no dia".

## Os problemas que o Staff relatou (itens 86 a 92)

Os itens estão no bloco "Segurança e confiabilidade do sistema" da proposta:

| Item | Texto da proposta |
|---|---|
| 86 | "Corrigir erros de inclusão de datas não selecionadas pelo voluntário." |
| 87 | "Evitar repetições indevidas de voluntários e posições." |
| 88 | "Garantir que as datas bloqueadas sejam respeitadas." |
| 89 | "Registrar quem realizou alterações nas escalas." |
| 90 | "Garantir que o calendário não perca as informações preenchidas." |
| 91 | "Impedir a publicação de escalas com conflitos não autorizados." |
| 92 | "Criar mecanismos de segurança e cópias de proteção para evitar perda de dados." |

- O registro resume: "datas incluídas que o voluntário não escolheu, dados preenchidos que se perdem" e conclui que esses problemas "são do Voluts".
- Leitura nossa: só os itens 86 e 90 descrevem um erro que já acontece ("Corrigir", "não perca"). Os outros pedem proteções e podem ser pedidos gerais, não queixas do Voluts.
- A proposta em si não cita o nome da ferramenta.

## Para o app novo: três regras que nunca se quebram

Do registro de 25/11/2026 (proposta, a confirmar):
- "a escala nunca inclui uma data bloqueada ou não marcada pelo voluntário";
- "cada marcação é gravada na hora";
- "toda mudança fica registrada com quem fez".

**No protótipo** (desde a versão 4, do commit 6ca5779, e mantido na versão 5; proposta, a confirmar): na etapa "minha escala", "A escala nunca coloca alguém numa data bloqueada ou que ele não marcou. Esse era um dos problemas da ferramenta de hoje."; na etapa "montar a escala", "toda mudança fica registrada com quem fez". Ver [[Proposta do Staff]].

**O Voluts na versão 5 do protótipo** (16/12/2026), em "como é hoje": "O Staff usa uma ferramenta de fora, o Voluts." (etapa "minha escala" e capa, "o que muda para a igreja") e "Hoje o Staff monta a escala no Voluts." (etapa "montar a escala").

**O que fica fora por enquanto:** "a parte musical (cifras e ensaios). Se o louvor precisar, ela vira um assunto à parte." (registro)

## O Voluts, o pedido do Staff e as decisões do Yan

| Assunto | No Voluts (o que o site afirma) | O que o Staff pediu | O que vale no app novo |
|---|---|---|---|
| Troca | "troca simples entre voluntários"; o site não diz se a liderança aprova | "Permitir que a liderança aprove ou recuse a troca solicitada." (item 59) | decidido: "A troca de escala é direta por enquanto, sem aprovação do líder."; o meio-termo é proposta, a confirmar. Ver [[Proposta do Staff]] |
| Montagem | escala automática "com um clique" pela disponibilidade | sugestão automática que a liderança revisa e publica (itens 75, 76 e 82) | na recomendação de fases, a sugestão automática fica para a fase 2 (proposta) |
| Avisos | WhatsApp oficial e lembretes no app | "Avaliar integração com WhatsApp, e-mail e notificações do próprio aplicativo." (item 53) | aberto; a recomendação é primeiro o aviso do app, depois o WhatsApp com consentimento (proposta) |
| Pontos e reconhecimentos | gamificação | metas de frequência (itens 21 e 22) | cuidado recomendado: "nada de ranking público de frequência: o painel mostra 'quem precisa de atenção'" (proposta) |
| Vários departamentos | gestão de vários departamentos | filtros "por ministério, equipe, liderança, culto e período" (item 42) | cada ministério vê as suas escalas; se a pessoa pode servir em mais de um ministério ainda está aberto |
| Música | Deezer, Spotify, Cifra Club e Holyrics | nada | fica fora por enquanto |

## O que as fontes não dizem

- Desde quando o Staff usa o Voluts, qual plano tem e quanto a igreja paga.
- Se "de 20 a 50" é o preço ou o número de voluntários: o registro não deixa claro.
- Se outros ministérios usam o Voluts.
- Se dá para tirar do Voluts o histórico e os cadastros, e o que fazer com eles.
- Se e quando o Staff deixa o Voluts.
- Como o Voluts trata os dados pessoais: os termos e a política de privacidade não abriam no dia.

Essas perguntas também estão em [[Perguntas abertas]].

## Discordância entre as fontes

- **Que ferramenta é essa?** Na seção "Proposta do Staff", o registro de 25/11/2026 diz: "Ainda não sabemos que ferramenta é essa." Na seção "Voluts", do mesmo dia, o Yan informa que é o Voluts. Vale a informação do Yan.

## Ligações

- [[Staff]]: o ministério que usa o Voluts.
- [[Proposta do Staff]]: os 105 itens, com os problemas da ferramenta atual.
- [[Escalas]]: as decisões e a recomendação de fases.
- [[My Kids]]: da mesma empresa.
- [[App atual (InChurch)]]: o app que hoje não faz escalas.
- [[Perfis e permissões]]: os níveis de acesso que o site do Voluts não mostra.
- [[App Boas Novas]] e [[Protótipo]].
- [[Decisões]] e [[Perguntas abertas]].

## Fontes

- `docs/_trabalho/registro-25-11-2026.md`: seção "Voluts: a ferramenta de escala que o Staff usa hoje" inteira (quem faz, o que o site afirma, o que não mostra, as três regras, o que fica fora); seção "Proposta do Staff para as escalas" ("Problemas da ferramenta atual", "Lembretes", "Cuidados" e a recomendação de fases); seção "Decisões do Yan" (troca direta).
- `docs/_trabalho/proposta-staff-escalas-2026-11-25.md`: itens 21, 22, 42, 53, 59, 75, 76, 82 e 86 a 92.
- `docs/_trabalho/prototipo/prototipo-boasnovas.html` (proposta), desde a versão 4 (commit 6ca5779) e na versão 5, publicada em 16/12/2026 no mesmo link: etapas "minha escala" e "montar a escala", da parte "escalas dos voluntários" ("como funciona na tela" e "como é hoje"); capa, "o que muda para a igreja", item Escalas.
- Site público do Voluts, lido em 25/11/2026. Só o resumo do registro está no repositório.
- Lista geral das fontes: [[Fontes]].
