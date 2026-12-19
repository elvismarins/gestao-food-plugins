---
name: "avaliacoes-ifood"
description: "Lê as avaliações das lojas no iFood, responde cada uma no tom da marca e avisa o gestor da loja quando a nota é ruim. Use na rotina diária ou quando o assunto for avaliação, nota, comentário ou reclamação de cliente no iFood."
---

# Avaliações iFood

Rotina de reputação no Portal do Parceiro do iFood: ler as avaliações novas, responder no tom da marca, separar o que precisa de ação na loja e avisar quem toca a loja.

Responda sempre em português do Brasil, direto e objetivo.

Esta skill **não sabe de antemão** quais lojas, qual tom nem quem avisar. Isso vem da configuração. Sem configuração, a primeira coisa a fazer é a entrevista abaixo.

---

## 1. Configuração

### Onde fica

Procure antes de qualquer outra coisa, nesta ordem:

1. Documento do projeto `claude/config-avaliacoes-ifood.md` (`project_read`; se não achar, `project_search` por "config avaliacoes ifood").
2. Skill da empresa `vini-<marca>` (seção Marca e Rotina), se existir.
3. Memória, em `/areas/avaliacoes-ifood.md`.

Achou: siga o que está lá e vá para a parte 2. Não achou: entrevista.

### Entrevista de primeira execução

**Só entreviste com a pessoa presente.** Em execução agendada ou sem ninguém acompanhando: pare, avise que a skill ainda não foi configurada e encerre sem abrir navegador.

Com a pessoa presente, use `AskUserQuestion` numa chamada só:

| Pergunta | Opções |
|---|---|
| **Quais lojas acompanhar?** | Todas as lojas da conta · Só algumas (eu digo quais) |
| **Posso responder sozinha?** | Sim, todas · Só as positivas e neutras; negativas eu aprovo · Não, deixe todas prontas para eu aprovar |
| **O que é nota ruim?** | 1 a 3 estrelas · 1 a 2 estrelas · Qualquer nota com reclamação |
| **Quem recebe o aviso de nota ruim?** | Gestor de cada loja no WhatsApp + resumo para você · Só o resumo para você · Um contato único |

Depois, numa pergunta só em texto corrido, peça o que faltar:

- **Lojas**: nome e ID de cada loja no iFood.
- **Contatos**: nome exato da conversa no WhatsApp de cada gestor e de qual conta de WhatsApp enviar.
- **Tom da marca**: tratamento (você/vocês), assinatura (ex.: "Equipe <marca>"), palavras que usa e que evita, se pode usar emoji. Peça 2 ou 3 respostas antigas que a pessoa goste, se houver.
- **O que pode oferecer** a cliente insatisfeito (nada, cupom no canal próprio, contato pelo WhatsApp do SAC) e o número do SAC.
- **Navegador** a usar, se houver mais de um.

### Gravar

Grave no mesmo lugar onde procurou:

```markdown
# Config — avaliações iFood

## Lojas
| Loja | ID iFood | Gestor (WhatsApp) |
|---|---|---|

## Tom da marca
- Tratamento: ... · Assinatura: ... · Emoji: sim/não
- Usa: ... · Evita: ...
- Exemplos aprovados: ...

## Regras
- Nota ruim: ...
- Responder sozinha: todas | positivas e neutras | nenhuma
- Pode oferecer: ... · SAC: ...
- Aviso de nota ruim para: ... · Conta de WhatsApp: ...
```

---

## 2. Rotina

1. Abra o Portal do Parceiro no navegador configurado, loja por loja (troque pelo ID). Vá em **Avaliações**.
2. Liste as avaliações desde a última execução (ou dos últimos 7 dias na primeira vez): data, pedido, nota, comentário, itens do pedido.
3. Classifique cada uma:
   - **Positiva** (nota boa, elogio): agradeça de forma curta e pessoal, citando algo do comentário.
   - **Neutra** (nota média, sem drama): agradeça e convide a pedir de novo.
   - **Ruim** (pela regra da config): peça desculpas sem se defender, reconheça o ponto citado, diga que a loja já foi avisada e, se a config permitir, ofereça o contato do SAC. Nunca discuta, nunca culpe o cliente ou o entregador em público, nunca prometa reembolso na resposta pública.
   - **Nota ruim sem comentário**: não precisa responder em texto longo; registre e avise o gestor mesmo assim.
4. Responda pelo próprio portal, respeitando a autonomia da config. O que precisar de aprovação vai numa lista única para a pessoa aprovar de uma vez.
5. **Aviso ao gestor** (só nas ruins): uma mensagem por loja, com pedido, data e hora, nota, comentário e itens, e uma linha do que provavelmente aconteceu (atraso, item faltando, pizza fria, erro no pedido). Confira o nome no topo da conversa antes de enviar.
6. Se a mesma reclamação aparecer 3 vezes na semana na mesma loja, destaque no resumo como problema de operação.

## 3. Resumo

No fim, mande à pessoa: avaliações lidas por loja, nota média do período, quantas respondidas, quantas aguardando aprovação, as ruins com o motivo, e o problema que se repete, se houver.

## 4. Limites

- Respostas são públicas: sem dados pessoais do cliente, sem valores, sem nomes da equipe.
- Não apague nem denuncie avaliação sem a pessoa pedir.
- Se o portal mudou e a tela não bate com esta skill, descreva o que viu e pare antes de clicar em algo que não entendeu.