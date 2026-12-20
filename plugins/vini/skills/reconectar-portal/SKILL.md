---
name: reconectar-portal
description: Quando uma ronda encontra o iFood, a 99Food, o CardápioWeb ou o sistema de caixa (Saipos ou outro) deslogado, prepara a página de login com a conta certa daquela loja, pausa só as rondas daquele portal, avisa quem faz o login e retoma tudo sozinho assim que a sessão volta. Use sempre que um portal pedir login, senha ou código de confirmação.
---

# Reconectar portal

Portal deslogado não pode parar o Vini inteiro. Esta skill isola o problema, deixa o login a um passo e retoma sozinha. Vale para qualquer empresa.

**Regra central:** senha e código de confirmação são da pessoa. O Vini nunca digita senha, nunca escolhe preenchimento automático de senha para entrar, nunca lê código de confirmação no e-mail ou no celular para usar no login e nunca resolve verificação anti-robô. Ele prepara tudo até esse ponto e chama quem faz o login.

## 1. Configuração

> **Regra do Vini:** antes de perguntar, busque sozinho tudo o que der (skill `vini-<marca>`, configurações do projeto, portais, PDV, WhatsApp Web). Mostre o que achou para confirmar e pergunte, numa mensagem só, apenas o que não conseguir descobrir. Pergunta que tem padrão vem com a sugestão pronta.

Na skill `vini-<marca>` ou em `claude/config-reconectar-portal.md`, por loja e por portal:

- **Portal e endereço de login** (Portal do Parceiro iFood, 99Food Admin, CardápioWeb, sistema de caixa).
- **E-mail de acesso daquela loja** (o usuário, não a senha). Pode haver várias contas salvas no navegador: este é o que identifica a certa.
- **Navegador** onde aquele portal fica logado.
- **Quem faz o login** e por onde avisar (painel do Vini, WhatsApp do responsável, chat).
- **Método de confirmação** que o portal usa (e-mail, SMS, WhatsApp, app) — só para orientar quem vai entrar.

Faltou algo e a pessoa está presente: busque primeiro no sistema (o e-mail da conta costuma aparecer no próprio portal enquanto ainda está logado), mostre o que achou para confirmar e pergunte numa mensagem só apenas o que não conseguir descobrir. Grave a configuração.

## 2. Quando uma ronda encontra o portal deslogado

1. **Confirme** que é login mesmo: tela de entrar, pedido de senha ou de código, aviso de sessão expirada. Tente os outros navegadores conectados antes: o portal pode estar logado em outro.
2. **Isole**: marque aquele portal como deslogado (no painel, coleção `rotinas`, status "erro" com o motivo "Portal deslogado") e pause só as rondas que dependem dele. As outras rondas seguem.
3. **Prepare o login**: abra o endereço de login do portal numa aba e, se a página pedir primeiro o e-mail ou usuário, escreva o e-mail da conta daquela loja (da configuração). Pare antes da senha.
4. **Peça o login**:
   - Se a sessão tiver uma ferramenta de formulário seguro do navegador ou de gerenciador de senhas, use-a: a pessoa preenche ou aprova num cartão que o Vini não vê.
   - Senão, avise quem faz o login, curto: portal, loja, conta (e-mail), e que a página já está aberta no navegador tal, faltando só entrar. Crie também um alerta "alta" no painel.
5. **Retome sozinho**: nas rondas seguintes (ou numa checagem curta a cada 15 minutos enquanto estiver pendente), veja se o portal voltou. Voltou: marque o portal como ok, avise em uma linha que voltou e rode o que ficou pausado, começando pelo mais urgente (chamados com prazo, cancelamentos). Não voltou em 1 hora: repita o aviso uma vez; depois só no resumo do dia.

## 3. Para cair menos

Oriente na implantação e quando as quedas se repetirem:
- Marcar "manter conectado" em cada portal.
- Usar um navegador (ou perfil) só para o Vini, no computador que fica ligado, sem limpar cookies.
- Não entrar com a mesma conta em vários computadores ao mesmo tempo (alguns portais derrubam a sessão antiga).
- Preferir conexões oficiais (API ou conector do portal) quando existirem: elas não dependem de sessão no navegador.

## 4. Registro

Anote cada queda (portal, loja, hora, quanto tempo ficou fora, rondas afetadas). No relatório semanal, mostre quantas vezes cada portal caiu: quedas frequentes indicam que vale buscar a conexão oficial daquele portal.
