---
name: "auditoria-promocoes-99food"
description: "Audita todas as ofertas ativas de uma loja na 99Food: lista o que está no ar, calcula a margem de cada uma e do acúmulo, e dá o veredito manter, atenção, ajustar ou pausar. Use na revisão periódica ou quando perguntarem se as ofertas da 99 estão dando prejuízo."
---

# Auditoria de promoções 99Food

Revisão completa das ofertas no ar na 99Food, loja por loja. Objetivo: saber quanto a loja investe em oferta, se cada oferta e a soma delas cabem na margem mínima, e o que mudar. Só lê e propõe: não pausa, não edita e não cria nada. Vale para qualquer empresa.

Fale em português do Brasil, direto, em frases curtas.

## 1. Configuração

Procure, nesta ordem: a skill `vini-<marca>`, as instruções e documentos do projeto, e a memória. Você precisa de: canal 99Food ativo (se não, encerre); signatário, marcas e o nome exato de cada loja no Admin (lojas com nome igual: a configuração diz qual é qual); lojas que ficam de fora; navegador; margens mínima, ideal e desejada; CMV por produto ou médio, embalagem, impostos e custo fixo; taxas da 99 (comissão, pagamento, logística); itens que nunca entram em desconto; quem aprova.

Sem margem mínima ou sem custos, entregue só o inventário e diga o que falta para o veredito. Em execução agendada sem ninguém, faça o que os dados permitem e liste o pendente.

## 2. Levantamento

Admin `https://merchant.99app.com/pt-BR/manager/`. Sem digitar senha: se pedir login, tente os outros navegadores e, se todos pedirem, avise e encerre. Confira o signatário no topo esquerdo.

1. **Minhas ofertas** (Ofertas → Ofertas de vendas, `/pt-BR/manager/micro-operate/operate/list`): todas as ofertas em "Em andamento" e "Não iniciado". 10 por página: percorra todas. Anote nome, tipo (itens promocionais, entrega gratuita, cupom, compre X leve Y), período e origem:
   - *Criado pela loja*; *Oferta Inteligente* (a 99 monta e ajusta sozinha); *Cadastro do evento* (campanha da 99 em que a loja se inscreveu); *Oferta no cadastro* (ativada na abertura da loja).
2. **Detalhes de cada oferta**: a lista não diz a loja; o detalhe diz. Anote:
   - lojas participantes e o resultado por loja: pedidos, receita, valor investido pela loja, recompensas da 99;
   - itens: preço original, nível de desconto, preço após o desconto, limite por pedido, taxa de recompensa;
   - regras: público, ciclo e horário, prorrogação automática, orçamento; em entrega gratuita, o pedido mínimo e o desconto.
   - Os resultados do detalhe são acumulados desde o início da oferta, não da semana.
3. **Central de ofertas** (`/pt-BR/manager/micro-operate/operate/self-promo`): situação da Oferta Inteligente (lojas participantes, pedidos, receita, investimento da loja).
4. **Desempenho → Ofertas**: no período (7 e 30 dias), receita em oferta, participação na receita total, despesas da loja, recompensas da 99, despesa por pedido e a comparação por tipo de oferta.
5. **Fatura** (Financeiro → Cobranças → "Detalhamento da cobrança" de uma semana recente, por loja): descontos bancados pela loja (itens e entrega), taxas da 99 e recebível, em % do preço de cardápio. É o custo real do canal.

Quando a página permitir, leia pelos dados que a própria página carrega em vez de abrir oferta por oferta. Use só leitura. Não clique em "Pausar oferta", "Remover", "Criar" ou "Participar".

## 3. A conta

Por item em oferta:

1. Desconto bancado pela loja = (preço original − preço após o desconto) − recompensa da 99.
   Confira a recompensa pelo resultado da oferta: recompensas da 99 ÷ (investimento da loja + recompensas) mostra quanto do desconto a 99 realmente paga. Ofertas chamadas de "co-subsídio" podem ter a 99 pagando uma parte pequena.
2. Sobra = preço original − desconto da loja − CMV e embalagem − taxas da 99 (comissão + pagamento + logística) − impostos − custo fixo.
3. Margem = sobra ÷ valor vendido.

- **Pior caso de acúmulo**: item com o maior desconto + entrega gratuita bancada pela loja + cupom, no mesmo pedido.
- **Desconto máximo** de cada item: o maior desconto que ainda deixa a margem mínima, com e sem entrega gratuita.
- **Conferência pelo total**: despesas da loja com ofertas ÷ receita = custo médio em % da venda; compare com a fatura.
- O mesmo item pode ter preços diferentes entre lojas: faça a conta por loja.
- Pedido com bebida ou combo tem CMV maior que a pizza ou o prato sozinho: se usar CMV só do item principal, diga isso e mostre também o cenário com o CMV médio do pedido.

## 4. Veredito por oferta

- **Manter**: margem na faixa ideal ou acima, mesmo no pior caso.
- **Atenção**: entre a mínima e a ideal, ou só passa sem acúmulo.
- **Ajustar**: abaixo da mínima, mas viável com desconto menor, pedido mínimo maior, orçamento ou tirando itens. Diga o ajuste.
- **Pausar**: abaixo da mínima sem ajuste possível, ou item que a estratégia proíbe em desconto.

Aponte também:
- ofertas permanentes, com prazo longo, com prorrogação automática ou sem orçamento;
- quantas ofertas são automáticas (Oferta Inteligente, cadastro) e quantas a loja criou;
- participação dos pedidos em oferta perto de 100%;
- a oferta de maior volume e a de maior investimento de cada loja;
- o mesmo item em mais de uma oferta;
- ofertas sem pedido.

O "retorno sobre investimento" do Admin mede venda, não lucro.

## 5. Entrega

Por loja:
1. **Resumo em três linhas**: quanto a loja investe, se cabe na margem, o que mudar.
2. **Números**: ofertas ativas por origem, investido pela loja e pela 99, custo em % da venda.
3. **Tabela por oferta**: nome, origem, itens e preços, desconto, quanto a loja banca, pedidos, investimento, margem sem e com entrega gratuita, veredito.
4. **Desconto máximo** dos itens principais.
5. **Propostas para aprovação**, no máximo cinco, da que mais pesa para a que menos pesa, cada uma com o efeito esperado na margem.

Regras:
- Informe o período, a data da leitura e a origem de cada custo. Estimativa vai marcada.
- Nenhuma alteração é feita nesta skill. O que for aprovado é executado pela skill `promocoes-99food`.
- Se houver painel de demandas, registre as propostas como aguardando aprovação.
- Frequência sugerida: mensal, e sempre que a margem do canal cair ou entrar campanha nova.