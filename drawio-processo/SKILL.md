---
name: drawio-processo
description: Desenha diagramas de processo em draw.io (.drawio/mxGraph) com qualidade de consultoria — swimlane BPMN as-is e to-be, numeração sequencial, semântica na cor da seta e separação entre fluxo e argumento. Use quando o pedido for mapear, desenhar, diagramar ou visualizar um processo, fluxo operacional, procedimento, handoff entre áreas, ou comparar estado atual (as-is) com estado alvo (to-be) em draw.io, diagrams.net, mxGraph ou .drawio. Não use para diagrama de arquitetura de software, ERD, sequência UML, infraestrutura, ou para replicar uma figura existente a partir de imagem.
---

# Diagramas de processo em draw.io

Um diagrama de processo é **artefato de comunicação**, não projeção de um documento. Ele responde a uma pergunta: *como o trabalho anda daqui até lá, e quem toca em quê*. Tudo que não responde a isso vai para outro lugar — outra página, outro documento, ou fora.

## A falha que esta skill existe para evitar

Ao converter um documento de processo em diagrama, o instinto é mapear cada seção do texto para um elemento gráfico: os gaps viram caixas vermelhas, as métricas viram um rodapé, as ondas de implementação viram um painel, os códigos de rastreabilidade viram rótulos. O resultado tem toda a informação e nenhuma leitura — parede de texto em formato de fluxograma.

O diagrama fica bom quando carrega **menos** que o documento, e o que carrega está hierarquizado.

---

## Fase 1 · Antes de escrever XML

### 1.1 Leia a fonte inteira

Processo mal desenhado quase sempre é processo mal lido. Antes de qualquer geometria, extraia:

| O que | Por quê |
|---|---|
| Atores e a qual área pertencem | Define as raias |
| Gatilho de início e condição de fim | Define as bordas |
| Passos em ordem | Define o eixo X |
| Pontos de decisão e seus ramos | Define as bifurcações |
| Transições automáticas vs. manuais | É a informação mais valiosa de um processo e quase sempre está no texto |
| Loops e exceções | São o que o leitor não enxerga sozinho |
| Sistemas/canais por passo | Vira subtítulo em itálico, nunca caixa própria |

### 1.2 Decida a granularidade — consolide

**Regra: 30 a 50 vértices no diagrama de fluxo.** Acima disso, o leitor perde o fio.

Consolide passos que uma pessoa executa em sequência, no mesmo sistema, sem decisão entre eles:

```
❌ P02 Desmembrar foto · P03 Inserir pedido · P04 Informar retira/entrega ·
   P05 Marcar processos especiais · P06 Informar final/vão · P07 Anexar fotos
   → 6 caixas

✅ "2-6. Desmembra foto e digita pedido
    flag engenharia · retira/entrega · final/vão"
   → 1 caixa, os detalhes viram subtítulo
```

Variações de uma mesma operação (três telas diferentes para a mesma bipagem) são **uma caixa com as variantes em itálico**, não três caixas paralelas.

### 1.3 Separe fluxo de argumento

Esta é a decisão que mais afeta a qualidade. Classifique cada coisa que você quer mostrar:

| Vai no diagrama de fluxo | Vai para página 2 (ou fica fora) |
|---|---|
| Passos, atores, decisões, loops | Análise de causa, diagnóstico |
| Gatilho automático vs. manual | Métricas habilitadas |
| Pontos frágeis (marcados, não explicados) | Plano de implementação / ondas |
| Nome da fase e campos obrigatórios | Tabelas de critério e trade-off |
| Sistema/canal em itálico | Rastreabilidade a gaps/requisitos |
| | Hipóteses e evidências que as sustentam |

Se o to-be tem análise (white space, elos fracos, intervenções, métricas, riscos abertos), ele é um **arquivo de 2 páginas**: `1 · Fluxo alvo` e `2 · Intervenções`. Nunca comprima a análise no rodapé do fluxo.

---

## Fase 2 · Convenções de desenho

### 2.1 Estrutura de arquivo

```
mxfile
└── diagram "1 · Fluxo alvo"
    ├── titulo (fontSize 28) + subtitulo (fontSize 13, #666666)
    ├── caixa de LEGENDA — topo à direita, ao lado do título
    └── pool (swimlane horizontal=0)
        └── raias (uma por área, fundo alternado #FFFFFF / #F9F9F9)
            └── passos, decisões, notas
```

`pageWidth="4681" pageHeight="1654"` (A0 paisagem) acomoda um processo completo sem rolagem vertical.

Arestas com `parent="pool"` quando cruzam raias; com `parent="<raia>"` quando ficam dentro de uma.

### 2.2 Numeração sequencial — nunca códigos internos

O leitor conta: `1.`, `2-6.`, `7.`, `8.` … `31.`

```
❌ P02-P03 · F07 · D10 · GAP-19 · WS-3 · HPS-1
✅ 2-6. · 19. · 21.
```

Códigos de rastreabilidade (`GAP-nn`, `WS-n`, `FR-nn`) pertencem ao documento-fonte e à página 2. No fluxo eles só aparecem quando o **cliente** usa esse vocabulário no dia a dia — nome de fase de kanban, por exemplo, é vocabulário dele e fica.

### 2.3 HTML no label, sempre

Hierarquia dentro da caixa é o que separa legível de parede de texto:

```xml
value="&lt;b&gt;21.&lt;/b&gt; Analista Sênior importa o TXT&lt;br&gt;
       → AUTO &quot;Em Remessa&quot; + códigos de barras&lt;br&gt;
       &lt;i&gt;⚠ sempre a mesma pessoa&lt;/i&gt;"
```

- `<b>` — número + ação principal
- texto normal — o resultado ou a regra
- `<i>` — sistema, canal, ressalva, alerta
- `<br>` — quebra

Nunca use `&#10;` em caixa de passo (quebra crua, tudo no mesmo peso). `&#10;` só em label de decisão (losango) e em título de raia.

**Máximo 3 linhas por caixa.** Se não cabe, a informação é de página 2.

### 2.4 Semântica na cor da ARESTA

O tipo de transição é propriedade do fluxo, não do passo. Codifique na seta e o leitor lê o padrão sem ler o texto:

| Cor | Hex | Significa |
|---|---|---|
| Azul | `#3DADFF` | Transição AUTOMÁTICA — o sistema move sozinho |
| Cinza | `#666666` | Transição MANUAL — alguém executa/arrasta |
| Laranja | `#D79B00` | Loop de dúvida, reciclo, exceção |
| Vermelho | `#B85450` | Ponto frágil (as-is) |
| Verde | `#2D7600` | Ponto que o to-be corrigiu |

Aresta de retorno/loop: `dashed=1`.
Rótulo curto direto na aresta: `AUTO`, `SIM`, `NÃO`, `insucesso`.

Não repita "⚙️ AUTOMÁTICO" dentro da caixa — a seta já disse.

### 2.5 Paleta padrão do draw.io

Use os presets da ferramenta. O cliente reconhece, e quem reabrir para editar continua no mesmo vocabulário visual.

| Uso | fill / stroke |
|---|---|
| Passo comum | `#DAE8FC` / `#6C8EBF` |
| Início, fim, estado bom | `#D5E8D4` / `#82B366` |
| Decisão (losango) | `#FFF2CC` / `#D6B656` |
| Ponto frágil / alerta | `#F8CECC` / `#B85450` |
| Loop, exceção | `#FFE6CC` / `#D79B00` |
| Transição automática do sistema | `#E1D5E7` / `#9673A6` |
| Financeiro / faturamento | `#B0E3E6` / `#0E8088` |
| Ator externo (fornecedor, prestador) | `#F5F5F5` / `#999999` |

Nunca invente hex customizado.

### 2.6 Formas

| Forma | style | Uso |
|---|---|---|
| Retângulo | `rounded=0` | Passo executado por pessoa |
| Arredondado | `rounded=1;arcSize=40` | Início e fim do processo |
| Losango | `rhombus` | Decisão — label com `&#10;`, 130×80 |
| Seta chanfrada | `shape=process` | Transição automática de fase do sistema |

Largura de caixa 170–250px. Altura 60–75px.

### 2.7 Marcar mudança no to-be

Três estados visuais, e nenhum deles infla a caixa:

| Estado | Como |
|---|---|
| MANTÉM | Mesmo estilo do as-is |
| AJUSTA | Mesmo fill, `strokeColor=#1F6FC4;strokeWidth=3` (borda azul grossa) |
| CRIA | `fillColor=#E8FFE8;strokeColor=#2D7600;strokeWidth=3;dashed=1` |

**Badge de intervenção** — elipse 36×28, `fillColor=#1F6FC4;strokeColor=none;fontColor=#FFFFFF`, com `I-1`, `I-6`, posicionada sobre a borda do passo. Marca a intervenção sem uma linha sequer de texto dentro da caixa. O detalhe dela vive na página 2.

### 2.8 Legenda no topo

Box delimitado no canto superior direito, ao lado do título — não no rodapé. Contém:

1. O que cada cor de aresta significa
2. O que cada forma significa
3. **Um aviso em `#B85450`** quando o processo tem uma armadilha de leitura (nome de fase que engana, etapa que parece o que não é). Essa linha costuma ser a mais útil do diagrama inteiro.

---

## Fase 3 · Página 2 (só quando há análise)

Grid de painéis, cada um um `swimlane` com cards de ~660px de largura, `align=left;verticalAlign=top;spacing=8`. `pageWidth="2339"` (A1 retrato) ou o que couber.

Padrões que funcionam:

- **Ondas/fases de implementação** — um swimlane por onda, cards de intervenção dentro, cada card com `resolve:` / `hoje:` / `vira:` e uma linha em negrito com a consequência
- **Gate entre ondas** — barra horizontal larga, `#FFF2CC`, atravessando as ondas
- **Diagnósticos** (white spaces, elos fracos) — grid de cards curtos com severidade
- **Hipótese** — box com as citações da fonte como cards separados, e a leitura/conclusão em card destacado embaixo
- **Tabela de critério** — células reais (`rounded=0`, header `#B0E3E6`), não texto corrido
- **Limites** — "o que este desenho NÃO resolve", em cinza, no rodapé

Regra: cada painel responde uma pergunta. Se dois painéis respondem a mesma, funda.

---

## Fase 4 · Escrever e verificar

### 4.1 Ferramenta

Use o MCP `drawio-file-utils` para escrever, validar e exportar os arquivos. Esta skill é o fluxo de criação por arquivo: quando o host exigir `workflow_context`, passe `explicit-file-only-request` ao `drawio_write_xml`. A configuração do servidor está em [README.md](README.md).

```
drawio_write_xml   → grava e valida a estrutura
drawio_export      → PNG de preview (width=2000, embed=false)
drawio_validate    → confere um arquivo existente
```

**`page_index` é 1-based** (draw.io desktop ≥ 27.0.2; era 0-based antes). Num arquivo de 2 páginas, `page_index=1` é o fluxo e `page_index=2` são as intervenções. Passar `0` devolve:

```
Invalid page index: pages are numbered from 1 (0-based before v27.0.2)
```

Sem `page_index`, exporta a primeira página.

Use `drawio_create_diagram` (o construtor estruturado) apenas para diagramas simples sem swimlane; ele não expressa raias aninhadas nem HTML em label com fidelidade.

**XML pronto para copiar:** `references/snippets-mxgraph.md` — esqueleto, pool, raias, cada tipo de caixa, arestas com âncora, badges, painéis de página 2, tabela e escape de caracteres. Leia antes de escrever o primeiro `<mxCell>`.

### 4.2 Verificação visual é obrigatória

**Sempre exporte um PNG e olhe.** Erro de sobreposição, aresta cruzando o canvas e caixa estourando a raia não aparecem na validação estrutural — só no pixel.

Ciclo: escrever → exportar preview → ler o PNG → corrigir → reexportar.

As três colisões que aparecem sempre, e o conserto:

| Sintoma no PNG | Causa | Conserto |
|---|---|---|
| Caixa sobre um losango | Passo e decisão compartilham faixa de `x` na mesma raia | Mova o passo ~300px no eixo X, para longe do losango |
| Ramo lateral cortando o fluxo principal | Caixa de exceção posta à direita, no caminho da linha reta | Ponha o ramo **abaixo** do passo que o origina e ligue com `exitX=0.5;exitY=1` |
| Caixa estourando a borda da raia | `x + width` passa da largura útil da raia | Recue o `x`; a última caixa deve terminar ~80px antes do fim |

Regra prática: decisão e passo nunca na mesma faixa de `x`; ramo secundário vai para a linha de baixo, nunca para o lado.

### Numeração duplicada — o PNG não pega

Dois passos com o mesmo número em pontos distantes do canvas passam despercebidos a olho. Grepe antes de entregar:

```bash
grep -o 'value="&lt;b&gt;[0-9][0-9a-b-]*\.' arquivo.drawio | sort | uniq -d
```

Saída vazia = ok. Se listar algo, confira cada ocorrência:

```bash
grep -o 'id="[a-z0-9]*" value="&lt;b&gt;22\.[^"]\{0,70\}' arquivo.drawio
```

Causa típica: dois lados de um mesmo handoff (fornecedor **envia** o TXT / a empresa **importa** o TXT) recebem o número do evento, não do passo. Conserto: sufixo `b` no segundo (`22.` → `22b.`), que é a mesma convenção já usada para ramo de exceção (`10b.`, `25b.`).

Num arquivo de 2 páginas o grep também acusa a lista numerada dos painéis (`1.`, `2.`, `3.` do bloco "o que não resolve"). Esse é falso positivo — confira o `id` antes de mexer.

### 4.3 Checklist antes de entregar

- [ ] 30–50 vértices no fluxo
- [ ] Numeração sequencial, sem código interno de documento
- [ ] **Sem número duplicado** — `grep ... | sort | uniq -d` vazio (§4.2)
- [ ] Toda caixa com `<b>`/`<i>`/`<br>`, máximo 3 linhas
- [ ] Cor da aresta carrega o tipo de transição
- [ ] Paleta padrão do draw.io
- [ ] Legenda no topo, com aviso de armadilha se houver
- [ ] Nenhuma aresta cruza uma caixa (conferido no PNG)
- [ ] Análise fora do fluxo (página 2 ou documento)
- [ ] to-be marca MANTÉM/AJUSTA/CRIA e traz badges de intervenção
- [ ] Rodapé/subtítulo diz o status: validado com o cliente, ou proposto e não validado

### 4.4 Entrega

Grave o `.drawio` (editável, é a fonte) junto com um `.png` `embed=true` — o PNG carrega o XML dentro, então quem receber consegue reabrir e editar sem o arquivo original.

---

## Honestidade no desenho

Um diagrama de processo mente com facilidade — desenhar uma seta onde não há gatilho, ou uma fase onde não há fase, cria realidade que a operação não tem.

- Passo que a fonte não descreve: **não desenhe**. Se é estrutural, marque como lacuna explícita.
- Fase que a fonte cita mas não existe no sistema: diga que o card permanece na anterior.
- Estado sem fase no board (o clássico "volta pro vendedor"): desenhe tracejado e escreva *sem fase no kanban* — é justamente o achado.
- To-be: separe o que existe do que é proposta. Proposta sem origem rastreável é invenção.
- Quando a causa é hipótese, desenhe a medição, não a solução.
