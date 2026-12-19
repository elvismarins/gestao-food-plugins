---
name: "estoque-saipos"
description: "Monta o controle de estoque de qualquer loja na Saipos: entrevista de receitas e rendimentos, ingredientes sem duplicados, categorias, fichas técnicas de produtos e preparos, vínculos, notas em aberto e estoque inicial."
---

# Estoque Saipos (genérico)

Rotina padrão para deixar o estoque de uma loja pronto na Saipos, para qualquer empresa e qualquer tipo de cardápio (pizzaria, hamburgueria, restaurante, sorveteria, bar etc.). Não supõe nada sobre o negócio: tudo o que é receita, rendimento ou regra da casa vem da entrevista.

## Como trabalhar na Saipos

- Usar o Chrome em que a conta Saipos da empresa está logada. Se falhar, tentar os outros navegadores conectados antes de parar.
- Trabalhar por dentro da página, com a própria API que a Saipos usa, em vez de clicar tela por tela:
  - `const $h = angular.element(document.body).injector().get('$http')`
  - Base: `https://api.saipos.com/v1/stores/{ID_DA_LOJA}/`
  - A API aceita qualquer ID de loja da conta. Antes de gravar, confirme na tela qual loja está selecionada e use o ID certo.
- Endpoints:
  - `ingredients`: listar, criar, editar.
  - `ingredients/portions/{id}` e `ingredients/find-items/{id}`: onde o ingrediente é usado.
  - `items` com `filter[include]` de variations, categoria e choices: produtos, tamanhos e opções.
  - `items/items-choice-items`: opções dos produtos.
  - Ficha técnica: `PUT ingredients/datasheets/{id}` + `POST insert-item`.
  - `itemsSold`: vendas por item, para conferência e consumo.
- Caixas de erro 404/500 durante as consultas: fechar no botão FECHAR. Pop-ups de promoção: "Agora não".
- Nunca digitar senha. Se a sessão cair, pedir ao usuário para entrar de novo.

## 1. Entrevista

Antes de montar qualquer coisa, levantar o cardápio da loja na Saipos (produtos, tamanhos, opções, combos, bebidas) e então perguntar ao usuário, numa só mensagem e com a lista do que foi encontrado:

1. **Empresa e loja**: qual loja vamos montar?
2. **Controle de estoque**: vai controlar estoque nessa loja? Só alguns grupos (ex.: bebidas) ou tudo?
3. **Fichas técnicas dos produtos vendidos**: já existem? Em que formato (planilha, PDF, doc, foto)? Pedir o arquivo. Para cada produto sem ficha, pedir a receita: ingredientes e quantidade por unidade e por tamanho.
4. **Preparos produzidos na casa** (tudo que tem receita e é feito antes de ir para o produto, ex.: frango desfiado, carne moída temperada, massa, molho, caldas, cremes, pães, bases):
   - receita completa com quantidades;
   - **rendimento**: quanto sai pronto de quanto entra cru (ex.: quantos kg de frango desfiado saem de 1 kg de filé cru);
   - unidade em que o preparo é usado nos produtos (kg, g, unidade, porção).
5. **Tamanhos e frações**: produtos com tamanhos (P/M/G, individual/família) usam receitas proporcionais ou fichas próprias? Produtos de mais de um sabor (meio a meio, combinados) dividem a ficha na proporção?
6. **Variações e adicionais**: adicionais, bordas, extras e versões "sem" (ex.: sem cebola) dão baixa? Quanto cada um consome?
7. **Embalagens**: entram na ficha? Quais por produto?
8. **Itens que não controlam estoque**: algum insumo entra só no financeiro (ex.: gás, material de limpeza)?
9. **Nomes de referência**: tem uma loja-modelo ou uma lista de insumos padrão para usar os mesmos nomes?
10. **Notas fiscais**: conta, método de pagamento e categoria do financeiro para lançar as notas; regra de unidade (ex.: item vendido em unidade na nota entra em kg).
11. **Aplicativos de terceiros**: a loja vende por iFood, 99Food, CardápioWeb, Anota AI, Aiqfome ou outro aplicativo integrado à Saipos? Quais? Deseja fazer a integração de vínculo de códigos, ligando os produtos de cada aplicativo aos produtos da Saipos para que as vendas dos apps também deem baixa no estoque?
12. **Impostos dos produtos**: deseja configurar os dados fiscais dos produtos do cardápio? Por padrão, separar por tipo: comida preparada (ex.: pizzas, lanches, pratos) como alimentos, e bebidas (ex.: refrigerantes, águas, sucos) como bebidas. Se preferir, pode enviar a tabela da contabilidade (NCM, CFOP, CST/CSOSN, alíquotas por produto ou por grupo) que eu atualizo na Saipos.
13. **Estoque mínimo**: deseja que eu calcule o estoque mínimo de cada ingrediente pela média de vendas dos produtos, ou prefere informar os mínimos? Se for pela média: de quantas semanas de venda e para quantos dias de cobertura (prazo de entrega dos fornecedores)?
14. **Inventário**: em que dia (e com que frequência) deseja fazer a contagem para atualizar o sistema? Quem conta? Avisar: "é só me enviar as quantidades que eu atualizo".
15. **Perdas e desperdício**: a loja registra perdas (quebra, vencimento, erro de produção, consumo de funcionários, cortesias)? Deseja passar a registrar? Tem algum percentual de perda conhecido por insumo?
16. **Unidade de compra**: como cada insumo é comprado (caixa, fardo, bisnaga, saco, peça) e quanto vem em cada embalagem? Perguntar em especial os de peso ou quantidade variável (ex.: peça de queijo, caixa de carne, hortifrúti).
17. **CMV desejado**: qual o CMV que deseja (percentual do preço de venda), geral e, se quiser, por tipo de produto?

O que não for respondido: perguntar de novo só o essencial. Sem a receita de um produto ou preparo, não inventar quantidades. Deixar a ficha pendente e listar no fechamento.

## 2. Levantamento

- Listar todos os ingredientes com grupo, unidade, estoque atual e se estão em uso.
- Cruzar com as fichas e receitas da entrevista para chegar à lista do que é necessário.

## 3. Categorias (grupos de ingredientes)

- Propor grupos a partir do que a loja usa (ex.: Proteínas, Mercearia, Hortifrúti, Laticínios, Frios, Bebidas, Embalagens, Produção/Preparos, Limpeza). Ajustar ao padrão que o usuário der.
- Renomear grupos existentes com erro de escrita ou caixa alta e criar os que faltarem.

## 4. Ingredientes e duplicados

- Achar duplicados: mesmo insumo com nomes diferentes, repetidos ou criados automaticamente pelas notas.
  - Ficar com um só: o que está em uso nas fichas ou tem estoque. Acertar nome, grupo e unidade.
  - Os demais só podem ser apagados se não estiverem em uso.
- Ingredientes sem uso criados pelas notas e fora da lista necessária: listar para apagar.
- **Apagar exige aprovação do usuário.** Mostrar quantos e quais ficam e quais saem, esperar o ok e depois conferir que sumiram.
- Criar os ingredientes que faltam, no grupo certo e na unidade combinada.

## 5. Preparos (produtos produzidos)

- Cadastrar cada preparo como ingrediente de produção, com a ficha dos insumos crus.
- Aplicar o rendimento informado. Ex.: se 1 kg cru rende 0,70 kg pronto, 1 kg do preparo consome 1/0,70 = 1,43 kg do insumo cru.
- Os produtos vendidos usam o preparo pronto, não o insumo cru.

## 6. Fichas técnicas dos produtos

- Criar a ficha de cada produto vendido, por tamanho e por opção que muda o consumo, com as quantidades da entrevista.
- Produtos de vários sabores: mesma ficha de cada sabor, dividida na proporção, se for essa a regra informada.
- Incluir adicionais, versões "sem" e embalagens conforme as respostas.

## 7. Vinculação

- Ligar cada ficha ao produto e a cada opção/sabor que dá baixa.
- Bebidas e revenda: ligar ao ingrediente correspondente (1 unidade).
- No fim, conferir que todo item à venda dá baixa e listar os que ficaram sem vínculo.
- Fichas antigas sem uso: listar e apagar só com aprovação.

## 7b. Vínculo de códigos dos aplicativos (se o usuário quiser)

Para cada aplicativo informado na entrevista:
- Listar os produtos e opções que chegam do aplicativo (nome e código externo) e os que estão sem associação na Saipos.
- Ligar cada produto/opção do app ao produto e à opção correspondente na Saipos (código PDV / associação de produto), para que a venda dê baixa pela ficha técnica.
- Itens do app sem correspondente na Saipos: listar e perguntar se cria o produto ou se liga a outro.
- Conferir no fim com algumas vendas recentes de cada app que os itens chegaram associados.
- Mostrar a lista de associações ao usuário antes de gravar mudanças em massa.

## 7c. Impostos dos produtos (se o usuário quiser)

- Com tabela da contabilidade: aplicar exatamente o que está na tabela, produto por produto ou por grupo. Itens do cardápio que não estiverem na tabela: listar e perguntar.
- Sem tabela: agrupar os produtos por tipo (alimentos preparados, bebidas e outros que aparecerem, como sobremesas embaladas ou revenda) e mostrar os grupos ao usuário. Não inventar códigos fiscais nem alíquotas: usar os que o usuário ou a contabilidade confirmarem, ou copiar de um produto do mesmo tipo que já esteja configurado e emitindo nota corretamente, depois de confirmar com o usuário.
- Avisar que os dados fiscais afetam a emissão de notas e que o ideal é a contabilidade validar.
- Mostrar o resumo (produto ou grupo → dados fiscais) e gravar só depois do ok do usuário.

## 8. Notas fiscais em aberto

- Listar as notas pendentes de entrada.
- Antes de lançar, conferir se a nota já não foi lançada.
- Ligar cada item da nota ao ingrediente certo, sem criar ingrediente novo pela nota, e aplicar a regra de unidade.
- Conversão de unidade de compra: cadastrar quanto vem em cada embalagem (ex.: caixa de 6 kg, bisnaga de 1,5 kg, fardo com 12) e converter para a unidade do estoque. Embalagem de peso variável ou conversão duvidosa: perguntar ao usuário antes de lançar, usando o peso real da nota quando houver.
- Financeiro: usar a conta, o método e a categoria informados, uma despesa por parcela. Antes de lançar, ver se já existe pagamento com os mesmos valores.
- Insumos que só entram no financeiro: lançar só a despesa.
- **Lançar notas e financeiro envolve dinheiro**: mostrar o resumo (fornecedor, valor, parcelas) e lançar só depois do ok do usuário.

## 9. Estoque inicial

Perguntar: mantém o estoque como está ou zera para fazer uma contagem nova?
- **Zerar**: conferência de estoque com todos os ingredientes em 0 (`$('input#conferred-ID').val('0')` + `vm.calcDifference(row)`, depois "Realizar conferência" e OK). Conferir que nenhum ficou diferente de zero. Depois, lançar só os volumes contados pela loja.
- **Manter**: não mexer.
- Não zerar sem resposta.

## 9b. Conferência de custos

- Depois das notas, revisar o custo de cada ingrediente e de cada preparo.
- Apontar os fora da curva: custo zerado, muito acima ou abaixo da última compra, ou de itens parecidos (sinal de unidade ou conversão errada).
- Mostrar a lista com custo atual e custo sugerido; corrigir só depois do ok do usuário.

## 9c. Estoque mínimo

Conforme a resposta da entrevista:
- **Pela média de vendas**: pegar as vendas do período combinado (`itemsSold`), multiplicar pelas fichas técnicas para chegar ao consumo médio diário de cada ingrediente e calcular mínimo = consumo diário × dias de cobertura. Mostrar a tabela (ingrediente, consumo médio, mínimo sugerido) para aprovação antes de gravar.
- **Informado pelo usuário**: cadastrar os mínimos que ele enviar.
- Com os mínimos gravados, mostrar como sai a lista de compras (itens abaixo do mínimo).

## 9d. Rotina de inventário

- Registrar o dia e a frequência de contagem escolhidos e quem conta.
- Quando o usuário enviar as quantidades (texto, planilha ou foto da folha de contagem): lançar a conferência de estoque e devolver as diferenças entre o contado e o sistema, destacando as maiores.
- Quantidade ilegível ou unidade duvidosa: perguntar, não chutar.

## 9e. Perdas e desperdício

- Se a loja vai registrar: combinar os motivos (quebra, vencimento, erro de produção, consumo interno, cortesia) e como o usuário informa (mensagem com item, quantidade e motivo). Lançar a saída do estoque com o motivo.
- Percentual de perda conhecido de um insumo (ex.: limpeza de carne, casca de hortifrúti): aplicar na ficha ou no preparo, como o rendimento.
- No inventário, comparar a diferença com as perdas registradas.

## 9f. Teste de baixa

- Para cada tipo de produto (um de cada tamanho, um de vários sabores, um com adicional, um combo, uma bebida, um vindo de aplicativo), pegar uma venda real recente ou pedir ao usuário uma venda de teste.
- Conferir se o estoque de cada ingrediente baixou exatamente a quantidade da ficha.
- Se não baixou ou baixou errado: corrigir ficha ou vínculo e testar de novo. Listar o resultado no fechamento.

## 9g. CMV por produto

- Com fichas e custos conferidos, calcular custo e CMV % de cada produto (custo ÷ preço de venda).
- Comparar com o CMV desejado informado na entrevista e marcar os produtos acima da meta.
- Não alterar preço: apenas apresentar. Mudança de preço é decisão do usuário.

## 10. Fechamento

Entregar um resumo curto:
- grupos renomeados e criados;
- ingredientes criados, renomeados e apagados;
- preparos cadastrados, com rendimento;
- fichas criadas e vinculadas;
- aplicativos integrados e itens associados (e os que ficaram sem associação);
- impostos configurados (por produto ou grupo) e os que ficaram pendentes;
- custos corrigidos e os que seguem duvidosos;
- estoque mínimo definido e como foi calculado;
- dia do inventário combinado;
- como as perdas serão registradas;
- resultado dos testes de baixa;
- CMV por produto, com os que estão acima do CMV desejado;
- o que ficou sem ficha ou sem vínculo, e por quê (ex.: receita não informada);
- notas e financeiro lançados;
- situação do estoque (zerado ou mantido);
- pendências (custos estranhos, itens que a Saipos não deixou apagar).

Terminar sempre com este aviso ao usuário:

> Quando precisar dar entrada em nota fiscal, é só me enviar a foto da nota e a foto dos boletos. Eu lanço o estoque e o financeiro para você.
>
> No dia do inventário, é só me enviar as quantidades contadas que eu atualizo o sistema e te mostro as diferenças.

## Entrada de nota por foto (depois da implantação)

Quando o usuário mandar foto da nota fiscal e dos boletos:
- Ler da nota: fornecedor, CNPJ, número, data, itens com quantidade, unidade e valor.
- Ler dos boletos: valor e vencimento de cada parcela.
- Conferir se a nota já não foi lançada.
- Ligar cada item ao ingrediente certo, aplicando a regra de unidade, e lançar o estoque.
- Lançar o financeiro: uma despesa por boleto, com a conta, o método e a categoria combinados. Antes, ver se já existe pagamento com os mesmos valores.
- Se a foto estiver ilegível ou faltar boleto, pedir uma foto melhor ou o que falta. Nunca chutar valor.
- Lançar notas e financeiro envolve dinheiro: mostrar o resumo (fornecedor, total, parcelas e vencimentos) e lançar só depois do ok do usuário.