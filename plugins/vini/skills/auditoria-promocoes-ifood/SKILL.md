---
name: "auditoria-promocoes-ifood"
description: "Audita todas as promoções ativas de uma loja no iFood: lista o que está no ar, calcula a margem de cada uma e do acúmulo, e dá o veredito manter, atenção, ajustar ou pausar. Use na revisão periódica ou quando perguntarem se as promoções do iFood estão dando prejuízo."
---

# Auditoria de promoções iFood

Revisão completa do que está no ar no iFood, loja por loja. Objetivo: saber quanto a loja investe em promoção, se cada promoção e a soma delas cabem na margem mínima, e o que mudar. Só lê e propõe: não pausa, não edita e não cria nada. Vale para qualquer empresa.

Fale em português do Brasil, direto, em frases curtas.

## 1. Configuração

Procure, nesta ordem: a skill `vini-<marca>`, as instruções e documentos do projeto, e a memória. Você precisa de: canal iFood ativo (se não, encerre); lojas (nome e ID) e navegador; margens mínima, ideal e desejada; CMV por produto ou médio, embalagem, impostos e custo fixo; plano, comissão, taxa de pagamento e custo de entrega; itens que nunca entram em desconto; quem aprova.

Sem margem mínima ou sem custos, entregue só o inventário e diga o que falta para o veredito. Em execução agendada sem ninguém, faça o que os dados permitem e liste o pendente.

## 2. Levantamento (por loja)

Portal `https://portal.ifood.com.br`. Sem digitar senha. Confira a loja no topo ("Trocar loja").

1. **Todas as promoções** (`/promotions`): anote promoções ativas, itens com promoção e se a Campanha Inteligente está participando.
2. **Minhas promoções** (`/promotions/my-promotions`): resumo do investimento (pedidos com promoção, quantos com mais de uma, vendas, investido pela loja, retorno) e a lista "Resultado por promoções". Percorra todas as páginas (10 por página). O ponto ao lado do nome mostra se está ativa.
3. Aba **Itens com promoção**: para cada item, quantas promoções ativas tem. Itens com muitas promoções são onde o acúmulo acontece.
4. **Detalhe de cada promoção ativa** (clicar no nome): tipo, quem banca e quanto por item, período, público, limite, itens participantes.
5. **Campanha Inteligente** (`/promotions/campanha-inteligente-ner`): investimento da loja, do iFood e da indústria; em "Promoções", cada regra (ex.: desconto fixo por item, itens com valor fixo "até R$ X") e seu período; em "Itens", quem está em "Sempre participar" e "Nunca participar".
6. **Desempenho → Marketing** (`/performance-v2/marketing`): por promoção ou combinação, pedidos, vendas, investimento e retorno, nos últimos 7 e 30 dias.

Não clique em Pausar, Editar ou Criar. Feche avisos em "Agora não" ou "Entendi".

## 3. A conta

Por item em promoção:

Sobra = preço de cardápio − desconto bancado pela loja − CMV e embalagem − comissão − taxa de pagamento − entrega − rateio de mensalidade e anúncio − impostos − custo fixo.
Margem = sobra ÷ valor vendido.

- Se não estiver claro quanto do desconto é da loja, calcule como 100% da loja e marque como estimativa.
- "Itens com valor fixo": desconto = preço de cardápio − valor fixo, item por item.
- **Pior caso de acúmulo**: maior desconto de item + frete bancado na entrega com desconto + cupom, no mesmo pedido.
- **Desconto máximo** de cada item: o maior desconto que ainda deixa a margem mínima.
- **Conferência pelo total**: investido pela loja ÷ vendas com promoção = custo médio da promoção em % da venda. Some aos demais custos e veja a margem média dos pedidos com promoção.

## 4. Veredito por promoção

- **Manter**: margem na faixa ideal ou acima, mesmo no pior caso.
- **Atenção**: entre a mínima e a ideal, ou só passa sem acúmulo.
- **Ajustar**: abaixo da mínima, mas viável com desconto menor, pedido mínimo, limite de uso ou tirando itens. Diga o ajuste.
- **Pausar**: abaixo da mínima sem ajuste possível, ou item que a estratégia proíbe em desconto.

Aponte também:
- promoções sem data de fim ou com fim muito distante;
- % dos pedidos com promoção e % com mais de uma (dependência de desconto);
- itens em "Sempre participar" que não aguentam o desconto, e itens fortes em "Nunca participar";
- promoções ativas sem pedido no período;
- o item com mais promoções simultâneas.

O "retorno a cada real investido" do Portal mede venda, não lucro.

## 5. Entrega

Por loja:
1. **Resumo em três linhas**: quanto a loja investe, se cabe na margem, o que mudar.
2. **Números**: promoções ativas, itens com promoção, pedidos com promoção e com acúmulo, investido pela loja e pelo iFood, custo em % da venda.
3. **Tabela por promoção**: nome, tipo, quem banca, itens, desconto, período, pedidos, investimento, margem, veredito.
4. **Pior caso de acúmulo.**
5. **Propostas para aprovação**, no máximo cinco, da que mais pesa para a que menos pesa, cada uma com o efeito esperado na margem.

Regras:
- Informe o período, a data da leitura e a origem de cada custo. Estimativa vai marcada.
- Nenhuma alteração é feita nesta skill. O que for aprovado é executado pela skill `promocoes-ifood`.
- Se houver painel de demandas, registre as propostas como aguardando aprovação.
- Frequência sugerida: mensal, e sempre que a margem do canal cair ou entrar campanha nova.