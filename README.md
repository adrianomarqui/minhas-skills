# minhas-skills

Coleção de skills para Claude Code / Claude. Cada skill fica em sua própria pasta, com um `SKILL.md`.

## Skills

| Skill | O que faz |
|-------|-----------|
| [`storytelling-viciante`](storytelling-viciante/) | Cria, audita e reescreve roteiros de vídeo pelo método de 5 etapas de Tuan Le (Stop, Stay, Feel, Finish, Send). |
| [`drawio-processo`](drawio-processo/) | Desenha diagramas de processos operacionais em draw.io com swimlanes, convenções visuais e revisão por preview. |

## Instalação

Copie a pasta da skill desejada para o diretório de skills do Claude Code:

```bash
git clone https://github.com/adrianomarqui/minhas-skills.git
cp -r minhas-skills/storytelling-viciante ~/.claude/skills/
cp -r minhas-skills/drawio-processo ~/.claude/skills/
```

Para instalar só em um projeto, use `<projeto>/.claude/skills/`.

`drawio-processo` requer o MCP `drawio-file-utils` e o draw.io Desktop para exportar e revisar previews. Consulte [as dependências e a instalação](drawio-processo/README.md) antes de usar essa skill.

## Licença

[MIT](LICENSE)
