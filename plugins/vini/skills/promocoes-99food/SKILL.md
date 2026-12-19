---
name: "promocoes-99food"
description: "Avalia se uma oferta na 99Food cabe na margem mínima da empresa antes de ligar, prepara a proposta para aprovação e acompanha o resultado. Use quando o assunto for criar, entrar, ajustar ou acompanhar oferta, cupom, entrega grátis ou Oferta Inteligente na 99Food."
---

# Promoções 99Food

Rotina para vender com oferta na 99Food sem perder margem. Três usos: auditar o que está no ar, avaliar uma oferta nova antes de ligar e acompanhar o resultado. Vale para qualquer empresa.

**Regra central:** nenhuma oferta pode deixar o pedido abaixo da margem mínima da empresa. Esta skill calcula e propõe. Criar, alterar, pausar ou entrar em oferta só com aprovação de quem a configuração indicar.

Fale em português do Brasil, direto, em frases curtas.

## 1. Configuração

Procure, nesta ordem: a skill `vini-<marca>`, as instruções e documentos do projeto, e a memória. Você precisa de:

- **Canal ativo**: a empresa vende na 99Food? Se não, encerre sem abrir o navegador.
- **Signatário**, marcas e o nome exato de cada loja no Admin; lojas que ficam de fora.
- **Margens** por pedido depois de todos os custos: mínima, ideal e desejada.
- **Custos**: CMV por produto (ficha técnica) ou CMV médio, embalagem, impostos (%), custo fixo (%).
- **Taxas da 99**: comissão, processamento de pagamento e custos logísticos. Se a configuração não tiver, levante na fatura (seção 3).
- **Estratégia**: volume ou margem; itens que nunca entram em desconto; desconto máximo aceito; verba mensal de promoções.
- **Aprovação**: quem aprova oferta e por onde avisar.

Se faltar algo essencial e a pessoa estiver presente, pergunte tudo de uma vez e peça para salvar na configuração. Sem margem mínima ou sem custos, não dê veredito: entregue o inventário das ofertas e diga o que falta para fazer a conta. Em execução agendada sem ninguém, faça o que os dados permitem e liste o que ficou pendente.

## 2. Onde ficam as ofertas no Admin

- Admin: `https://merchant.99app.com/pt-BR/manager/`. Se pedir login, não digite senha nem código: tente os outros navegadores conectados; se todos pedirem, avise e encerre.
- Confira o **signatário** no topo esquerdo antes de qualquer leitura.
- Menu Ofertas → Ofertas de vendas:
  - **Central de ofertas** (`/pt-BR/manager/micro-operate/operate/self-promo`): situação da **Oferta Inteligente** (lojas participantes, pedidos, receita, investimento da loja, retorno) e as ferramentas para criar oferta: Itens promocionais, Compre X Leve Y, Entrega gratuita. Cada uma informa a recompensa que a 99 oferece.
  - **Minhas ofertas** (`/pt-BR/manager/micro-operate/operate/list`): lista de todas as ofertas. Abas por status: Não iniciado, Em andamento, Finalizado, Pausado, Criando, Removido. Colunas: nome, ID, tipo, período, origem, status. 10 por página: percorra todas as páginas.
- O seletor de marca/loja no topo da página define de quais lojas a lista mostra ofertas. A lista não diz a loja: ela aparece no detalhe.
- **Origem da oferta** diz quem criou:
  - *Criado pela loja*: a empresa montou.
  - *Oferta Inteligente*: a 99 monta e ajusta sozinha depois que a loja aderiu (itens promocionais, entrega grátis, cupom).
  - *Cadastro do evento*: campanha da 99 em que a loja se inscreveu (ex.: co-subsídio).
  - *Oferta no cadastro*: ativada na abertura da loja (ex.: entrega grátis para novos clientes).
- **Detalhes** de cada oferta (botão na linha) mostram:
  - resultado: pedidos em oferta, receita, investimento da loja, retorno, valor médio, clientes, recompensas;
  - regras: tipo, período, grupo alvo, ciclo e horário, prorrogação automática, orçamento;
  - lojas participantes;
  - itens: preço original, nível de desconto, preço após o desconto, limite por pedido, taxa de recompensa da 99 e recompensa máxima;
  - botões "Remover" (item) e "Pausar oferta". **Não clique neles sem aprovação.**
- O resultado agregado por tipo de oferta fica em Análise → Desempenho → aba Ofertas (skill `desempenho-99food`).

## 3. Custo real do canal

A comissão sozinha não é o custo da 99. Use a fatura fechada: Financeiro → Cobranças → marca e estabelecimento → "Detalhamento da cobrança" da semana. Dela saem, em % do preço de cardápio:

- descontos de oferta bancados pela loja (itens e entrega);
- taxas da 99: comissão, processamento de pagamento e custos logísticos;
- cancelamentos e reembolsos;
- recebível líquido.

Se a configuração não tiver as taxas, levante de uma semana recente por loja e proponha salvar. Refaça quando a 99 mudar o plano ou a cada três meses.

## 4. A conta

**Por item em oferta:**

1. Desconto bancado pela loja = preço original − preço após o desconto − recompensa da 99 para aquele item.
   A recompensa segue a taxa mostrada no detalhe, até o máximo por item e o orçamento da plataforma. Se não estiver claro sobre qual valor a taxa incide, calcule nos dois cenários (com e sem recompensa) e confira o valor real na fatura depois.
2. Sobra do item = preço original
   − desconto bancado pela loja
   − CMV e embalagem
   − taxas da 99 (comissão + pagamento + logística)
   − impostos
   − custo fixo.
3. Margem = sobra ÷ preço original. Compare com a mínima, a ideal e a desejada.

Use a base certa de cada custo conforme a configuração (ex.: impostos sobre o valor efetivamente vendido). Sem regra definida, calcule tudo sobre o preço original e diga isso.

**Acúmulo.** Um mesmo pedido pode somar oferta de item, entrega grátis e cupom. Calcule também o pior caso: o item com o maior desconto + a entrega grátis bancada pela loja + o cupom. Se o pior caso fica abaixo da margem mínima, a combinação é o problema, mesmo que cada oferta sozinha passe.

**Desconto máximo.** Para cada item, calcule o maior desconto que ainda deixa a margem mínima: é o teto para qualquer oferta daquele item.

**Entrega grátis.** O custo é o frete que a loja banca por pedido, menos a contribuição da 99. Veja o valor real na fatura. Avalie com pedido mínimo: quanto maior o mínimo, menor o peso do frete no pedido.

**Cupom.** Custo = valor do cupom bancado pela loja por pedido em que foi usado.

## 5. Modos

### Auditoria (o que está no ar)

A auditoria completa tem skill própria: `auditoria-promocoes-99food`. Use-a para revisar tudo o que está no ar. Os passos abaixo são o resumo, para quando for preciso conferir uma oferta específica antes de propor um ajuste.

1. Liste todas as ofertas "Em andamento" e "Não iniciado", abrindo o detalhe para saber a loja, os itens e as regras. Ofertas iguais repetidas em várias lojas: agrupe.
2. Para cada oferta, faça a conta da seção 4 por item e o pior caso com acúmulo.
3. Classifique:
   - **Manter**: margem na faixa ideal ou acima.
   - **Atenção**: entre a mínima e a ideal.
   - **Ajustar**: abaixo da mínima, mas o item fica viável com desconto menor. Diga o desconto máximo.
   - **Pausar**: abaixo da mínima sem ajuste possível, ou item que a estratégia proíbe em desconto.
4. Aponte ofertas com prorrogação automática, sem orçamento ou com prazo longo: são as que seguem custando sem ninguém olhar.
5. Aponte ofertas sem pedido no período: não custam, mas não vendem.
6. Oferta Inteligente: a 99 muda desconto e itens sozinha. Compare o investimento da loja com a receita e diga se o conjunto cabe na margem. Se não cabe, a proposta é sair ou limitar, não ajustar item a item.

### Viabilidade (oferta nova)

Quando pedirem para criar ou entrar numa oferta (inclusive campanhas que a 99 convida):
1. Leia a regra: quem banca o desconto, quanto a 99 contribui, limite por pedido, público, período, orçamento.
2. Faça a conta por item e o pior caso com as ofertas que já estão no ar.
3. Responda: cabe ou não cabe na margem; com qual desconto máximo; em quais itens; com qual limite (orçamento, prazo, horário, pedido mínimo).
4. Prefira ofertas com fim definido, orçamento e horário fraco. Não proponha oferta com a cozinha no limite.
5. Entregue a proposta pronta para aprovação. Só depois do ok, crie no Admin conferindo cada campo e mostre o que ficou configurado.

### Acompanhamento (resultado)

Para ofertas em andamento, por semana:
- pedidos, receita, investimento da loja e recompensa da 99, pelo detalhe da oferta;
- custo real em % da venda e margem resultante;
- clientes novos contra recorrentes (aba Ofertas do Desempenho): desconto para quem já compraria não é venda nova;
- compare com a semana anterior nos mesmos dias. Uma mudança por vez por loja.
- Proponha encerrar na hora se: a margem ficou abaixo da mínima, o item ou preço está errado, ou cancelamentos e atrasos subiram por causa do volume.

## 6. Entrega

1. **Resumo em três linhas**: quanto a loja está investindo em ofertas, se cabe na margem e o que mudar.
2. **Tabela por oferta**: loja, oferta, origem, itens, desconto, quem banca, margem resultante, veredito (manter, atenção, ajustar, pausar).
3. **Pior caso de acúmulo** por loja.
4. **Propostas para aprovação**, cada uma com o efeito esperado na margem. No máximo cinco, da que mais pesa para a que menos pesa.

Regras:
- Informe o período, a loja e a data da leitura, e de onde veio cada custo (configuração, fatura, estimativa).
- Não crie, altere, pause nem remova oferta sem aprovação explícita. Depois de executar algo aprovado, confira no Admin e diga o que foi feito.
- Não afirme que uma oferta "compensa" só pelo retorno sobre investimento do Admin: ele mede venda, não lucro.
- Conta com estimativa (CMV médio, recompensa não confirmada) vai marcada como estimativa.
- Se houver painel de demandas da empresa, registre as propostas nele como aguardando aprovação.
- Se o Admin mudar de tela e algo não bater, siga pelo menu Ofertas → Ofertas de vendas e avise o que mudou.