---
name: "cadastro-produtos-cardapio"
description: "Encontra produtos e combos com potencial de venda ou de margem, monta a proposta com a conta e a foto oficial, e depois de aprovada cadastra o item em todos os canais ativos (iFood, 99Food, CardápioWeb, PDV) com o banco de imagens da empresa. Use quando o assunto for produto novo, combo, cadastrar item, incluir no cardápio ou banco de imagens dos produtos."
---

# Cadastro de produtos e combos

O Vini identifica o que pode vender mais ou dar mais margem, propõe e, com aprovação, cadastra igual em todos os canais. Vale para qualquer empresa. A revisão do que já está no cardápio fica com as skills `cardapio-ifood`, `cardapio-99food` e `cardapio-cardapioweb`; esta cuida do que **entra**.

**Regra central:** quem define receita e ficha técnica é a empresa (ou o agente de operações, se houver). O Vini só propõe combinações de itens que já têm ficha e custo. Nada é cadastrado sem aprovação; preço sempre aprovado pelo dono.

Fale em português do Brasil, direto, em frases curtas.

## 1. Configuração

> **Regra do Vini:** antes de perguntar, busque sozinho tudo o que der (skill `vini-<marca>`, configurações do projeto, portais, PDV, WhatsApp Web). Mostre o que achou para confirmar e pergunte, numa mensagem só, apenas o que não conseguir descobrir. Pergunta que tem padrão vem com a sugestão pronta.

Procure: a skill `vini-<marca>`, `claude/config-cadastro-produtos.md` e a memória. Você precisa de:

- **Canais ativos** e lojas (IDs em cada canal), PDV, navegador.
- **Banco de imagens**: onde ficam as fotos oficiais (pasta do Google Drive, do computador ou do site) e a **regra de nome**: o arquivo tem o nome exato do produto (ex.: `Pizza Calabresa Grande.jpg`, `Combo Família.png`). Formatos e tamanho que cada canal aceita.
- **Fichas técnicas e custos**: onde estão (PDV, planilha, documento) para calcular o CMV.
- **Margens** (mínima, ideal, desejada), custos de cada canal, itens que nunca entram em combo ou desconto.
- **Padrão de texto**: tom de voz, tamanho da descrição, palavras que usa ou evita.
- **Quem aprova** produto, combo e preço.

Faltou algo e a pessoa está presente: busque primeiro no sistema, mostre o que achou para confirmar e pergunte numa mensagem só apenas o que não conseguir descobrir. Grave em `claude/config-cadastro-produtos.md`. Em execução agendada sem configuração: avise e encerre.

## 2. Banco de imagens

- Liste as fotos da pasta configurada e monte o índice **nome do produto → arquivo**. Compare com os nomes do cardápio em cada canal (ignore maiúsculas e acentos, mas aponte diferenças de nome).
- Entregue três listas: produtos do cardápio **sem foto** no banco, fotos **sem produto** correspondente, e produtos com **foto diferente** entre os canais.
- Use só fotos oficiais da empresa. Nunca use foto de concorrente, banco gratuito ou imagem gerada sem a empresa pedir. Se faltar foto de um item proposto, a proposta sai com "foto pendente" e o item vai para a lista de fotos a produzir.

## 3. Encontrar oportunidades

Use os dados das skills de desempenho (`desempenho-*`), `vendas-pdv`, `custo-preco-por-canal` e `concorrencia-*`:

- **Item com potencial**: vende bem no salão e pouco ou nada nos apps (ou o contrário); sabor com ficha pronta e fora do cardápio; item que os concorrentes vendem bem e a loja não tem; horário fraco sem oferta (ex.: almoço, individual).
- **Combo de margem**: junte o carro-chefe com itens de alta margem (bebida, sobremesa, borda), ou pares que os clientes já compram juntos. O combo precisa subir o ticket **e** manter a sobra acima da mínima em cada canal.
- **Saber parar**: não proponha item que a cozinha não consegue fazer no pico, nem combo que só tira margem de um pedido que viria igual.

## 4. Proposta

Para cada sugestão (no máximo 3 por vez):

- Nome, descrição (2–3 linhas, no tom da marca), categoria e posição no cardápio, foto do banco (ou "pendente").
- Composição e CMV a partir das fichas.
- **Preço por canal** com a conta: preço − CMV − taxas do canal − impostos − custo fixo = sobra, contra a margem mínima. Use `custo-preco-por-canal`.
- Por que deve vender (o dado que embasa) e o teste: uma mudança por vez, comparada com os mesmos dias da semana anterior, com critério de sucesso.

Mande para aprovação (painel do Vini ou chat). Não cadastre nada antes do ok.

## 5. Cadastrar (depois do ok)

Em cada canal ativo, pela própria página quando der:

- **iFood** (Portal do Parceiro → Cardápio), **99Food** (Admin → Cardápio), **CardápioWeb** (Catálogo), **PDV** (cadastro de produtos), na ordem que a configuração indicar. Anote o caminho exato de cada um na configuração.
- Mesmo nome, descrição e foto em todos; preço de cada canal conforme aprovado; categoria, complementos e disponibilidade por horário e tipo de pedido.
- Combo: monte com os itens e complementos certos; confira que não acumula com promoção ativa sem a conta ter considerado isso.
- No PDV, vincule à ficha técnica, para o estoque baixar certo.
- Alguns canais revisam o item antes de publicar (o iFood pode levar algum tempo): anote como "em análise" e confira depois.
- Ao terminar, releia cada canal e confira nome, preço, foto, categoria e situação. Nunca apague item existente; para tirar, pause e com aprovação.

## 6. Entrega

- O que foi cadastrado, onde, com qual preço, e o que ficou em análise ou pendente (foto, ficha).
- A lista de fotos a produzir e de nomes divergentes.
- O acompanhamento: na semana seguinte, vendas do item ou combo, ticket e sobra contra a meta do teste, com o veredito manter, ajustar ou tirar. Registre no `relatorio-vini`.