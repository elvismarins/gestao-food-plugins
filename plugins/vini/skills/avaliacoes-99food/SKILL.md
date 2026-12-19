---
name: "avaliacoes-99food"
description: "Lê as avaliações das lojas na 99Food, responde cada uma no tom da marca e avisa o gestor da loja quando a nota é ruim. Use na rotina diária ou quando o assunto for avaliação, nota, comentário ou reclamação de cliente na 99Food."
---

# Avaliações 99Food

Rotina de reputação no 99Food Admin: ler as avaliações novas, responder no tom da marca, separar o que precisa de ação na loja e avisar quem toca a loja.

Responda sempre em português do Brasil, direto e objetivo.

Esta skill **não sabe de antemão** quais lojas, qual tom nem quem avisar. Isso vem da configuração. Sem configuração, faça a entrevista abaixo.

---

## 1. Configuração

### Onde fica

Procure antes de qualquer outra coisa, nesta ordem:

1. Documento do projeto `claude/config-avaliacoes-99food.md` (`project_read`; se não achar, `project_search` por "config avaliacoes 99food").
2. Configuração de avaliações do iFood (`claude/config-avaliacoes-ifood.md`) para reaproveitar tom da marca e contatos — confirme com a pessoa se vale igual para a 99.
3. Skill da empresa `vini-<marca>`, se existir.
4. Memória, em `/areas/avaliacoes-99food.md`.

Achou: siga e vá para a parte 2. Não achou: entrevista.

### Entrevista de primeira execução

**Só entreviste com a pessoa presente.** Em execução agendada sem ninguém: pare, avise que falta configurar e encerre sem abrir navegador.

Se já existir a config do iFood, pergunte só: "Uso o mesmo tom, as mesmas regras e os mesmos contatos do iFood para a 99?" e peça o ID de cada loja na 99. Se não existir, use `AskUserQuestion` numa chamada só:

| Pergunta | Opções |
|---|---|
| **Quais lojas acompanhar?** | Todas as lojas da conta · Só algumas (eu digo quais) |
| **Posso responder sozinha?** | Sim, todas · Só as positivas e neutras; negativas eu aprovo · Não, deixe todas prontas para eu aprovar |
| **O que é nota ruim?** | 1 a 3 estrelas · 1 a 2 estrelas · Qualquer nota com reclamação |
| **Quem recebe o aviso de nota ruim?** | Gestor de cada loja no WhatsApp + resumo para você · Só o resumo para você · Um contato único |

Depois, numa pergunta só, peça: nome e ID de cada loja na 99, nome exato da conversa de cada gestor no WhatsApp e de qual conta enviar, tom da marca (tratamento, assinatura, palavras que usa e evita, emoji), o que pode oferecer a cliente insatisfeito e o número do SAC, e qual navegador usar.

### Gravar

Grave no mesmo lugar onde procurou, no mesmo formato da config de avaliações do iFood (Lojas com ID 99Food, Tom da marca, Regras).

---

## 2. Rotina

1. Abra o 99Food Admin no navegador configurado e entre em cada loja. Vá na área de **avaliações** (se não estiver no menu com esse nome, procure em Clientes ou Desempenho e anote o caminho na config).
2. Liste as avaliações desde a última execução (ou dos últimos 7 dias na primeira vez): data, pedido, nota, comentário, itens.
3. Classifique e responda como na skill de avaliações do iFood:
   - **Positiva**: agradecimento curto e pessoal.
   - **Neutra**: agradece e convida a pedir de novo.
   - **Ruim**: desculpa sem se defender, reconhece o ponto, diz que a loja foi avisada e, se permitido, indica o SAC. Nunca discute, não culpa cliente nem entregador em público, não promete reembolso na resposta pública.
   - **Nota ruim sem comentário**: registre e avise o gestor.
4. Se a 99 não permitir responder pelo admin, não insista: registre as avaliações e siga para os avisos.
5. **Aviso ao gestor** (só nas ruins): uma mensagem por loja com pedido, data e hora, nota, comentário, itens e o provável motivo. Confira o nome no topo da conversa antes de enviar.
6. Reclamação que se repete 3 vezes na semana na mesma loja vira destaque de operação no resumo.
7. Reclamação sobre pedido com reembolso ou chamado aberto: cruze com a skill `posvenda-99food` para não tratar duas vezes.

## 3. Resumo

No fim: avaliações lidas por loja, nota média, respondidas, aguardando aprovação, ruins com motivo e o problema que se repete.

## 4. Limites

- Respostas públicas sem dados pessoais, valores ou nomes da equipe.
- Não apague nem denuncie avaliação sem a pessoa pedir.
- Se a tela não bater com esta skill, descreva o que viu e pare antes de clicar no que não entendeu.