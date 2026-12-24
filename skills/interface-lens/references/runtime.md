# Runtime de inspeção

`scripts/inspect.js` instala `window.VisualInspector`. Reexecutar remove a instância anterior antes de instalar outra. Veja [agentes.md](agentes.md) para carregar o arquivo em cada harness.

O runtime não envia dados nem persiste preferências. Os retornos são locais e podem incluir textos visíveis. Escolha o que salvar; não publique conteúdo de sessões reais como exemplo do projeto.

## API

| Chamada | Retorno |
| --- | --- |
| `report({ maxFindings })` | Texto curto com tecnologias, tema, tokens, componentes, cobertura e achados. Ponto de partida para o agente. |
| `context()` | O contexto do produto em dados. Formato abaixo. |
| `audit()` | `findings`, `coverage`, `focus`, `tolerancePx`, `lines` (as linhas de cada contêiner, abaixo) e `internals` (partes de texto e ícone de cada controle). `status: "heuristic"` é deliberado. |
| `scan({ maxScreens })` | Assíncrona. Rola a janela tela a tela, junta os achados de cada trecho (cada um com `scrollY`) e devolve a rolagem ao ponto inicial. Retorna `screens`, `complete` e `findings`. Não alcança contêineres com rolagem própria. |
| `measurements()` | Componentes, níveis, nome de framework e retângulos em pixels CSS. |
| `snapshot()` | Rota, viewport, componentes com retângulo e estilo, e achados. É JSON: guarde no agente para sobreviver a recargas. |
| `diff(antes, depois?)` | `added`, `removed`, `moved`, `resized`, `restyled`, `unchanged` e `findings` (`resolved`, `introduced`, `remaining`). Sem `depois`, compara com o estado atual. |
| `select(seletor)` | Fixa a seleção e devolve o retângulo; `select(null)` volta a seguir o ponteiro. Aceita `host >>> interno` para shadow roots abertos. |
| `refresh()` | Mede e redesenha na hora, sem esperar o próximo quadro. Devolve `components`, `findings` e `covered`. |
| `toggleFocus()` | Liga ou desliga o modo foco. Devolve o novo estado. |
| `toggleGuides()`, `togglePanel()` | Mostra ou oculta as guias e o painel. Devolvem o novo estado. |
| `movePanel(x, y)` | Posiciona o painel; sem argumentos, devolve o posicionamento automático. |
| `remove()` | Desfaz a injeção, listeners e observers. Não toca os elementos originais. |

Compare `snapshot()` e `diff()` na mesma rota, viewport e posição de rolagem; `viewportChanged` avisa quando não é o caso. A chave de cada componente é seu seletor, então inserir irmãos antes de um elemento sem `id` nem `aria-label` pode trocá-la.

## Componentes

Entram como componentes os elementos semânticos, os controles, os blocos de texto e as mídias. Entram também os contêineres sem semântica que pintam uma caixa visível, porque um card costuma ser só um `div`:

- `Card`: tem borda, raio ou sombra e agrupa mais de um componente. O nome vem do título ou do começo do texto.
- `Superfície`: pinta um fundo diferente do que está atrás, sem as marcas de card.
- `Bloco`: caixa pintada sem texto nem controle dentro, como barra de progresso, avatar, esqueleto de carregamento ou barra de gráfico feita com `div`.
- `Clicável`: responde ao clique (`cursor: pointer`) sem ser botão, link nem ter papel de controle.
- `Gráfico`: SVG ou canvas de Recharts, ApexCharts, Highcharts, ECharts, Plotly ou Chart.js. Outros gráficos aparecem como `Canvas` ou `Imagem vetorial` (SVG maior que um ícone).

Nas guias, cards, superfícies e gráficos têm contorno mais forte e uma etiqueta com o tipo no canto, porque o contorno coincide com a borda do próprio contêiner.

O papel ARIA vale mais que a tag: `ul[role="menu"]` é um `Menu`, `div[role="radio"]` é uma `Opção`. Listas, figuras, títulos de `h1` a `h6`, regiões e controles declarados por papel (rádio, combobox, item de árvore, conteúdo editável) também entram.

Um contêiner com o mesmo fundo do que está atrás e sem borda nem sombra não é desenhado para ninguém e fica de fora. Blocos e clicáveis são procurados só no que toca a viewport; um elemento posicionado para fora de um contêiner que está fora da tela pode escapar. O conteúdo de um canvas não é inspecionável; só a caixa dele.

## Modo foco

O inspetor só mede o que a aplicação mostra por cima. Um elemento sai do foco em dois casos:

- Há um modal declarado por cima (`<dialog>` aberto com `showModal()`, `aria-modal="true"` ou `role="alertdialog"`) e o elemento não está dentro dele nem em uma camada aberta acima dele, como o menu de um seletor. Vale mesmo quando o modal não pinta pano de fundo.
- Outra camada pinta sobre ele em todos os pontos testados: pano de fundo, drawer, cabeçalho fixo, menu aberto. Sobreposições transparentes, como o pseudo-elemento que torna um card inteiro clicável, não escondem nada.

`audit().focus` e `context().focus` trazem `on`, `covered` (quantos elementos ficaram de fora) e `layer` (`selector`, `name`, `modal`) quando há um diálogo em foco. `coverage.covered` repete a contagem. `toggleFocus()` ou a opção `focus: false` voltam a incluir tudo o que é visível.

A decisão vem do teste de ponto do navegador. Para elementos com `pointer-events: none` e para modais declarados, que o teste de ponto não resolve, a ordem de pintura é estimada por top layer, `z-index` dos posicionados e ordem no documento.

## Achados

Cada achado traz `rule`, `category` (`alinhamento`, `consistência`, `legibilidade`, `layout`, `mídia` ou `acessibilidade`), `selector` (único no documento), `bounds`, `deltaPx`, `confidence` e `message`.

- `medido`: geometria lida diretamente, como um ícone fora do centro da própria caixa.
- `candidato`: hipótese que pede comparação visual. A referência vem dos irmãos, da relação entre medidas do próprio componente ou de uma recomendação pública, nunca de um tamanho inventado.
- `requisito`: regra que o adaptador declarou.

| Regra | O que compara |
| --- | --- |
| `icone-texto-y`, `icone-botao-x`, `icone-botao-y`, `conteudo-botao-x` | Centro de ícone e texto dentro do controle. |
| `icone-slot-x`, `icone-slot-y` | Ícone dentro de uma caixa flex ou grid centralizada. |
| `componente-linha-y` | Componente fora do eixo de uma linha flex centralizada. |
| `ritmo-gap` | Espaço entre irmãos repetidos, contra o espaço da maioria. |
| `borda-inicial` | Onde o conteúdo começa em irmãos empilhados, fora dos contêineres de linhas. |
| `linha-texto`, `coluna-icones`, `linha-rotulo`, `linha-caixa`, `linha-final` | Bordas compartilhadas dentro de barra lateral, navegação, menu, lista e diálogo. Veja [Linhas do contêiner](#linhas-do-contêiner). |
| `dimensao-irmaos` | Altura de controles irmãos na mesma linha. |
| `raio-concentrico` | Raio interno contra o raio do contêiner menos o recuo, quando o filho está na zona da curva. |
| `rotulo-campo` | Rótulo acima do campo: o espaço até o próprio campo contra o espaço até o grupo do campo anterior, com o texto de ajuda dele. Acusa quando o primeiro não é menor. |
| `respiro-botao` | Lateral contra topo em botão que pinta a própria caixa. Acusa quando a lateral não é maior; a proporção exata é do produto. |
| `texto-cortado` | Texto escondido por `overflow` sem reticências nem `line-clamp`. |
| `contraste-texto` | Razão WCAG 2 entre texto e fundo; 4.5:1, ou 3:1 para texto grande. Uma ocorrência por par de cores. |
| `alvo-minimo` | Alvo de clique menor que 24×24 px e colado a outro alvo (WCAG 2.2, 2.5.8, com a exceção de espaçamento). Links em linha e alvos ampliados por pseudo-elemento ficam de fora. |
| `controle-sem-nome` | Controle sem texto, sem `aria-label`, `aria-labelledby` ou `title`, e sem descendente ou conteúdo de slot que o nomeie. |
| `esquema-nativo` | Tema escuro sem `color-scheme: dark` em `html`. |
| `quase-igual-altura`, `quase-igual-raio` | Altura de controle ou raio a 1–2 px de um valor que a tela usa pelo menos quatro vezes mais. Diferença pequena costuma ser acidente. |
| `estouro-horizontal` | Elemento que passa da largura da página e cria rolagem horizontal. |
| `texto-pequeno` | Texto abaixo de 12 px. Uma ocorrência por tamanho. |
| `imagem-quebrada`, `imagem-distorcida`, `imagem-sem-alt` | Imagem que não carregou, esticada fora da proporção original ou sem o atributo `alt`. |
| `campo-sem-rotulo` | Campo sem `label` associado, `aria-label`, `aria-labelledby`, `title` ou `placeholder`. |
| `clicavel-sem-papel` | Elemento clicável sem papel de botão ou link. |
| `hierarquia-titulos` | Título que pula níveis em relação ao anterior. |
| `zoom-bloqueado` | Meta viewport com `user-scalable=no` ou `maximum-scale` abaixo de 2. |
| `padrao-width`, `padrao-height` | Dimensão declarada em `cohorts`. |
| `coluna-titulos`, `centro-toolbar`, `altura-toolbar`, `coluna-acoes`, `sombra-prompt` | Regiões declaradas em `selectors` e `requirements`. |

Irmãos são comparados quando o contêiner tem ao menos três filhos visíveis da mesma tag, em uma única linha ou coluna; `div` e `span` também precisam ter as mesmas classes. Só há referência quando a maioria concorda.

`rotulo-campo` depende de um `label` associado e mede a partir do texto, até a caixa pintada em volta do campo quando ela existe. Título, divisória ou card entre os dois campos já separam os grupos e encerram a comparação. `respiro-botao` considera só a lateral que termina em texto, porque ao lado de um ícone é comum usar menos espaço, e ignora botões só com ícone ou número, abas e itens de menu, botões sem caixa pintada, texto em mais de uma linha e conteúdo distribuído pela largura.

### Linhas do contêiner

Em `aside`, `nav`, `menu`, `dialog`, nos papéis `navigation`, `menu`, `listbox`, `tree`, `dialog` e `alertdialog`, e no sidebar do shadcn/ui (`[data-sidebar="sidebar"]`), o runtime mede o desenho e não a caixa: o começo do texto, o retângulo do ícone e, para controles que pintam uma forma (fundo, borda nos quatro lados ou sombra), a própria caixa. Agrupa o que está na mesma altura em linhas visuais e compara as bordas entre elas, sem exigir tags ou classes iguais. As distâncias são contadas a partir da borda interna do contêiner, sem a barra de rolagem; em `direction: rtl` a régua espelha.

- `linha-texto`: o primeiro texto da linha fora da linha de texto do contêiner. O texto sem ícone pode estar na linha dos rótulos, como o filho sem ícone de um item aninhado.
- `coluna-icones`: o ícone não começa em uma linha de texto nem tem o centro na coluna dos ícones. Ícones de larguras diferentes centrados na mesma coluna estão certos.
- `linha-rotulo`: o rótulo depois do ícone fora da linha dos rótulos.
- `linha-caixa`: nem a caixa nem o conteúdo dela estão em uma linha. São aceitas a caixa encostada no canto com o conteúdo na linha do texto, a caixa sobre uma linha e o avatar centrado na coluna dos ícones. O fundo de um item ativo segue o conteúdo e não define a linha das caixas.
- `linha-final`: o item separado no fim da linha (contador, atalho, ação) fora da coluna final, pela borda ou pelo centro. Sem coluna final repetida, vale o mesmo recuo do início.

Uma posição usada por duas ou mais linhas visuais é uma linha do contêiner. Um desvio é acusado quando fica a até 8 px de uma linha mais usada; mais longe que isso, o recuo costuma ser hierarquia intencional. Itens de lista em profundidades diferentes (`li`, `details`, `treeitem`) são níveis próprios, mesmo a poucos pixels do pai. Linhas ancoradas no fim, como um rodapé de ações, e conteúdo centralizado ficam fora da coluna inicial. Um menu ou popover flutuante dentro do contêiner tem as próprias linhas.

`audit().lines` traz, para cada contêiner com três ou mais linhas visuais, `selector`, `name`, `rtl`, `rows` e as posições em px: `text` (a linha de texto mais externa), `starts`, `labels`, `iconCentres`, `boxes`, `ends` e `endCentres`. `report()` resume as mesmas linhas. Ao corrigir, mova o item que está fora, não a maioria, e ajuste o padding do contêiner ou uma variável compartilhada; uma margem em um item só falha no próximo item adicionado.

As regras seguem o exercício de linhas de guia do [gridlines](https://github.com/pritamux/gridlines), de Pritam Paul (MIT).

`report()` agrupa os achados por regra: uma linha com o primeiro alvo, a contagem e mais três seletores. A lista completa fica em `audit().findings`.

## Contexto

`context()` devolve:

- `technologies`: `{ name, category, version, evidence }`. Só entra o que deixou evidência no DOM, nas globais ou nos tokens.
- `theme`: `appearance` (medida no fundo da página), `colorScheme`, `metaColorScheme`, `prefersColorScheme`, `usesLightDark`, `themes`, `local`, `active` e `storage`.
  - Cada tema traz `name`, `selector`, `mechanism` (`classe`, `atributo` ou `media query`), `target`, `active`, `tokens` e `values` (os valores declarados naquele tema).
  - `local` lista escopos com nome de tema aplicados só a um elemento interno.
  - `storage` lista chaves de `localStorage` com nome de tema e valor curto.
- `tokens`: `total`, `colors`, `radius`, `spacing`, `typography`, `shadow`, `motion`, `other`, `omitted` e `stylesheets` (`read`, `blocked`). Cada cor traz `name`, `value`, `hex` no tema ativo, `format` quando o token guarda só canais, `themed` (muda por tema) e `used` (aparece na tela). As usadas e as que mudam por tema vêm primeiro.
- `palette`: cores em uso com contagem por papel (`text`, `background`, `border`) e os `tokens` de mesmo valor. Lista vazia em `tokens` indica cor escrita à mão.
- `typography` e `radii`: famílias, tamanhos, pesos e raios em uso, por frequência.
- `spacing` e `controlHeights`: paddings e gaps em uso e alturas dos controles, por frequência. É a escala real da tela: um valor novo deveria sair dela.
- `components`: nomes vindos de React, Vue, Svelte, `data-slot`, `data-component` e elementos customizados, com contagem, origem e um seletor de exemplo.
- `platform`: padrões feitos à mão que a plataforma web já oferece, com `pattern`, `count` e `query`. Cada `query` serve para `npx modern-web-guidance@latest search "<query>"`. Hoje cobre diálogo sem `<dialog>`, menu, lista ou dica flutuante sem a Popover API e tema alternado sem `color-scheme` nem `light-dark()`.
- `focus`: o estado do modo foco, como em `audit()`.

Um tema é reconhecido quando um seletor simples com nome de tema (`.dark`, `[data-theme="..."]`) redefine cores da raiz. Temas com nomes fora desse padrão não aparecem; confirme no código. O runtime só lê: para ver outro tema, use o controle do produto ou, em um mock, aplique o seletor informado em `target` e restaure depois.

## Painel

O painel e as guias ficam em shadow roots, fora do `body` e na top layer, então o CSS da página não os altera e eles aparecem acima de diálogos modais. Arraste pelo cabeçalho; duplo clique devolve o posicionamento automático, que fica no canto que menos cobre controles e só troca de canto quando o ganho é claro. Com o foco na alça, as setas movem 16 px e `Shift` com setas move 64 px. A altura do painel é fixa, para que o cabeçalho e as abas não mudem de lugar sob o ponteiro.

Cliques e arrastes sobre o painel são tratados antes da aplicação e não chegam a ela. Assim, usar o painel não fecha o menu ou o modal em inspeção, e ele continua utilizável quando um `<dialog>` modal nativo torna inerte o resto da página. Uma barra aparece quando há um diálogo em foco, com o botão para ver tudo.

- **Inspeção**: hierarquia, tamanho, posição, cores com o token correspondente, fonte, contraste, raio, padding e seletor do componente sob o ponteiro.
- **Achados**: clique em um item para fixar o alvo; clique de novo para soltar.
- **Contexto**: tecnologias, tema, tokens de cor, cores sem token, tipografia e componentes.

O botão de comparação só aparece quando um estilo de mock é fornecido. Para capturas limpas, use `togglePanel()` ou instale com `panel: false`.

## Adaptar ao produto

A identificação semântica funciona sem configuração. Adaptadores associam regiões e regras que só o produto conhece. Use seletores observados no DOM e callbacks de leitura.

```js
const style = document.getElementById('meu-mock');
installVisualInspector({
  mockStyle: style,
  selectors: {
    sidebar: 'aside',
    rows: '[data-row]',
    label: '[data-label]',
    composer: '[data-composer]',
    toolbar: '[data-toolbar]',
    components: '[data-row], [data-composer]',
    observe: 'main, aside'
  },
  describe(element) {
    if (element.matches('[data-row]')) return {type: 'Linha'};
    return null;
  },
  cohorts: [{
    name: 'Controles compactos',
    selector: '[data-toolbar] > button',
    height: 32 // Exemplo: obter o valor do padrão real do produto.
  }],
  onRemove() { style?.remove(); }
});
```

Opções adicionais, conforme necessidade:

- `panel: false`: instala sem o painel; a API e as guias continuam.
- `focus: false`: instala com o modo foco desligado.
- `rules`: desliga regras pelo nome, por exemplo `{ 'alvo-minimo': false }`.
- `nameAttributes`: atributos do produto que nomeiam controles, por exemplo `['data-tooltip']`. Entram no nome do componente e no seletor.
- `selectors.scope`: prefixo de seletor para localizar controles na região correta.
- `selectors.actions`, `selectors.headerActions`: ações que devem compartilhar um eixo horizontal.
- `selectors.rail`: navegação lateral cuja linha central deve ser desenhada.
- `selectors.lines`: contêineres sem semântica cujas linhas devem ser comparadas, por exemplo `'[data-panel]'`. `selectors.sidebar` também entra.
- `selectors.icons`: hosts de ícones adicionais aos elementos `svg` e `img`.
- `labelForRow(row)`: resolve o elemento de texto quando um seletor não basta.
- `toolbarRoot(composer)`: resolve o contêiner real da barra, preservando os botões condicionais que ela contém.
- `requirements.noComposerShadow`: requisito explícito para remover uma sombra. Não é regra geral de design.
- `tolerancePx`: tolerância geométrica em pixels CSS; padrão de 1 px.
- `cohorts`: seletores e dimensões esperadas, com `width` e/ou `height`, quando há um contrato visual confirmado.

Não use coortes para forçar tamanhos iguais em controles com papéis diferentes. Botão principal, avatar, ícone de navegação e marcador de expansão podem ter escalas próprias.

## Interpretação

O runtime considera visibilidade, clipping, semântica, texto renderizado e ícones, inclusive dentro de shadow roots abertos e de conteúdo distribuído por `<slot>`. Elementos posicionados escapam do `overflow` como no navegador: `fixed` de todos os ancestrais, `absolute` dos ancestrais estáticos; o `overflow` de `html` e `body` vale para a viewport. As leituras de geometria são compartilhadas somente dentro de cada snapshot. Só a área visível é auditada: role a página e repita para cobrir o restante.

O inspetor mede o próprio custo. Em páginas pesadas ou que mudam a todo instante, o próximo desenho espera na proporção do custo do anterior, até 600 ms; mover o ponteiro só redesenha a seleção. Por isso as guias podem estar um instante atrasadas: chame `refresh()` antes de uma captura.

`report()` avisa quando há frames de mesma origem sem inspeção e quando um canvas de aplicação ocupa a maior parte da tela.

Um candidato de centro texto/ícone merece comparação visual. Uma letra com descendente não tem a mesma massa visual de um símbolo simétrico. A caixa de layout, o desenho visível e a baseline respondem perguntas diferentes; não corrija uma delas cegamente para zerar outra.

O relatório não decide a intenção do designer nem comprova conformidade completa de acessibilidade. Inspecione a tela final e registre os estados efetivamente cobertos.
