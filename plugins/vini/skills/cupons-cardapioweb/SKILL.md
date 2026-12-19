---
name: "cupons-cardapioweb"
description: "Avalia se um cupom ou desconto no CardápioWeb cabe na margem mínima da empresa antes de criar, prepara a proposta para aprovação, audita os cupons ativos e acompanha o resultado. Use quando o assunto for cupom, desconto, primeira compra, fidelidade ou campanha no cardápio próprio, site ou app da loja."
---

# Cupons e descontos CardápioWeb

Rotina para usar cupom no canal próprio sem perder margem. No canal próprio não há comissão de marketplace, então o cupom pode ser a forma de trazer para cá o cliente dos aplicativos, desde que a conta feche. Três usos: avaliar antes de criar, auditar o que está ativo e acompanhar o resultado. Vale para qualquer empresa.

**Regra central:** cupom é dinheiro. Criar, editar, ativar, desativar ou excluir só com aprovação de quem a configuração indicar. Nenhum cupom abaixo da margem mínima.

Fale em português do Brasil, direto, em frases curtas.

## 1. Configuração

Procure, nesta ordem: a skill `vini-<marca>`, as instruções e documentos do projeto, e a memória. Você precisa de:

- **Canal ativo**: a empresa usa o CardápioWeb? Se não, encerre sem abrir o navegador.
- **Lojas** (nome exato de cada estabelecimento) e navegador.
- **Custos do canal próprio**: CMV por produto, embalagem, taxa do app ou do pagamento online, entrega, impostos, custo fixo.
- **Margens**: mínima, ideal e desejada por pedido.
- **Regras da empresa para cupom**: cupom padrão, itens que nunca entram em desconto, se cupom acumula com outra oferta.
- **Quem aprova** e por onde avisar.

Sem custos e margem, não dê veredito: liste o que está ativo e diga o que falta.

## 2. Onde fica no portal

- Portal: `https://portal.cardapioweb.com`. Sem digitar senha. **Confira o estabelecimento no topo esquerdo**: o portal abre na última loja usada. Cupons são por estabelecimento.
- **Cupons e descontos** (`/cupons`): lista com situação, nome, código, desconto, validade, quantidade, usos e a chave "Ativo". Botões "Filtro" e "Novo cupom". **Não crie, não mexa na chave e não exclua sem aprovação.**
- **Fidelidade**: programa de fidelidade ("Escolher modalidade"). Leia como está; ativar ou mudar é decisão do dono.
- **Desempenho → Descontos** (`/analise-descontos`): quantidade de pedidos com desconto, valor total, desconto médio, % dos pedidos com desconto, % média do desconto e faturamento dos pedidos com desconto, por tipo de desconto. Ajuste o período (o padrão é hoje).
- **Desempenho → Clientes e Base de clientes**: novos clientes, recorrência e quem nunca comprou.
- **Food marketing**: Campanhas WhatsApp e Segmentação de clientes, para divulgar o cupom. Mensagem a cliente segue a regra de mensagens da empresa e só sai com aprovação.

## 3. A conta

Por pedido médio do público do cupom:

- **Valor vendido** = pedido − desconto do cupom.
- **Sobra** = valor vendido − CMV e embalagem − taxa do canal − custo de entrega bancado pela loja − impostos − custo fixo.
- **Margem** = sobra ÷ valor vendido. Tem que ficar igual ou acima da mínima.
- **Desconto máximo** que mantém a margem mínima: calcule e mostre.
- **Pedido mínimo do cupom**: defina um valor que faça o desconto caber. Cupom de valor fixo sem pedido mínimo é o que mais derruba margem.
- Cupom somado a entrega grátis ou a item já em promoção: faça a conta do acúmulo.
- Compare com o aplicativo: se o mesmo pedido no marketplace deixa menos por causa da comissão, mostre quanto a loja ganha a mais quando o cliente migra, mesmo com cupom.

## 4. Antes de criar

1. **Objetivo**: primeira compra, trazer cliente do aplicativo, reativar quem sumiu, encher horário fraco, subir ticket.
2. **Público e regra**: quem pode usar, validade, quantidade total, uso por cliente, pedido mínimo, tipos de pedido.
3. **Conta** da seção 3 e o custo total máximo (desconto × quantidade).
4. **Como divulgar** e **como medir** (usos, novos clientes, recompra).

Entregue a proposta com nome, código, desconto, regras, custo máximo, margem resultante e critério de parada. Só depois do ok, crie, confira como ficou na lista e marque a revisão.

## 5. Auditoria e acompanhamento

Semanal ou mensal, por loja:

1. Liste todos os cupons: ativos, vencidos ainda ligados, sem limite de quantidade, sem validade, sem pedido mínimo.
2. Para cada ativo, faça a conta e dê o veredito: **manter**, **ajustar** (diga o ajuste) ou **desativar**.
3. Do Desempenho → Descontos: quanto do faturamento saiu com desconto e o desconto médio em %.
4. Resultado: usos, pedidos e faturamento com o cupom, novos clientes no período, e se quem usou voltou a comprar sem cupom.
5. Código que vazou (uso muito acima do esperado ou por público errado): proponha desativar e trocar.

## 6. Entrega

Por loja:
1. **Resumo em três linhas**.
2. **Tabela dos cupons**: nome, código, desconto, regras, usos, margem estimada, veredito.
3. **Propostas para aprovação**, com a conta.

Regras:
- Informe a loja, o período e a data da leitura. Estimativa vai marcada como estimativa.
- Nada é criado, alterado ou desativado sem aprovação. Depois de executar algo aprovado, confira no portal e diga o que ficou.
- Se houver painel de demandas, registre as propostas como aguardando aprovação.
- Se o portal mudar de tela, siga pelo menu Cupons e descontos e avise o que mudou.