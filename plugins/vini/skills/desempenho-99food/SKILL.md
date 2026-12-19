---
name: "desempenho-99food"
description: "Lê a página Desempenho do 99Food Admin (lojas, vendas, atendimento de pedidos, tempo conectado, tráfego, ofertas, itens, clientes) e entrega o diagnóstico por loja com ações. Use na análise semanal, na leitura diária ou quando perguntarem como está a 99Food."
---

# Desempenho 99Food

Rotina de leitura do desempenho de cada loja na 99Food. Objetivo: achar onde a loja perde pedido ou margem e transformar cada ponto em uma ação com dono. Vale para qualquer empresa. Só lê e analisa: não muda preço, oferta, anúncio nem cardápio.

Fale em português do Brasil, direto, em frases curtas.

## 1. Configuração

Procure, nesta ordem: a skill `vini-<marca>`, as instruções e documentos do projeto ("config", "configuração"), e a memória. Você precisa de:

- **Canal ativo**: a empresa vende na 99Food? Se a configuração disser que não, encerre sem abrir o navegador.
- **Signatário** (a conta/empresa no topo do Admin) e as **marcas** da empresa.
- **Lojas**: o nome exato de cada loja como aparece no Admin. Ele costuma não dizer a cidade, e lojas diferentes podem ter nomes iguais: a configuração deve dizer qual é qual. Lojas que não entram na análise (outras marcas, fechadas permanentemente).
- **Navegador** em que o Admin está logado.
- **Margens**: mínima, ideal e desejada por pedido; impostos e custo fixo (%); comissão e taxas da 99; entrega própria ou da plataforma.
- **Metas**, se houver, e **quem recebe** (dono, gerente de cada loja, por onde avisar, quem cuida de operação, de cardápio/preço/oferta e de imagem).

Se faltar algo essencial e a pessoa estiver presente, pergunte tudo de uma vez e peça para salvar na configuração. Em execução agendada sem ninguém, analise as lojas que têm os dados, diga quais ficaram de fora e por quê. Sem as margens, entregue a análise sem a parte de margem e avise.

## 2. Acesso

- Admin: `https://merchant.99app.com/pt-BR/manager/`. Se pedir login, não digite senha nem código: tente os outros navegadores conectados; se todos pedirem, avise que o Admin está deslogado e encerre.
- **Signatário**: confira o seletor no topo esquerdo, ao lado de "99Food Admin". Se não for o da empresa, troque antes de ler qualquer número. No signatário errado a tela mostra dados de outra empresa ou "Sem resultados".
- **Desempenho**: menu Análise → Desempenho. Endereço: `/pt-BR/manager/insights/v2`, com `tab` e `dayType` na URL.

| Aba | `tab` |
|---|---|
| Análise da loja | `shopRankV2` |
| Vendas | `sales` |
| Atendimento de pedidos | `abnormal` |
| Pedido online | `service` |
| Tráfego | `traffic` |
| Ofertas | `marketing` |
| Itens | `items` |
| Clientes | `customersV2` |

- **Período**: Hoje (tempo real), Ontem, Últimos 7 dias, Últimos 30 dias, Personalizado. Na URL, `dayType=4` é hoje e `dayType=2` é 7 dias. Ao trocar de aba o período pode voltar para "Hoje": confira a linha "Datas selecionadas" em cada aba antes de anotar um número. A aba Clientes não segue o seletor (usa os últimos 30 dias).
- **Marca e loja**: no topo direito há o "Modo de marca" e o seletor "Todas as marcas". Os números das abas somam todas as lojas e marcas selecionadas. Para analisar uma loja, filtre a marca e a loja; a aba Análise da loja já traz uma linha por loja ("Classificação da loja" e "Lista de lojas", com busca por nome ou ID).
- Leia pelo texto da página. As páginas demoram alguns segundos. Se aparecer "Não foi possível carregar dados no momento" ou "Carregando", espere e recarregue uma vez; se continuar, registre que aquele bloco não carregou em vez de assumir zero.
- Feche o aviso "Agora você pode ver os dados de hoje em tempo real" em "Entendi".
- Gráficos (como o funil de Tráfego) podem não trazer os números no texto. Passe o mouse ou use uma captura de tela para ler; se não conseguir, diga que não leu.
- **Pontuação de qualidade** fica em outra página (`/pt-BR/manager/quality-score`). Se a loja tiver pontuação, inclua; se disser que não há pontuação para o período, apenas registre.

## 3. O que ler em cada aba

**Análise da loja**: status de cada loja (aberta, desconectada, temporariamente fechada, fechada, fechada permanentemente, suspensa, sob controle da plataforma). Por loja: vendas realizadas, receita de vendas, ganhos estimados da loja, taxa de cancelamento por parte da loja, taxa de pedidos não preparados no prazo, tempo médio de preparo.

**Vendas**: ganhos estimados de vendas, pedidos finalizados, ganhos estimados da loja (o que fica para a loja), valor médio dos pedidos, vendas de novos clientes, valor da liquidação; métricas de despesas; horários e dias com mais vendas.

**Atendimento de pedidos**: cancelados por parte da loja (quantidade, taxa, valor perdido) e motivos; não aceitos no prazo; pedidos com itens incorretos ou faltando; não preparados no prazo (quantidade e taxa); tempo médio de preparo.

**Pedido online**: horas conectado por dia, horas conectado nos horários de alta demanda, taxa de tempo conectado no pico, taxa média de status conectado.

**Tráfego**: funil exposição → visita → carrinho → checkout → pagos, período atual contra o anterior; conversão de exposição para pagamento e de visita para pagamento.

**Ofertas**: receita de pedidos em oferta e participação na receita total; pedidos em oferta; despesas da loja com ofertas; recompensas da 99Food; despesa da loja por pedido; receita de clientes novos contra recorrentes; comparação por tipo (itens promocionais, entrega grátis, cupom) com pedidos, receita, despesa da loja e despesa da 99.

**Itens**: mais vendidos, maior receita e menos vendidos (volume, receita, preço médio); itens com maior e menor conversão de adição ao carrinho (impressões e clientes que adicionaram).

**Clientes**: total, novos, recorrentes ativos e inativos; taxa de novas compras; frequência de compra (1 pedido, 2–3, mais de 3).

## 4. Como analisar

**Funil.** Calcule a passagem de cada degrau para o seguinte e ache o que mais perde:
- Exposição ou visitas caindo → visibilidade: loja desconectada ou fechada, tempo de preparo, nota, ofertas.
- Visita e não põe no carrinho → cardápio: foto, descrição, preço, organização.
- Checkout e não paga → taxa de entrega, pedido mínimo, prazo.
- Compare com o período anterior que o próprio Admin mostra.

**Tempo conectado.** Loja fora do ar no horário de pico é venda perdida. Taxa de tempo conectado no pico baixa → ação de operação, dizendo quantas horas faltaram. Lembre que a média de várias lojas inclui as fechadas: leia por loja.

**Atendimento.** Cancelamento por parte da loja: valor perdido e motivo. "Itens esgotados" → pausar item em falta. "Entregador nunca chegou" → registrar e conferir se cabe contestação. Taxa alta de pedidos não preparados no prazo → o tempo de preparo declarado está menor que o real, ou o pedido não está sendo marcado como pronto: aponte para o gerente conferir. Itens incorretos ou faltando viram chamado de pós-venda e reembolso.

**Margem das ofertas (o ponto mais importante).** Para o total e para cada tipo de oferta, despesas da loja com ofertas ÷ receita = custo da oferta em % da venda. Some esse % aos demais custos da configuração (CMV, comissão, taxas, entrega, impostos, custo fixo) e veja se sobra pelo menos a margem mínima. Aponte:
- tipos de oferta que deixam o pedido abaixo da margem mínima;
- participação dos pedidos em oferta perto de 100% (a loja só vende com desconto);
- despesa da loja por pedido contra o valor médio do pedido;
- quanto da receita em oferta vem de clientes novos e quanto de recorrentes (desconto para quem já compraria).
As recompensas da 99Food reduzem o custo da loja: desconte quando o Admin mostrar o valor. Compare também os "ganhos estimados da loja" com a receita de vendas: é o que sobra antes dos custos próprios.

**Itens.** Muita impressão e baixa conversão → rever foto, descrição ou preço. Alta conversão e pouca impressão → subir no cardápio. Conversões acima de 100% com poucas impressões são ruído: ignore.

**Clientes.** Muitos clientes de um pedido só e poucos recorrentes → a loja compra cliente com oferta e não retém. Recorrentes inativos = público para campanha de retorno.

**Cuidados na leitura.** Com poucos pedidos, variações percentuais não querem dizer nada: use 30 dias. Semana com feriado, chuva forte ou loja fechada não compara com semana normal. Não afirme causa sem dado: escreva "provável" e diga o que conferir. Não misture números de "Hoje" com números de 7 dias.

## 5. Modos

- **Leitura diária (rápida)**: Análise da loja (status e linha por loja) e Atendimento de pedidos. Avise apenas se houver alerta: loja desconectada ou fechada no horário, cancelamento por parte da loja, queda forte de vendas contra o mesmo dia da semana anterior. Sem alerta, uma linha por loja.
- **Análise semanal (completa)**: as 8 abas, por loja, em 7 dias. Use 30 dias para confirmar tendências.
- **Sob demanda**: quando perguntarem de uma loja ou de um ponto específico, leia só as abas necessárias.

## 6. Entrega

Por loja, nesta ordem e sem enrolação:

1. **Resumo em três linhas**: o que subiu, o que caiu, o que mudar.
2. **Números principais**: vendas, receita, ganhos da loja, valor médio, cancelamento, preparo no prazo, tempo conectado no pico, despesa com ofertas. Cada um com a variação.
3. **Onde perde pedido**: o degrau do funil ou o tempo fora do ar, e o motivo provável.
4. **Onde perde margem**: ofertas abaixo da margem mínima, cancelamentos e reembolsos.
5. **Ações**, no máximo cinco, cada uma com dono:
   - operação (loja conectada, preparo, cancelamento, item em falta) → gerente da loja;
   - cardápio, preço, oferta e anúncio → Vini, sempre como proposta para aprovação;
   - foto e imagem → quem cuida de mídia.

No fim, com mais de uma loja, uma tabela comparando as lojas nos números principais.

Regras:
- Informe o período, a marca e a loja filtradas e a data da leitura.
- Não envie mensagem a gerente nem a ninguém sem que a configuração autorize; sem autorização, entregue o texto pronto ao dono.
- Esta skill não executa mudanças. Preço, oferta, anúncio e cardápio são tratados nas skills próprias, com aprovação. Chamados de pós-venda são da skill `posvenda-99food`.
- Se houver painel de demandas da empresa, registre as ações nele.
- Se o Admin mudar de tela ou de endereço e algo desta skill não bater, siga pelo menu Análise → Desempenho e avise o que mudou.