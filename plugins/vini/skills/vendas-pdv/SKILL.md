---
name: "vendas-pdv"
description: "Lê as vendas presenciais (salão, balcão, retirada) no sistema de caixa da loja — Saipos ou outro PDV que a empresa usar —, compara com os apps e entrega o diagnóstico com ações. Use quando o assunto for venda no salão, balcão, mesa, PDV, caixa, ou o total de vendas da loja somando todos os canais."
---

# Vendas no PDV (salão, balcão e total da loja)

O Vini não olha só os apps: a venda presencial passa pelo sistema de caixa (PDV) da loja. Esta skill lê esse sistema, junta com os canais de delivery e mostra o retrato completo de vendas. Vale para qualquer empresa e qualquer PDV. Só leitura: não lança, não cancela e não altera nada no caixa.

Fale em português do Brasil, direto, em frases curtas.

## 1. Configuração

> **Regra do Vini:** antes de perguntar, busque sozinho tudo o que der (skill `vini-<marca>`, configurações do projeto, portais, PDV, WhatsApp Web). Mostre o que achou para confirmar e pergunte, numa mensagem só, apenas o que não conseguir descobrir. Pergunta que tem padrão vem com a sugestão pronta.

Procure: a skill `vini-<marca>`, `claude/config-vendas-pdv.md` e a memória. Você precisa de:

- **Qual PDV** cada loja usa (Saipos, Consumer, Goomer, Anota Aí, outro) e o endereço de acesso; navegador onde está logado.
- **Lojas** com o ID ou nome no PDV, e quais têm salão, balcão, retirada e mesa.
- **Canais lançados no PDV**: se os pedidos do iFood, 99 e cardápio próprio também caem no PDV (integração). Isso evita contar a mesma venda duas vezes.
- **Custos do presencial**: taxa de cartão/maquininha por bandeira ou média, taxa de serviço (10%) se houver e se entra na receita, garçom/comissão, e o que mais incidir.
- **Horário do salão** por loja e metas de venda, se houver.

Faltou algo e a pessoa está presente: busque primeiro no sistema (cadastro de lojas, formas de pagamento e canais aparecem no próprio PDV), mostre o que achou para confirmar e pergunte numa mensagem só apenas o que não conseguir descobrir. Grave em `claude/config-vendas-pdv.md`. Em execução agendada sem configuração: avise e encerre.

## 2. Onde ler

Trabalhe por dentro da página (JavaScript e a API da própria página) quando der, em vez de clicar tela por tela. Se um navegador falhar, tente os outros conectados.

- **Saipos**: relatórios de vendas por período, por canal/modalidade (salão, balcão, delivery, iFood…), por produto e por forma de pagamento; fechamento de caixa. Anote na configuração o caminho exato que encontrar.
- **Outro PDV**: procure o relatório de vendas por período com separação por modalidade e por produto. Se o sistema só exportar arquivo (CSV/Excel), baixe com autorização e leia o arquivo. Anote o caminho na configuração.
- Nunca digite senha nem código. Nunca abra, feche ou mexa em caixa, sangria, mesa ou pedido.

## 3. O que levantar

Por loja, semana atual × anterior (e os mesmos dias da semana):

- Vendas, pedidos/comandas, ticket médio e pessoas por mesa (se o PDV registrar), por modalidade: salão, balcão, retirada.
- Vendas por dia e por faixa de horário (picos e horas mortas do salão).
- Itens mais e menos vendidos no presencial, e o que vende no salão e não vende nos apps (e o contrário).
- Formas de pagamento e o custo de cartão.
- Cancelamentos e descontos lançados no caixa (quem lançou, quanto).

## 4. Margem e comparação

- **Sobra por venda presencial** = preço − CMV − taxa de cartão − descontos − impostos − custo fixo (e taxa de serviço, conforme a configuração). Use a skill `custo-preco-por-canal` para a margem por produto.
- **Total da loja**: some salão + balcão + cada app, **sem duplicar** pedidos de app que também caem no PDV. Mostre a participação de cada canal e a sobra média de cada um.
- **Preço**: confira se o preço do PDV bate com a tabela da empresa e se a diferença para os apps está dentro do que a empresa definiu.

## 5. Entrega

Por loja, curto:

- **Presencial**: vendas, ticket, variação e horários fortes e fracos.
- **Total da loja por canal**: participação e sobra de cada um.
- **Alertas**: desconto ou cancelamento fora do padrão no caixa, preço divergente, queda maior que a variação normal da loja.
- **Ações**: 1 a 3, ligadas à causa (ex.: hora morta no salão → combo de almoço, a calcular; item forte no salão fraco no app → revisar foto e posição no cardápio do app).

O que envolver preço, promoção ou mensagem vai para aprovação. Problemas de operação do caixa vão para o gerente da loja (ou para o agente de checklist, se a empresa tiver). Os números entram no `relatorio-vini` e no painel do Vini.