---
name: "desempenho-cardapioweb"
description: "Lê o Desempenho do portal CardápioWeb (vendas, clientes, base de clientes, catálogo, descontos, cancelamentos, visão geral das lojas) e entrega o diagnóstico do canal próprio por loja com ações. Use na análise semanal, na leitura diária ou quando perguntarem como estão as vendas do cardápio próprio, do site ou do app da loja."
---

# Desempenho CardápioWeb

Rotina para ler o canal próprio da empresa (cardápio digital, site, app, balcão e mesa) no CardápioWeb. O canal próprio é onde a margem é maior, porque não paga comissão de marketplace: o objetivo é fazê-lo crescer e trazer para ele o cliente que hoje pede pelos aplicativos. Vale para qualquer empresa.

**Regra central:** esta skill só lê e propõe. Nada é alterado no portal.

Fale em português do Brasil, direto, em frases curtas.

## 1. Configuração

Procure, nesta ordem: a skill `vini-<marca>`, as instruções e documentos do projeto, e a memória. Você precisa de:

- **Canal ativo**: a empresa usa o CardápioWeb? Se não, encerre sem abrir o navegador.
- **Lojas** (nome exato de cada estabelecimento no portal) e navegador. Contas com várias empresas no mesmo login: quais estabelecimentos são desta empresa.
- **Custos do canal**: taxa do app ou do pagamento online, entrega, impostos, custo fixo, CMV; margem mínima, ideal e desejada.
- **Metas** de venda do canal e horários de funcionamento.
- **Quem recebe** o diagnóstico.

Em execução agendada sem ninguém, faça a leitura e liste o pendente.

## 2. Onde fica no portal

- Portal: `https://portal.cardapioweb.com`. Sem digitar senha: se pedir login, avise e encerre.
- **Confira o estabelecimento no topo esquerdo antes de ler.** O portal abre na última loja usada, que pode ser de outra empresa do mesmo dono. Troque pelo seletor para a loja certa.
- Menu **Desempenho** abre um submenu (e "Voltar" retorna ao menu principal):
  - **Vendas** (`/analise-vendas`): faturamento, pedidos, ticket médio, faturamento por hora comparado ao período anterior, detalhes do faturamento (produtos, taxas de entrega, de serviço, adicionais, da maquineta, descontos), análise por segmento (forma de pagamento e outros) e pedidos por funcionário.
  - **Clientes** (`/analise-clientes`): taxa de conversão dos visitantes do catálogo, taxa de recorrência, taxa de fidelidade, novos clientes, pedidos de novos × recorrentes × sem cliente identificado, histórico de visitantes do Catálogo Web.
  - **Base de clientes** (`/analise-base-clientes`): total, novos na semana e no mês, recorrência pela última compra (nunca compraram, 30, 30–60, 60–90, 90–180, mais de 180 dias) e classificação RFV.
  - **Catálogo** (`/relatorio-produtos/categorias`): abas Categorias, Produtos e Opções, com quantidade vendida, faturamento, preço médio, custo médio, custo total, lucro e margem. Tem "Exportar". (A tela "Produtos" antiga está sendo substituída por esta.)
  - **Descontos** (`/analise-descontos`): quantidade, valor, desconto médio, % de pedidos com desconto, % média do desconto, faturamento dos pedidos com desconto, por tipo de desconto.
  - **Cancelamentos** (`/analise-cancelamento`): pedidos e valor cancelados, por motivo, com a lista (quem cancelou, tipo e canal).
  - **Visão geral estabelecimentos** (`/analise-estabelecimentos`): todas as lojas do login lado a lado.
- Em cada tela há filtro de datas (o padrão é o dia de hoje: ajuste o período) e "Filtro" para tipo de pedido e canal.
- **Avaliações** (`/avaliacoes`): nota do CardápioWeb e se as avaliações aparecem no cardápio digital.
- Food marketing → Site Analytics: visitas ao site, quando estiver em uso.
- Lucro e margem do Catálogo só valem se o custo dos produtos estiver cadastrado. Sem custo, diga que a margem do portal não é confiável e use a conta da empresa.

## 3. O que ler

Período padrão: últimos 7 dias contra os 7 anteriores. Por loja:

1. Faturamento, pedidos e ticket médio; horários mais fortes e mais fracos.
2. Divisão por tipo de pedido (delivery, retirada, balcão, mesa) e forma de pagamento.
3. Conversão dos visitantes, novos clientes, recorrência.
4. Base de clientes: quantos nunca compraram e quantos estão há mais de 60 e 90 dias sem pedir.
5. Produtos e categorias que mais vendem e os que não vendem.
6. Descontos: quanto do faturamento saiu com desconto e o desconto médio.
7. Cancelamentos e motivos.
8. Comparação entre as lojas.

## 4. Como interpretar

- **Visitas altas e conversão baixa**: cardápio, foto, preço, taxa de entrega ou pedido mínimo (rotina de cardápio).
- **Poucos visitantes**: falta divulgação do link (redes, embalagem, WhatsApp, Google).
- **Muitos cadastrados que nunca compraram**: público pronto para um cupom de primeira compra (rotina de cupons).
- **Muitos clientes há mais de 60 dias sem pedir**: rotina de clientes que sumiram.
- **Desconto alto em % do faturamento**: conferir cada cupom contra a margem.
- **Pedidos sem cliente identificado** em volume: a loja perde o contato do cliente; proponha cadastrar no balcão.
- Compare a participação do canal próprio com a dos aplicativos, se houver número dos outros canais: canal próprio pequeno com aplicativos grandes é oportunidade de migrar cliente.
- Poucos pedidos no período não provam nada: use um período maior e diga isso.

## 5. Entrega

Por loja:
1. **Resumo em três linhas**: como foi, o que mais pesa, o que fazer.
2. **Números** com a variação contra o período anterior.
3. **Três a cinco ações**, dizendo qual rotina executa cada uma (cupons, cardápio, clientes que sumiram).

Regras:
- Informe a loja, o período e a data da leitura.
- Nada é alterado por esta skill.
- Se houver painel de demandas, registre as propostas como aguardando aprovação.
- Se o portal mudar de tela, siga pelo menu Desempenho e avise o que mudou.