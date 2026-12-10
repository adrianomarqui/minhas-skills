# drawio-processo

Skill para criar diagramas editáveis de processos operacionais no formato `.drawio`, com raias por área, fluxo numerado, semântica visual nas conexões e análise separada do fluxo.

## Dependências

- Um host de agente compatível com skills e MCP, como Claude Code.
- Node.js 22 ou superior.
- [draw.io Desktop](https://github.com/jgraph/drawio-desktop), necessário para exportar e inspecionar os previews PNG.
- O servidor MCP `drawio-file-utils`, mantido no projeto [Scientific Illustrator](https://github.com/icebird1998/scientific-illustrator). A skill usa as ferramentas `drawio_write_xml`, `drawio_validate` e `drawio_export` desse servidor. O servidor MCP é um projeto comunitário independente; não é mantido oficialmente pelo draw.io.

## Instalação do MCP

Clone o projeto que fornece o servidor:

```bash
git clone https://github.com/icebird1998/scientific-illustrator.git ~/tools/scientific-illustrator
```

Adicione o servidor ao arquivo `.mcp.json` do projeto onde a skill será usada. Substitua `/CAMINHO/ABSOLUTO` pelo caminho real onde clonou o repositório:

```json
{
  "mcpServers": {
    "drawio-file-utils": {
      "command": "node",
      "args": [
        "/CAMINHO/ABSOLUTO/scientific-illustrator/plugins/scientific-illustrator/scripts/server.mjs"
      ]
    }
  }
}
```

Reinicie o host e confirme que `drawio_write_xml`, `drawio_validate` e `drawio_export` aparecem entre as ferramentas MCP disponíveis. O servidor procura a instalação local do draw.io Desktop; se ela estiver em um local não padrão, configure `DRAWIO_PATH` conforme as instruções do [projeto do MCP](https://github.com/icebird1998/scientific-illustrator).

## Instalação da skill

Copie a pasta `drawio-processo` para `~/.claude/skills/` ou para `<projeto>/.claude/skills/`. Mantenha a pasta `references/` junto com o `SKILL.md`: ela contém os snippets mxGraph usados para montar os diagramas.

Consulte [`SKILL.md`](SKILL.md) para o fluxo de trabalho e [references/snippets-mxgraph.md](references/snippets-mxgraph.md) para os exemplos XML.
