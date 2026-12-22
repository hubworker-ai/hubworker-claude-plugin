# Plugin do HubWorker para o Claude Code / Cowork

Liga o Claude ao **MCP pessoal** do HubWorker (`https://api.hubworker.ai/api/mcp/me`): ele consulta o que você
vê na tela e **propõe** mudanças que só gravam depois que você aprova no HubWorker.

## Instalar

1. No HubWorker: **Configurações > Conectar ao Claude > Gerar conexão** e copie a chave (`hwu_…`).
2. No Claude Code:

   ```
   /plugin marketplace add kleytonmirandabr/hubworker-claude-plugin
   /plugin install hubworker@hubworker
   ```

3. Cole a chave quando o Claude Code pedir. Ela fica no Keychain do macOS (nunca no `settings.json`).
4. Reinicie o Claude Code e peça: "quem sou eu no HubWorker?".

## Trocar a chave (expirou ou foi revogada)

```
/plugin configure hubworker@hubworker
```

Cole a nova e reinicie o Claude Code.

## Já tinha configurado o MCP à mão?

Remova a entrada antiga para não ficar com dois servidores `hubworker`:

```
claude mcp remove hubworker --scope user
```

## Estrutura

```
.claude-plugin/marketplace.json      o catálogo (este repo)
plugins/hubworker/
  .claude-plugin/plugin.json         manifesto + pedido da chave (userConfig sensível)
  .mcp.json                          o servidor MCP (HTTP, Authorization: Bearer <chave>)
  skills/hubworker/SKILL.md          como o Claude deve usar o HubWorker
```

Mudou o plugin? Suba a `version` no `plugin.json` e valide:

```
claude plugin validate . --strict && claude plugin validate plugins/hubworker --strict
```
