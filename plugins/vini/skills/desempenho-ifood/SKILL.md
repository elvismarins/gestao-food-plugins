---
name: "desempenho-ifood"
description: "Lê a aba Desempenho do Portal do Parceiro do iFood (vendas, operação, negociações, cardápio, clientes, concorrência, marketing, logística) e entrega o diagnóstico por loja com ações. Use na análise semanal, na leitura diária ou quando perguntarem como está o iFood."
---

# Desempenho iFood

Rotina de leitura do desempenho de cada loja no iFood. Objetivo: achar onde a loja perde pedido ou margem e transformar cada ponto em uma ação com dono. Vale para qualquer empresa. Só lê e analisa: não muda preço, promoção, anúncio nem cardápio.

Fale em português do Brasil, direto, em frases curtas.

## 1. Configuração

Procure, nesta ordem: a skill `vini-<marca>`, as instruções e documentos do projeto ("config", "configuração"), e a memória. Você precisa de:

- **Canal ativo**: a empresa vende no iFood? Se a configuração disser que não, encerre sem abrir o navegador.
- **Lojas**: nome de cada loja como aparece no Portal e o ID da loja no iFood.
- **Navegador** em que o Portal está logado.
- **Margens**: mínima, ideal e desejada por pedido; impostos e custo fixo (%); comissão e taxa de pagamento do plano; entrega própria ou do iFood.
- **Metas**, se houver: vendas, ticket, cancelamento máximo, nota.
- **Quem recebe**: dono, gerente de cada loja, por onde avisar e quem cuida de quê (operação, cardápio/preço/campanha, imagem).

Se faltar algo essencial e a pessoa estiver presente, pergunte tudo de uma vez e peça para salvar na configuração. Em execução agendada sem ninguém, analise as lojas que têm os dados, diga quais ficaram de fora e por quê. Sem as margens, entregue a análise sem a parte de margem e avise.

## 2. Acesso

- Portal: `https://portal.ifood.com.br`. Se pedir login, não digite senha nem código: avise que o Portal está deslogado, em quais navegadores tentou, e encerre.
- **Trocar de loja**: botão com o nome da loja no topo esquerdo → "Trocar loja" → lista "Escolha a loja" (5 por página; cada loja mostra o ID). Confira o nome no topo antes de ler qualquer número.
- **Desempenho**: menu Análise → Desempenho. Cada aba tem endereço próprio:

| Aba | Endereço |
|---|---|
| Vendas | `/performance-v2/sales` |
| Operação | `/performance-v2/operation` |
| Negociações | `/performance-v2/handshake` |
| Cardápio | `/performance-v2/catalog` |
| Clientes | `/performance-v2/clients` |
| Concorrência | `/performance-v2/competition` |
| Marketing | `/performance-v2/marketing` |
| Logística | `/performance-v2/logistic` |

- **Filtros** ("Alterar filtros", no rodapé): período corrente (dia, últ. 7 dias, últ. 30 dias), mês fechado ou personalizado; canal "App e Site iFood" ou "Cardápio Digital". Padrão: últ. 7 dias, App e Site iFood. Anote sempre o filtro usado.
- Leia pelo texto da página, não por captura de tela. As páginas demoram alguns segundos para carregar; espere os números aparecerem. Tabelas são paginadas (5 por página): avance quando precisar da lista inteira.
- Concorrência usa mês fechado e Clientes potenciais usa os últimos 30 dias, qualquer que seja o filtro. Diga isso ao citar esses números.

## 3. O que ler em cada aba

**Vendas**: vendas concluídas, valor total, ticket médio e novos clientes, cada um com a variação contra o período anterior; vendas por dia; horários com mais vendas (semana e fim de semana); dias com mais vendas; vendas do dia.

**Operação**: % de pedidos cancelados e variação; motivos, separados em com e sem impacto no selo Super; % de pedidos com chamado e motivos; tempo aberto (horas e % do programado); dia com mais pedidos despachados.

**Negociações**: pedidos com problema informado após a entrega e valor; taxa de resposta da loja; quantos foram aceitos, recusados, negociados e não respondidos; enviados à arbitragem e cancelados por ela (valor); reembolsos e cupons.

**Cardápio**: o funil (visitas → visualizações → sacola → revisão → concluídos) com % de cada etapa, o % do período anterior e a comparação "Concorrência / Sua loja"; itens mais e menos vendidos (visitas, % que pediram, vendas, total); complementos mais vendidos.

**Clientes**: clientes por raio de entrega (a cada 0,5 km, com variação); perfil: novos, frequentes, em alerta (30 dias sem pedir), sumidos (90 dias) e recuperados.

**Concorrência**: tipo de cozinha da concorrência direta; faixa de ticket médio da loja contra os concorrentes; clientes potenciais por km, dentro e fora da área de entrega.

**Marketing**: pedidos com promoção e % do total; quantos têm mais de uma promoção; total investido pela loja e pelo iFood; investimento por pedido; retorno a cada real; resultado por promoção (pedidos, vendas, investimento, retorno).

**Logística**: tempo médio real de entrega contra o prometido; tempo de preparo real contra o previsto; espera do entregador na loja; cancelamentos por atraso (por dia e por km); fechamentos por acúmulo de entregadores.

## 4. Como analisar

**Funil (a base).** Calcule a passagem de cada degrau para o seguinte e ache o que mais perde:
- Visitas caindo → problema de visibilidade (loja fechada, nota, tempo e taxa de entrega, promoção com selo, raio). Não mexa em preço antes de resolver isso.
- Visitas altas e poucas visualizações → capa e organização do cardápio (categorias, mais vendidos no topo).
- Visualiza e não põe na sacola → foto, descrição e preço do item.
- Revisa e não conclui → taxa de entrega, pedido mínimo, prazo, pagamento.
- Compare com o período anterior e com a concorrência que o próprio Portal mostra. Não use percentuais de referência de fora.

**Itens.** Item com muitas visitas e baixa conversão → candidato a rever foto, descrição ou preço. Item com alta conversão e poucas visitas → candidato a subir no cardápio. Itens sem venda no período → listar.

**Operação.** Cancelamento com impacto no selo Super é prioridade. Tempo aberto abaixo de 100% do programado = venda perdida: diga quantas horas faltaram. Problemas pós-entrega recusados que viraram cancelamento na arbitragem: aponte o valor perdido.

**Margem das promoções.** Para cada promoção, investimento da loja ÷ vendas = custo da promoção em % da venda. Some esse % aos demais custos da configuração (CMV, comissão, taxa de pagamento, entrega, impostos, custo fixo) e veja se sobra pelo menos a margem mínima. Aponte:
- promoções que deixam o pedido abaixo da margem mínima;
- pedidos com mais de uma promoção acumulada;
- % dos pedidos que só saem com promoção (dependência).
O "retorno a cada real" do Portal mede venda, não lucro: não use como prova de que a promoção compensa.

**Clientes e raio.** Onde estão os clientes atuais e onde estão os potenciais. Muitos potenciais perto e poucos clientes = oportunidade de visibilidade naquele raio. Clientes em alerta e sumidos = público para campanha de retorno.

**Logística.** Tempo real acima do prometido, preparo acima do previsto, entregador esperando na loja ou cancelamento por atraso → ação de operação. Tempo real bem abaixo do prometido → dá para declarar um tempo menor.

**Cuidados na leitura.** Com poucos pedidos no período, variações percentuais grandes não querem dizer nada: diga isso e use 30 dias. Semana com feriado, chuva forte ou loja fechada não compara com semana normal. Não afirme causa sem dado: escreva "provável" e diga o que conferir.

## 5. Modos

- **Leitura diária (rápida)**: só Vendas (dia e 7 dias) e Operação. Avise apenas se houver alerta: cancelamento com impacto no Super, chamado aberto, tempo aberto abaixo do programado, queda forte de vendas contra o mesmo dia da semana anterior. Sem alerta, uma linha por loja.
- **Análise semanal (completa)**: as 8 abas, por loja, com o filtro de 7 dias. Use 30 dias para confirmar tendências.
- **Sob demanda**: quando perguntarem de uma loja ou de um ponto específico, leia só as abas necessárias.

## 6. Entrega

Por loja, nesta ordem e sem enrolação:

1. **Resumo em três linhas**: o que subiu, o que caiu, o que mudar.
2. **Números principais**: vendas, valor, ticket, novos clientes, cancelamento, conversão do cardápio, investimento em promoção. Cada um com a variação.
3. **Onde perde pedido**: o degrau do funil e o motivo provável.
4. **Onde perde margem**: promoções abaixo da margem mínima, acúmulos, reembolsos e cancelamentos.
5. **Ações**, no máximo cinco, cada uma com dono:
   - operação (loja aberta, tempo, cancelamento, entregador) → gerente da loja;
   - cardápio, preço, promoção e anúncio → Vini, sempre como proposta para aprovação;
   - foto e imagem → quem cuida de mídia.

No fim, com mais de uma loja, uma tabela comparando as lojas nos números principais.

Regras:
- Informe o período, o filtro e a data da leitura.
- Não envie mensagem a gerente nem a ninguém sem que a configuração autorize; sem autorização, entregue o texto pronto ao dono.
- Esta skill não executa mudanças. Preço, promoção, anúncio e cardápio são tratados nas skills próprias, com aprovação.
- Se houver painel de demandas da empresa, registre as ações nele.
- Se o Portal mudar de tela ou de endereço e algo desta skill não bater, siga pelo menu Análise → Desempenho e avise o que mudou.