# Snippets mxGraph — diagrama de processo

Blocos prontos para copiar. Todos em XML uncompressed (`.drawio` aberto).

---

## Esqueleto do arquivo

```xml
<mxfile host="app.diagrams.net" agent="privea" version="24.7.17">
  <diagram id="asis-{slug}" name="AS-IS · {Processo}">
    <mxGraphModel dx="2400" dy="1400" grid="1" gridSize="10" guides="1" tooltips="1"
                  connect="1" arrows="1" fold="1" page="1" pageScale="1"
                  pageWidth="4681" pageHeight="1654" math="0" shadow="0">
      <root>
        <mxCell id="0" />
        <mxCell id="1" parent="0" />
        <!-- conteúdo -->
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
```

Arquivo de 2 páginas: `<mxfile ... pages="2">` com dois `<diagram>`.

**Exportar uma página específica:** `page_index` é **1-based** (draw.io ≥ 27.0.2). Página 1 = fluxo, página 2 = intervenções. `page_index=0` falha com `Invalid page index: pages are numbered from 1`.

---

## Título e subtítulo

```xml
<mxCell id="titulo" value="AS-IS · Processo {Nome} — {Cliente}"
  style="text;html=1;fontSize=28;fontStyle=1;align=left;verticalAlign=middle;fontColor=#1E1E1E;"
  vertex="1" parent="1">
  <mxGeometry x="40" y="20" width="900" height="40" as="geometry" />
</mxCell>
<mxCell id="subtitulo" value="Como o processo funciona hoje · validado com o cliente (DD/MM) · confidence 0,87"
  style="text;html=1;fontSize=13;align=left;verticalAlign=middle;fontColor=#666666;"
  vertex="1" parent="1">
  <mxGeometry x="40" y="58" width="1200" height="20" as="geometry" />
</mxCell>
```

---

## Legenda (topo à direita)

```xml
<mxCell id="legBox" value=""
  style="rounded=1;whiteSpace=wrap;html=1;fillColor=#FFFFFF;strokeColor=#B3B3B3;"
  vertex="1" parent="1">
  <mxGeometry x="1500" y="15" width="1180" height="120" as="geometry" />
</mxCell>
<mxCell id="legTit" value="LEGENDA"
  style="text;html=1;fontSize=13;fontStyle=1;align=left;fontColor=#1E1E1E;"
  vertex="1" parent="1">
  <mxGeometry x="1520" y="25" width="200" height="20" as="geometry" />
</mxCell>
<mxCell id="legTxt"
  value="&lt;b&gt;━━ AZUL&lt;/b&gt; transição AUTOMÁTICA (o sistema move sozinho) &amp;nbsp;&amp;nbsp;&amp;nbsp; &lt;b&gt;━━ CINZA&lt;/b&gt; transição MANUAL (alguém arrasta o card)&lt;br&gt;&lt;b&gt;━━ LARANJA&lt;/b&gt; loop de dúvida / exceção &amp;nbsp;&amp;nbsp;&amp;nbsp; &lt;b&gt;━━ VERMELHO&lt;/b&gt; ponto frágil&lt;br&gt;&lt;b&gt;◆&lt;/b&gt; decisão &amp;nbsp;&amp;nbsp; &lt;b&gt;▭&lt;/b&gt; passo &amp;nbsp;&amp;nbsp; &lt;b&gt;▱&lt;/b&gt; transição automática de fase &amp;nbsp;&amp;nbsp; &lt;b&gt;⬭&lt;/b&gt; início/fim"
  style="text;html=1;fontSize=11;align=left;verticalAlign=top;fontColor=#1E1E1E;"
  vertex="1" parent="1">
  <mxGeometry x="1520" y="45" width="1140" height="55" as="geometry" />
</mxCell>
<mxCell id="legAviso"
  value="&lt;b&gt;⚠ ARMADILHA DE NOME:&lt;/b&gt; {a fase X não significa o que o nome sugere — quem move é Y}"
  style="text;html=1;fontSize=11;align=left;fontColor=#B85450;"
  vertex="1" parent="1">
  <mxGeometry x="1520" y="103" width="1140" height="20" as="geometry" />
</mxCell>
```

---

## Pool e raias

```xml
<mxCell id="pool" value="{CLIENTE} — Processo {Nome}"
  style="swimlane;html=1;horizontal=0;startSize=30;fillColor=#FFFFFF;strokeColor=#666666;swimlaneFillColor=#FFFFFF;fontSize=14;fontStyle=1;"
  vertex="1" parent="1">
  <mxGeometry x="40" y="160" width="4600" height="1440" as="geometry" />
</mxCell>

<mxCell id="laneCliente" value="CLIENTE"
  style="swimlane;html=1;horizontal=0;startSize=170;fillColor=#FFFFFF;strokeColor=#999999;fontSize=13;fontStyle=1;"
  vertex="1" parent="pool">
  <mxGeometry x="30" y="0" width="4570" height="150" as="geometry" />
</mxCell>
<mxCell id="laneVendas" value="VENDAS"
  style="swimlane;html=1;horizontal=0;startSize=170;fillColor=#F9F9F9;strokeColor=#999999;fontSize=13;fontStyle=1;"
  vertex="1" parent="pool">
  <mxGeometry x="30" y="150" width="4570" height="190" as="geometry" />
</mxCell>
```

- `y` de cada raia = soma das alturas anteriores. Sem gap.
- Fundo alterna `#FFFFFF` / `#F9F9F9`.
- Raia de duas linhas no título: `value="PROJETOS /&#10;EXPEDIÇÃO"`.
- Altura: 110 (raia de 1 caixa) a 230 (raia com caixa + ramo abaixo).

---

## Passo comum

```xml
<mxCell id="p02"
  value="&lt;b&gt;2-6.&lt;/b&gt; Desmembra foto e digita pedido&lt;br&gt;flag engenharia · retira/entrega · final/vão"
  style="rounded=0;whiteSpace=wrap;html=1;fillColor=#DAE8FC;strokeColor=#6C8EBF;fontSize=11;"
  vertex="1" parent="laneVendas">
  <mxGeometry x="210" y="55" width="210" height="60" as="geometry" />
</mxCell>
```

## Início / fim

```xml
<mxCell id="p01"
  value="&lt;b&gt;1.&lt;/b&gt; Envia projeto com foto&lt;br&gt;&lt;i&gt;WhatsApp do vendedor&lt;/i&gt;"
  style="rounded=1;whiteSpace=wrap;html=1;fillColor=#D5E8D4;strokeColor=#82B366;fontSize=11;arcSize=40;"
  vertex="1" parent="laneCliente">
  <mxGeometry x="230" y="40" width="170" height="60" as="geometry" />
</mxCell>
```

## Decisão

```xml
<mxCell id="d10" value="Aprova?"
  style="rhombus;whiteSpace=wrap;html=1;fillColor=#FFF2CC;strokeColor=#D6B656;fontSize=11;"
  vertex="1" parent="laneFinanceiro">
  <mxGeometry x="950" y="25" width="130" height="80" as="geometry" />
</mxCell>
```

Duas linhas: `value="Tem flag&#10;de molde?"` (aqui `&#10;` é correto).

## Transição automática do sistema

```xml
<mxCell id="p08"
  value="&lt;b&gt;8.&lt;/b&gt; Sistema move p/ Aguardando Financeiro&lt;br&gt;&lt;i&gt;exige: pedido de venda + flag + foto&lt;/i&gt;"
  style="shape=process;whiteSpace=wrap;html=1;fillColor=#E1D5E7;strokeColor=#9673A6;fontSize=11;"
  vertex="1" parent="laneVendas">
  <mxGeometry x="690" y="55" width="210" height="60" as="geometry" />
</mxCell>
```

## Ponto frágil (as-is)

```xml
<mxCell id="p24"
  value="&lt;b&gt;21.&lt;/b&gt; Envia TXT de remessa&lt;br&gt;&lt;i&gt;⚠ WhatsApp OU e-mail pessoal&lt;/i&gt;"
  style="rounded=0;whiteSpace=wrap;html=1;fillColor=#F8CECC;strokeColor=#B85450;fontSize=11;"
  vertex="1" parent="laneFornecedor">
  <mxGeometry x="2680" y="45" width="190" height="60" as="geometry" />
</mxCell>
```

## Ator externo

```xml
<mxCell id="p23"
  value="&lt;b&gt;20.&lt;/b&gt; Produz&lt;br&gt;&lt;i&gt;linha mostarda no Vendas&lt;/i&gt;"
  style="rounded=0;whiteSpace=wrap;html=1;fillColor=#F5F5F5;strokeColor=#999999;fontSize=11;"
  vertex="1" parent="laneFornecedor">
  <mxGeometry x="2420" y="45" width="180" height="60" as="geometry" />
</mxCell>
```

---

## Arestas

```xml
<!-- manual (cinza) -->
<mxCell id="c1"
  style="edgeStyle=orthogonalEdgeStyle;html=1;strokeColor=#666666;strokeWidth=2;endArrow=classic;"
  edge="1" parent="pool" source="p01" target="p02">
  <mxGeometry relative="1" as="geometry" />
</mxCell>

<!-- automática (azul) com rótulo -->
<mxCell id="c3" value="AUTO"
  style="edgeStyle=orthogonalEdgeStyle;html=1;strokeColor=#3DADFF;strokeWidth=2;endArrow=classic;fontSize=10;fontColor=#3DADFF;"
  edge="1" parent="pool" source="p07" target="p08">
  <mxGeometry relative="1" as="geometry" />
</mxCell>

<!-- ramo de decisão saindo por baixo -->
<mxCell id="c7" value="NÃO"
  style="edgeStyle=orthogonalEdgeStyle;html=1;strokeColor=#B85450;strokeWidth=2;endArrow=classic;fontSize=10;fontColor=#B85450;exitX=0.5;exitY=1;exitDx=0;exitDy=0;"
  edge="1" parent="pool" source="d10" target="p10b">
  <mxGeometry relative="1" as="geometry" />
</mxCell>

<!-- loop de retorno (tracejado, com explicação) -->
<mxCell id="c17" value="engenharia libera quando&#10;TODAS as dúvidas resolvidas"
  style="edgeStyle=orthogonalEdgeStyle;html=1;strokeColor=#D79B00;strokeWidth=2;endArrow=classic;dashed=1;fontSize=10;fontColor=#D79B00;exitX=0;exitY=0.5;exitDx=0;exitDy=0;entryX=0.5;entryY=0;entryDx=0;entryDy=0;"
  edge="1" parent="pool" source="p18" target="p15">
  <mxGeometry relative="1" as="geometry" />
</mxCell>

<!-- waypoint manual quando a rota automática cruza uma caixa -->
<mxCell id="c28" value="SIM"
  style="edgeStyle=orthogonalEdgeStyle;html=1;strokeColor=#666666;strokeWidth=2;endArrow=classic;fontSize=10;exitX=0.5;exitY=1;exitDx=0;exitDy=0;entryX=0.5;entryY=0;entryDx=0;entryDy=0;"
  edge="1" parent="pool" source="d7" target="d5">
  <mxGeometry relative="1" as="geometry">
    <Array as="points">
      <mxPoint x="3895" y="1110" />
    </Array>
  </mxGeometry>
</mxCell>
```

**Sempre que a aresta cruza raias, `parent="pool"`.** As âncoras (`exitX/exitY/entryX/entryY`) evitam que o roteador automático atravesse caixas — use assim que o preview mostrar cruzamento.

---

## Marcação de mudança no TO-BE

```xml
<!-- AJUSTA: mesmo fill, borda azul grossa -->
style="rounded=0;whiteSpace=wrap;html=1;fillColor=#DAE8FC;strokeColor=#1F6FC4;strokeWidth=3;fontSize=11;"

<!-- CRIA: verde tracejado -->
style="rounded=0;whiteSpace=wrap;html=1;fillColor=#E8FFE8;strokeColor=#2D7600;strokeWidth=3;dashed=1;fontSize=11;"

<!-- ponto que o to-be corrigiu -->
style="rounded=0;whiteSpace=wrap;html=1;fillColor=#D5E8D4;strokeColor=#2D7600;strokeWidth=3;fontSize=11;"
```

### Badge de intervenção

```xml
<mxCell id="i6tag" value="I-6"
  style="ellipse;whiteSpace=wrap;html=1;fillColor=#1F6FC4;strokeColor=none;fontColor=#FFFFFF;fontSize=11;fontStyle=1;"
  vertex="1" parent="laneVendas">
  <mxGeometry x="2050" y="25" width="36" height="28" as="geometry" />
</mxCell>
```

Posição: canto superior direito do passo — `x = passo.x + passo.width - 18`, `y = passo.y - 15`.
Badge de 4 caracteres (`I-10`): `width="40" fontSize="10"`.

### Fase nova

```xml
<mxCell id="f01b"
  value="&lt;b&gt;NOVA FASE · F01b — REPROVADO FINANCEIRO&lt;/b&gt;&lt;br&gt;campo obrigatório: &lt;i&gt;motivo&lt;/i&gt; (crédito · inadimplência · condição)&lt;br&gt;saídas: resolve pendência · vira orçamento · exclui"
  style="rounded=0;whiteSpace=wrap;html=1;fillColor=#E8FFE8;strokeColor=#2D7600;strokeWidth=3;dashed=1;fontSize=11;"
  vertex="1" parent="laneFinanceiro">
  <mxGeometry x="880" y="125" width="270" height="75" as="geometry" />
</mxCell>
```

---

## Página 2 — painéis

### Painel de onda

```xml
<mxCell id="o1"
  value="ONDA 1 — INSTRUMENTAR&#10;não muda como ninguém trabalha; só passa a registrar"
  style="swimlane;html=1;startSize=52;fillColor=#E8F4FF;strokeColor=#1F6FC4;fontSize=14;fontStyle=1;verticalAlign=top;"
  vertex="1" parent="1">
  <mxGeometry x="40" y="100" width="700" height="440" as="geometry" />
</mxCell>

<mxCell id="i2"
  value="&lt;b&gt;I-2 · Registrar a entrega no sistema&lt;/b&gt;&lt;br&gt;&lt;i&gt;resolve:&lt;/i&gt; WS-6 · HPS-4&lt;br&gt;&lt;i&gt;hoje:&lt;/i&gt; entrega não é informada no sistema&lt;br&gt;&lt;i&gt;vira:&lt;/i&gt; baixa na tela de rota — data/hora + quem recebeu&lt;br&gt;&lt;b&gt;sem isso não existe lead time real&lt;/b&gt;"
  style="rounded=1;whiteSpace=wrap;html=1;fillColor=#FFFFFF;strokeColor=#1F6FC4;strokeWidth=2;fontSize=11;align=left;verticalAlign=top;spacing=8;"
  vertex="1" parent="o1">
  <mxGeometry x="20" y="65" width="660" height="110" as="geometry" />
</mxCell>
```

Estrutura do card: título em `<b>` · `resolve:` · `hoje:` · `vira:` · consequência em `<b>`.
Intervenção bloqueada: `strokeColor=#B85450;strokeWidth=3` + linha `🔴 BLOQUEIO: ...`.

### Gate entre ondas

```xml
<mxCell id="gate"
  value="⛔ GATE — 30 a 60 dias de dados coletados antes da Onda 3. Sem dado, a Onda 3 é chute."
  style="rounded=1;whiteSpace=wrap;html=1;fillColor=#FFF2CC;strokeColor=#D6B656;strokeWidth=2;fontSize=13;fontStyle=1;"
  vertex="1" parent="1">
  <mxGeometry x="40" y="560" width="2180" height="40" as="geometry" />
</mxCell>
```

### Tabela

```xml
<!-- header -->
<mxCell id="spH1" value="&lt;b&gt;Situação&lt;/b&gt;"
  style="rounded=0;whiteSpace=wrap;html=1;fillColor=#B0E3E6;strokeColor=#0E8088;fontSize=11;"
  vertex="1" parent="spBox">
  <mxGeometry x="16" y="44" width="480" height="30" as="geometry" />
</mxCell>
<!-- célula -->
<mxCell id="spR1a" value="Pedido simples, poucas janelas, urgente"
  style="rounded=0;whiteSpace=wrap;html=1;fillColor=#FFFFFF;strokeColor=#0E8088;fontSize=11;align=left;spacing=6;"
  vertex="1" parent="spBox">
  <mxGeometry x="16" y="74" width="480" height="34" as="geometry" />
</mxCell>
```

Células adjacentes compartilham borda: `x` da próxima = `x + width` da anterior (sem gap). Linha = +34 no `y`.

---

## Numeração — convenção

| Forma | Quando |
|---|---|
| `1.` `7.` `15.` | Passo comum, sequencial |
| `2-6.` | Passos consolidados numa caixa |
| `10b.` `25b.` | Ramo de exceção que sai do passo `10`/`25` |
| `22b.` | Contraparte de um handoff (o outro lado de `22.`) |

Um número, um retângulo. Os dois lados de um handoff (fornecedor **envia** / empresa **importa**) são dois passos, não um — o segundo leva sufixo `b`.

Checagem antes de entregar:

```bash
grep -o 'value="&lt;b&gt;[0-9][0-9a-b-]*\.' arquivo.drawio | sort | uniq -d
```

---

## Escape de caracteres em `value`

| Caractere | Escape |
|---|---|
| `<` `>` | `&lt;` `&gt;` |
| `&` | `&amp;` |
| `"` | `&quot;` |
| quebra (caixa HTML) | `&lt;br&gt;` |
| quebra (losango/raia) | `&#10;` |
| espaço forçado | `&amp;nbsp;` |

Tag HTML dentro do `value` entra escapada: `&lt;b&gt;texto&lt;/b&gt;`.
