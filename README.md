# Plugin do HubWorker para o Claude Code / Cowork

Liga o Claude ao **MCP pessoal** do HubWorker (`https://api.hubworker.ai/api/mcp/me`): ele consulta o que você
vê na tela e **propõe** mudanças que só gravam com a sua aprovação.

A partir da versão 2.0.0 o plugin **não pede chave**: você entra no HubWorker pelo navegador e autoriza (OAuth).

## Instalar

1. No Claude Code:

   ```
   /plugin marketplace add hubworker-ai/hubworker-claude-plugin
   /plugin install hubworker@hubworker
   ```

2. Rode `/mcp`, escolha `hubworker` e siga o login no navegador: entre no HubWorker e clique em **Autorizar**.
3. Peça: "quem sou eu no HubWorker?".

A conexão aparece em **Configurações > Conectar ao Claude** no HubWorker, com o selo "Autorizada pelo Claude";
revogar ali derruba o acesso na hora. Se o login vencer, rode `/mcp` de novo.

## Onde você aprova

Você escolhe em **Configurações > Conectar ao Claude**, na opção **Onde você aprova** de cada conexão:

- **Sempre no HubWorker**: cada mudança espera a sua aprovação no sino do HubWorker.
- **O dia a dia no Claude**: mudanças simples você confirma na conversa; enviar, excluir, importar e mexer em vários
  itens continuam no HubWorker.
- **Tudo no Claude**: você confirma tudo na conversa. Um sim por engano já envia ou exclui.

Aprovar no Claude depende de o administrador liberar essa opção no seu perfil. Não use "permitir sempre" na
ferramenta de confirmar.

## Sem o plugin

```
claude mcp add --transport http hubworker https://api.hubworker.ai/api/mcp/me
```

Depois, `/mcp` para entrar, como acima.

## Atualizou da 1.x?

A 1.x guardava a chave `hwu_` (Keychain). A 2.0.0 não usa mais a chave: depois de atualizar, rode `/mcp` e entre.
A chave antiga continua valendo no HubWorker até vencer — se não for usá-la em outro lugar, revogue em
**Configurações > Conectar ao Claude**.

Quem precisa da chave (cliente sem login pelo navegador) gera em **Configurações > Conectar ao Claude >
Avançado: conectar com uma chave** e configura o servidor à mão, sem o plugin.

## Já tinha configurado o MCP à mão?

Remova a entrada antiga para não ficar com dois servidores `hubworker`:

```
claude mcp remove hubworker --scope user
```

## Estrutura

```
.claude-plugin/marketplace.json      o catálogo (este repo)
plugins/hubworker/
  .claude-plugin/plugin.json         manifesto (sem userConfig desde a 2.0.0)
  .mcp.json                          o servidor MCP (HTTP, só a URL; o login é OAuth)
  skills/hubworker/SKILL.md          como o Claude deve usar o HubWorker
```

Mudou o plugin? Suba a `version` no `plugin.json` e valide:

```
claude plugin validate . --strict && claude plugin validate plugins/hubworker --strict
```
