---
name: "ads-ifood"
description: "Avalia e acompanha os anúncios do iFood (iFood Ads): entrevista de objetivo, orçamento e onde aparecer, anúncio concentrado no horário de pico ou de maior retorno com liga e desliga automático, e conta do retorno dentro da margem. Use quando o assunto for anúncio, Ads, orçamento diário, custo por visita ou ROAS no iFood."
---

# Anúncios iFood (iFood Ads)

Rotina para anunciar no iFood sem perder margem. Anúncio compra visita; só vale a pena se a visita vira pedido e o pedido ainda deixa a margem mínima. Três usos: avaliar antes de ligar, acompanhar o que está no ar e propor ajuste ou pausa. Vale para qualquer empresa.

**Regra central:** anúncio é gasto de verba. Criar, editar, pausar, reativar ou encerrar só com aprovação de quem a configuração indicar. Esta skill lê, calcula e propõe.

Fale em português do Brasil, direto, em frases curtas.

## 1. Configuração

Procure, nesta ordem: a skill `vini-<marca>`, as instruções e documentos do projeto, e a memória. Você precisa de:

- **Canal ativo**: a empresa vende no iFood? Se não, encerre sem abrir o navegador.
- **Lojas** (nome e ID), navegador e **horário de funcionamento** de cada loja, com os horários de pico.
- **Margens** por pedido depois de todos os custos: mínima, ideal e desejada; CMV, comissão, taxa de pagamento, entrega, impostos e custo fixo.
- **Verba mensal** para anúncios e metas de venda, se houver.
- **Respostas da entrevista de anúncios** (seção 1b): objetivo, orçamento, onde quer ser visto e janela de horário. Se não estiverem guardadas, faça a entrevista antes de propor qualquer coisa.
- **Quem aprova** gasto com anúncio e por onde avisar.

Sem margem e custos, não dê veredito de retorno: entregue a leitura e diga o que falta. Em execução agendada sem ninguém, faça a leitura e liste o pendente.

## 1b. Entrevista de anúncios

Faça antes de ligar o primeiro anúncio, quando a empresa ainda não respondeu, ou quando o dono quiser rever. Uma pergunta por vez, com opções prontas. Guarde as respostas na configuração da empresa (`vini-<marca>`) para não perguntar de novo.

1. **Objetivo**: o que o anúncio precisa trazer? Opções: clientes novos; mais pedidos no horário de pico; encher horário fraco; lançar loja ou produto novo; recuperar posição ou visitas que caíram. Um objetivo principal por loja: ele define como medir.
2. **Orçamento**: quanto pode investir por mês (ou por dia) e por loja? Se não souber, ofereça calcular o valor a partir da margem (seção 3) e do teste pequeno de 7 a 14 dias.
3. **Onde quer ser visto**: em quais lojas, para quem (clientes novos ou todos) e em quais áreas do app. Confira em Anúncios → "Áreas do App" o que o Portal deixa escolher. Se o iFood não deixar escolher a área, diga isso e siga com o que é configurável (loja, turnos, custo por visita).
4. **Horário**: sugira sempre a sua recomendação antes de perguntar. Padrão: **concentrar o orçamento no horário de pico da loja, ou na janela com maior chance de retorno**, em vez de deixar o anúncio ligado o dia inteiro. Mostre a janela sugerida com os números (seção 4, passo 2) e pergunte se concorda ou se prefere outra.
5. **Liga e desliga automático**: explique que o anúncio vai ligar e desligar sozinho na janela combinada, e peça o ok para esse horário fixo (seção 4b).
6. **Limites**: custo máximo por pedido aceito, prazo do teste e quando parar (por exemplo, sem pedido atribuído em 7 dias).

Ressalvas:
- Se o objetivo for encher horário fraco, a janela sugerida é o horário fraco com cozinha livre, não o pico. Diga a diferença.
- Se o pico já está com a cozinha no limite, atraso ou cancelamento altos, não sugira anúncio no pico: sugira a janela logo antes ou depois, ou arrumar a operação primeiro.
- Orçamento informado acima do que a margem permite: mostre a conta e proponha o valor que cabe.

## 2. Onde ficam no Portal

- Portal: `https://portal.ifood.com.br`. Sem digitar senha. Confira a loja no topo ("Trocar loja").
- Menu Central de Crescimento → Anúncios (`/ads`).
- **Topo**: situação do anúncio (ativo, suspenso, encerrado), quem criou e quando, e as **Recomendações** do iFood. "Suspenso" pode ser só o orçamento do dia que acabou: confira em Atividades.
- **Visão geral** (`/ads/overview`), com período (padrão últimos 7 dias): retorno por real investido (ROAS), vendas via anúncios e ticket médio, pedidos via anúncios, novos clientes e custo de aquisição, visitas via anúncios, visibilidade média (posição e quantas posições acima da orgânica), total investido, custo por pedido, custo médio por visita. Há também os blocos Funil de vendas, Clientes, Visibilidade e Consumo de orçamento na mesma página.
- **Atividades** (`/ads/history`): histórico de até 90 dias. Mostra cada "Ação feita automaticamente pelo fim do orçamento diário" (com a hora) e cada "Reativação por renovação de investimento diário". **É aqui que se vê a que horas a verba acaba.**
- **Opções do anúncio → Editar** (`/ads/plans/update`): orçamento diário (faixas prontas ou valor entre o mínimo e o máximo), otimizador de orçamento (acumula o saldo que sobra para os dias seguintes), estratégia (custo máximo por visita), **turnos em que o anúncio fica ativo**, e a estimativa contra os concorrentes. Botões "Salvar alterações" e "Encerrar anúncio". Pode abrir para ler a configuração; **não salve nem encerre sem aprovação** e saia da página sem salvar.
- Outras opções: Histórico de anúncios, Áreas do App, Regulamento, Como o pagamento é feito.
- Para comparar com o resultado geral da loja: Análise → Desempenho (skill `desempenho-ifood`).

## 3. A conta

- **Conversão do anúncio** = pedidos via anúncios ÷ visitas via anúncios. Se o Portal não mostrar pedidos ("sem dados"), use a conversão do cardápio da loja (Desempenho → Cardápio) como estimativa e diga que é estimativa.
- **Custo por pedido** = total investido ÷ pedidos via anúncios. Estimado: custo por visita ÷ conversão.
- **Custo do anúncio em % da venda** = total investido ÷ vendas via anúncios (é 1 ÷ ROAS).
- **Custo máximo por pedido**: quanto sobra do pedido médio depois de CMV, comissão, taxa de pagamento, entrega, promoções, impostos e custo fixo, menos a margem mínima. O que passar disso tira o pedido da margem.
- **Custo máximo por visita** = custo máximo por pedido × conversão. Compare com o custo por visita configurado.
- **Pedido novo ou pedido que já viria?** Anúncio só se paga com pedido incremental: cliente novo, horário ocioso, região onde a loja não aparece. Olhe novos clientes e custo de aquisição, não só o ROAS. Se a loja já está no topo da busca sem anúncio, o anúncio compra o que ela já teria.
- Se o pedido médio já carrega promoção, some o custo da promoção: anúncio em cima de promoção pesa duas vezes.

## 4. Antes de ligar (viabilidade)

Avalie e mande para aprovação, nesta ordem:

1. **Necessidade**: há motivo? Vendas abaixo da meta, loja nova, queda de visitas ou de posição, produto novo, horário fraco. Não anuncie com a cozinha no limite, com cancelamento ou atraso altos, com nota baixa ou com o cardápio convertendo mal: anúncio amplifica o que já funciona e não conserta operação.
2. **Melhor momento (janela do anúncio)**: o anúncio não fica ligado o dia inteiro. Escolha a janela assim:
   - Pegue no Desempenho os horários e dias com mais vendas e a conversão por horário, e o horário de pico da configuração.
   - **Janela padrão = horário de pico**, onde há mais gente pedindo e a visita vira pedido.
   - Se outra faixa tiver retorno melhor (conversão mais alta, custo por pedido menor, mais cliente novo, concorrência menor), proponha essa faixa e mostre a comparação.
   - Só inclua horário em que a loja tem capacidade de produzir e entregar no prazo.
   - Confira que o orçamento dura a janela inteira: visitas que a verba compra = orçamento diário ÷ custo por visita. Se acabar antes do fim da janela, aumente a verba, baixe o custo por visita ou encurte a janela.
   - Dias da semana: se a verba for curta, concentre nos dias mais fortes.
3. **Custo**: custo máximo por pedido que mantém a margem mínima → custo máximo por visita → orçamento diário. Comece pequeno, com prazo de teste (7 a 14 dias).
4. **Como medir**: anote antes as visitas, a conversão, os pedidos e os novos clientes da loja, para comparar depois.

Entregue a proposta com objetivo, orçamento, custo por visita, janela de horário (com o motivo), como vai ligar e desligar, prazo do teste e critério de parada. Só depois do ok, configure, mostre o que ficou e marque a revisão.

## 4b. Liga e desliga automático

O anúncio deve entrar e sair do ar sozinho na janela aprovada. Nesta ordem:

1. **Turnos do próprio iFood** (Opções do anúncio → Editar → turnos em que o anúncio fica ativo): é o caminho preferido, porque o Portal liga e desliga sem depender de ninguém. Marque só os turnos da janela aprovada.
2. **Se os turnos do Portal forem mais largos que a janela** (por exemplo, o turno do jantar cobre a noite toda e o pico é só uma parte): proponha uma tarefa agendada que ativa o anúncio no início da janela e pausa no fim. Ela só existe com o ok explícito do dono para aquele horário, aquelas lojas e aquele orçamento.
3. A tarefa agendada só faz o que foi aprovado: ativar e pausar o mesmo anúncio, sem mudar orçamento, custo por visita nem turnos. Qualquer outra mudança volta para aprovação.
4. Antes de ativar, confira que a loja está aberta e sem problema grave (fechada pela plataforma, muitos itens pausados, atraso alto). Se houver, não ative e avise.
5. A cada execução, confira no Portal como ficou e avise em uma linha ("Anúncio de <loja> ligado às <hora>" / "desligado às <hora>"). Se falhar, avise na hora: anúncio que não desligou gasta verba fora da janela.
6. Mudou o horário de funcionamento ou o pico da loja? Proponha a nova janela e peça novo ok.

## 5. Acompanhamento (anúncio no ar)

Semanal, por loja:

1. Visão geral: investido, visitas, pedidos, vendas, ROAS, novos clientes, custo por visita e por pedido, visibilidade.
2. **Atividades: a que horas o orçamento acaba em cada dia.** Se acaba antes do horário de pico da loja, a verba está sendo gasta em horário fraco e o anúncio fica fora do ar quando a loja mais vende. Proponha concentrar o anúncio na janela de pico ou de maior retorno (seção 4, passo 2) com liga e desliga automático (seção 4b), ou rever o orçamento. Confira também se o liga e desliga funcionou em todos os dias do período.
3. Configuração atual (Editar, sem salvar): orçamento, otimizador, custo por visita e turnos.
4. Faça a conta da seção 3 e dê o veredito:
   - **Manter**: pedidos novos com custo por pedido dentro do máximo.
   - **Ajustar**: retorno existe, mas turnos, orçamento ou custo por visita estão mal calibrados. Diga o ajuste.
   - **Pausar**: sem pedidos atribuídos, custo por pedido acima do máximo, ou a loja já aparece bem sem anúncio. Explique.
5. Confira se a loja ficou fechada, com item pausado ou com atraso no período: anúncio rodando com loja mal operada é verba perdida.

Cuidados na leitura:
- Poucos dias ou poucas visitas não provam nada: diga isso e use um período maior.
- "Sem dados de origem" ou de conversão não é o mesmo que zero pedido confirmado: informe exatamente o que o Portal mostra e trate o retorno como não comprovado.
- As "Recomendações" do iFood incentivam a manter ou aumentar o anúncio. Registre, mas decida pela conta da margem.

## 6. Entrega

Por loja:
1. **Resumo em três linhas**: quanto investiu, o que voltou, o que fazer.
2. **Números**: investido, visitas, pedidos, vendas, ROAS, novos clientes, custo por visita, custo por pedido, a que horas a verba acaba.
3. **Conta da margem**: custo máximo por pedido e por visita contra o real.
4. **Veredito e proposta** para aprovação (manter, ajustar turnos/orçamento/custo por visita, pausar), com o efeito esperado.

Relatório semanal: investido × vendido × valeu a pena.

Regras:
- Informe o período e a data da leitura. Estimativa vai marcada como estimativa.
- Não crie, edite, pause, reative nem encerre anúncio sem aprovação explícita. Depois de executar algo aprovado, confira no Portal e diga o que ficou.
- Se houver painel de demandas, registre a proposta como aguardando aprovação.
- Se o Portal mudar de tela, siga pelo menu Central de Crescimento → Anúncios e avise o que mudou.