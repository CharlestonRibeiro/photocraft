<h1 align="center">PhotoCraft</h1>

<p align="center">
  <b>Edição de imagens: uma reimplementação clean-room e de código aberto do Adobe Photoshop, refeita em Rust puro.</b><br>
  Camadas, máscaras, camadas de ajuste, estilos de camada, texto, vetores, pincéis e arquivos PSD de verdade,<br>
  em um app nativo escrito inteiramente em Rust. Código aberto, offline e seu.
</p>

<p align="center">
  <img alt="100% Rust" src="https://img.shields.io/badge/100%25-Rust-b7410e?style=flat-square&logo=rust">
  <img alt="macOS · Windows · Linux · FreeBSD · Web" src="https://img.shields.io/badge/macOS%20%C2%B7%20Windows%20%C2%B7%20Linux%20%C2%B7%20FreeBSD%20%C2%B7%20Web-native-2f7bf5?style=flat-square">
  <img alt="Licença: MIT OU Apache-2.0" src="https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-3a3a3a?style=flat-square">
  <img alt="Status: alpha inicial" src="https://img.shields.io/badge/status-early%20alpha-d69e2e?style=flat-square">
</p>

> [!NOTE]
> **Cópia privada** de [storytold/photocraft](https://github.com/storytold/photocraft), com o README traduzido para o português. O projeto original é mantido pela equipe ArtCraft.

<p align="center">
  <a href="https://getartcraft.com/apps/photocraft"><b>PhotoCraft no getartcraft.com</b></a> ·
  <a href="https://getartcraft.com/">ArtCraft</a> ·
  <a href="https://getartcraft.com/apps">Todos os Crafting Apps</a>
</p>

<br>

<p align="center">
  <img src="docs/images/photocraft-demo.jpg" alt="PhotoCraft editando A Grande Onda de Hokusai: um cartão de legenda com sombra projetada, camadas de texto de Título e Crédito, camadas de ajuste Vibração e Curvas, e o editor de Curvas sobre o histograma da imagem" width="100%">
  <br>
  <sub>Um cartão de legenda com sombra projetada, texto editável e camadas de ajuste Vibração e Curvas, com o editor de Curvas aberto.<br>
  <i>A Grande Onda de Kanagawa</i>, Katsushika Hokusai, c. 1831</sub>
</p>

> [!NOTE]
> **A ArtCraft é uma comunidade de artistas de todos os tipos.** Digital, generativa, música,
> games &mdash; se você cria coisas, você é um de nós. **[Venha dar um oi no Discord](https://discord.gg/artcraft).**

<p align="center">
  <a href="#recursos">Recursos</a> ·
  <a href="#tudo-o-que-vem-na-caixa">Tudo o que vem na caixa</a> ·
  <a href="#psd-sem-concessões">PSD</a> ·
  <a href="#feito-para-agentes">Agentes</a> ·
  <a href="#por-dentro">Por dentro</a> ·
  <a href="#primeiros-passos">Primeiros passos</a> ·
  <a href="#downloads">Downloads</a> ·
  <a href="#os-crafting-apps">Crafting Apps</a> ·
  <a href="https://discord.gg/artcraft">Discord</a>
</p>

<br>

<table>
  <tr>
    <td width="25%" valign="top">
      <h3>🎛️ Familiar por design</h3>
      Menus, atalhos, painéis e ferramentas estão onde suas mãos esperam, de ⌘J a ⇧⌘D. Se você conhece o Photoshop, já conhece o PhotoCraft.
    </td>
    <td width="25%" valign="top">
      <h3>⚡ Nativo e rápido</h3>
      Um compositor em GPU sobre wgpu (Metal, Vulkan, DX12, WebGPU), blocos copy-on-write e filtros multithread. Sem Electron, sem web view, sem espera.
    </td>
    <td width="25%" valign="top">
      <h3>🗂️ Arquivos PSD de verdade</h3>
      Abra, edite e salve documentos do Photoshop com camadas. Ao salvar de novo, a renderização se mantém em 307 dos 309 arquivos de teste do psd-tools.
    </td>
    <td width="25%" valign="top">
      <h3>🤖 Pronto para agentes</h3>
      Toda ação é um comando, então você pode controlar o mesmo motor pela interface, pela CLI, por um canal de controle JSON ou por um servidor MCP.
    </td>
  </tr>
</table>

<br>

## Recursos

Todas as capturas de tela aqui são do app real trabalhando sobre obras de domínio público, renderizadas fora da tela pelo canal de controle.

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/photocraft-adjustments.jpg" alt="Impressão, Sol Nascente de Monet com camadas de ajuste Níveis e Vibração; o editor de Níveis e o painel Histograma com média, desvio padrão e mediana abertos à direita" width="100%">
      <br>
      <sub>Camadas de ajuste Níveis e Vibração, com o painel Histograma ao vivo.<br><i>Impressão, Sol Nascente</i>, Claude Monet, 1872</sub>
      <h3>Edite sem arrependimento</h3>
      As camadas de ajuste mantêm toda edição viva. Empilhe Níveis, Curvas, Vibração, Matiz/Saturação e mais uma dúzia, aplique máscara a uma área, reordene ou desligue, e seus pixels originais nunca mudam.
      <br><br>
      <b>16 camadas de ajuste</b> que também podem ser aplicadas direto nos pixels, incluindo Curvas com edição por canal, Níveis com histograma ao vivo, Preto e Branco, Misturador de Canais, Mapa de Gradiente, Filtro de Foto, Cor Seletiva e Pesquisa de Cores (.cube, .3dl, .look). Além de Sombras/Realces, Substituir Cor, Corresponder Cor, Tonalização HDR, Dessaturar e Equalizar.
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/photocraft-layer-styles.jpg" alt="A caixa Estilo de Camada editando um Brilho Externo na camada de texto EARTHRISE, com Traçado também ativado, sobre a fotografia Earthrise da Apollo 8" width="100%">
      <br>
      <sub>Brilho Externo e Traçado em uma camada de texto editável, na caixa Estilo de Camada.<br><i>Earthrise</i>, William Anders / NASA, 1968</sub>
      <h3>Estilos que valorizam a imagem</h3>
      Sombra Projetada, Sombra Interna, Brilho Externo e Interno, Chanfro e Entalhe, Cetim, Traçado e Sobreposição de Cor, Gradiente e Padrão, ao vivo em qualquer camada, inclusive texto. Os padrões vêm de uma biblioteca (nativos, Editar › Definir Padrão, importação/exportação <code>.pat</code>) e de blocos <code>Patt</code> do PSD.
      <br><br>
      Copie e cole estilos entre camadas, oculte todos os efeitos de uma vez e abra estilos direto dos seus PSDs, renderizados igual ao Photoshop.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/photocraft-masks.jpg" alt="Moça com Brinco de Pérola de Vermeer: uma seleção elíptica em volta do rosto e uma camada de Matiz/Saturação com máscara elíptica que deixa tudo fora do rosto em cinza" width="100%">
      <br>
      <sub>Uma seleção elíptica vira a máscara de uma camada de Matiz/Saturação, e só o rosto mantém a cor.<br><i>Moça com Brinco de Pérola</i>, Johannes Vermeer, c. 1665</sub>
      <h3>Seleções que entendem sua imagem</h3>
      Letreiros, laços e Varinha Mágica para precisão; Seleção Rápida, Seleção de Objeto e Selecionar Assunto quando você quer que o computador faça o contorno; Selecionar e Mascarar para refinar bordas finas como fios de cabelo.
      <br><br>
      Difundir, expandir, contrair, suavizar, aumentar, selecionar novamente. Transforme qualquer seleção em máscara de camada, demarcador vetorial ou forma. A seleção inteligente roda na sua máquina, sem nuvem e sem conta.
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/photocraft-type.jpg" alt="Entre a Sierra Nevada de Bierstadt com o título SIERRA NEVADA sendo editado na tela em Georgia, um crédito e uma legenda em parágrafo; os controles de Caractere e Parágrafo estão abertos" width="100%">
      <br>
      <sub>Um título editado no lugar, com crédito e um parágrafo de texto corrido.<br><i>Entre a Sierra Nevada, Califórnia</i>, Albert Bierstadt, 1868</sub>
      <h3>Tipografia caprichada</h3>
      Texto de ponto e de parágrafo, editado direto na tela, com controles completos de Caractere e Parágrafo: fonte, peso, tamanho, entrelinha, espaçamento, alinhamento e cor. O <a href="docs/color-picker.md">Seletor de Cores de Texto completo</a> também permite amostrar a tela com uma lupa de pixels.
      <br><br>
      As camadas de texto continuam editáveis, aceitam estilos de camada e vão e voltam pelo PSD sem perdas.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/photocraft-vector.jpg" alt="Um selo de lótus feito de camadas de forma (Lótus, Água, Sol, Selo e Anel Pontilhado) sobre Ninfeias de Monet, com os pontos de ancoragem do demarcador do lótus selecionados" width="100%">
      <br>
      <sub>Um selo feito de camadas de forma: um lótus com preenchimento em gradiente, uma estrela e um anel pontilhado.<br><i>Ninfeias</i>, Claude Monet, 1906</sub>
      <h3>Vetores perfeitos no pixel</h3>
      Ferramentas Retângulo, Elipse, Triângulo, Polígono, Linha, Caneta, Caneta de Forma Livre e Caneta de Curvatura, com camadas de forma independentes de resolução, preenchimentos em gradiente e traçados tracejados e alinhados.
      <br><br>
      Combine formas (unir, subtrair, interseccionar, excluir), guarde demarcadores no painel Demarcadores, use-os como máscaras vetoriais ou aplique traçado e preenchimento. 116 de 116 camadas de forma do nosso corpus de PSDs batem com os pixels do Photoshop.
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/photocraft-filters.jpg" alt="A caixa do filtro Torcer a 320 graus, com prévia ao vivo dentro de uma seleção elíptica sobre A Noite Estrelada de Van Gogh" width="100%">
      <br>
      <sub>O filtro Torcer mostra a prévia ao vivo na tela, só dentro da seleção.<br><i>A Noite Estrelada</i>, Vincent van Gogh, 1889</sub>
      <h3>Veja antes de confirmar</h3>
      Toda caixa de filtro mostra a prévia ao vivo na tela, através da sua seleção. Desfoques (Gaussiano, Caixa, Movimento, Radial, Superfície, Inteligente, Lente, Forma e a Galeria de Desfoque: Tilt-Shift, Íris, Campo, Giro, Demarcador), nitidez, Reduzir Ruído, distorções (Torcer, Onda, Ondulação, Deslocamento, Cisalhamento, Zigue-zague…), Pixelizar, Estilizar (Pintura a Óleo, Vento, Extrusão…), Acabamento (Nuvens, Fibras, Reflexo de Lente, Efeitos de Iluminação) e mais.
      <br><br>
      Aplique filtros em um objeto inteligente e eles continuam editáveis: altere, oculte, reordene ou aplique máscara a qualquer momento.
      <br><br>
      Desfoques de raio grande usam passadas de caixa com soma acumulada em todos os núcleos: um Gaussiano de raio 180 em 3,6 MP leva menos de um segundo.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/photocraft-transform.jpg" alt="Alças de Transformação Livre em volta de uma cópia girada de Os Tetons e o Rio Snake de Ansel Adams, com o painel Histórico listando Abrir, Duplicar Camada, Transformação Livre e outras etapas" width="100%">
      <br>
      <sub>Transformação Livre em uma foto girada, com cada etapa listada no Histórico.<br><i>Os Tetons e o Rio Snake</i>, Ansel Adams, 1942</sub>
      <h3>Dê a forma que quiser</h3>
      Transformação Livre com escala, rotação, inclinação, distorção e perspectiva; rotações exatas de 90° e 180° e espelhamentos; Transformar Novamente. Camadas, texto, formas, máscaras e seleções se transformam juntos.
      <br><br>
      Histórico completo, Alternar Último Estado e o Pincel de Histórico permitem desfazer qualquer etapa, até uma pincelada de cada vez.
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/photocraft-export-light.jpg" alt="A caixa Exportar Como no tema claro sobre O Beijo de Klimt: JPG com qualidade 90, escala de 50 por cento, com prévia e tamanho estimado de cerca de 684K" width="100%">
      <br>
      <sub>Exportar Como no tema claro, com prévia e estimativa do tamanho do arquivo.<br><i>O Beijo</i>, Gustav Klimt, 1907–1908</sub>
      <h3>Envie para qualquer lugar</h3>
      Exportar Como com formato, qualidade, transparência e escala, além de prévia e estimativa instantânea do tamanho do arquivo. Exportação Rápida para PNG com um clique.
      <br><br>
      Escolha um tema Pro escuro, os temas Studio mais leves ou um visual Clássico.
    </td>
  </tr>
</table>

<br>

## Tudo o que vem na caixa

<table>
  <tr>
    <td width="33%" valign="top">
      <h4>🧰 67 ferramentas</h4>
      Mover · Prancheta · Letreiro Retangular e Elíptico · Letreiro de Linha Única · Letreiro de Coluna Única · Laço · Laço Poligonal · Laço Magnético · Seleção de Objeto · Seleção Rápida · Varinha Mágica · Corte · Corte de Perspectiva · Fatia · Seleção de Fatia · Quadro · Conta-gotas · Amostrador de Cores · Régua · Nota · Contagem · Remover · Pincel de Recuperação para Manchas · Pincel de Recuperação · Correção · Mover Sensível a Conteúdo · Olhos Vermelhos · Pincel · Lápis · Pincel Misturador · Substituição de Cor · Carimbo · Carimbo de Padrão · Pincel de Histórico · Borracha · Borracha de Plano de Fundo · Borracha Mágica · Gradiente · Lata de Tinta · Desfoque · Nitidez · Borrar · Subexposição · Superexposição · Esponja · Caneta · Caneta de Forma Livre · Caneta de Curvatura · Adicionar Ponto de Ancoragem · Excluir Ponto de Ancoragem · Converter Ponto · Texto Horizontal e Vertical · Máscara de Texto Horizontal e Vertical · Seleção de Demarcador · Seleção Direta · Retângulo · Elipse · Triângulo · Polígono · Linha · Forma Personalizada · Mão · Girar Visualização · Zoom
    </td>
    <td width="33%" valign="top">
      <h4>🖌️ Um motor de pincel de verdade</h4>
      Dinâmica de Forma, Dispersão, Textura, Pincel Duplo, Dinâmica de Cor, Transferência, Pose do Pincel, Bordas Molhadas, Acúmulo e Suavização (incluindo Pulled String), controlados por pressão, inclinação, rotação e direção da caneta. Predefinições de pincel, Definir Pincel a partir da Seleção e pinceladas determinísticas que podem ser reproduzidas.
    </td>
    <td width="33%" valign="top">
      <h4>🗃️ Camadas do jeito certo</h4>
      Grupos, máscaras de recorte, máscaras de pixel e vetoriais, camadas de preenchimento (sólido, gradiente e padrão), camadas de ajuste, objetos inteligentes vivos com filtros inteligentes e transformações e deformações sem perda, seleção de várias camadas com alinhar, distribuir e vincular, canais alfa e Máscara Rápida, 27 modos de mesclagem do Photoshop mais seis variantes do Paint.NET, opacidade e preenchimento, bloqueios, etiquetas de cor, filtro por tipo de camada, mesclar, achatar, rasterizar, Camada via Cópia/Recorte, Colar Dentro.
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <h4>🎨 Qualquer cor, qualquer profundidade</h4>
      Documentos RGB, Tons de Cinza, CMYK e Lab com 8, 16 e 32 bits por canal. Profundidade de bits e modelo de cor são dados em tempo de execução, então toda ferramenta funciona em qualquer profundidade.
      <br><br>
      Gerenciamento de cores ICC de verdade em Rust puro: perfis incorporados, Atribuir e Converter em Perfil com os quatro métodos de renderização e compensação de ponto preto, prova de cores na tela (⌘Y) e Aviso de Gama (⇧⌘Y) na GPU.
    </td>
    <td width="33%" valign="top">
      <h4>🗂️ Formatos</h4>
      PSD e PSB, TIFF com camadas (os dados de camada do Photoshop dentro do TIFF, lidos e gravados em qualquer ordem de bytes), <a href="docs/pdn.md">Paint.NET PDN3 (leitura, com camadas editáveis e os 14 modos de mesclagem)</a>, <a href="docs/ora.md">OpenRaster (leitura e gravação, com camadas, grupos e modos de mesclagem, para Krita, MyPaint e GIMP)</a>, <a href="docs/kra.md">Krita .kra (leitura, com camadas de pintura, grupos, modos de mesclagem e máscaras de transparência)</a>, SVG (abre como camadas de forma, insere como Objeto Inteligente vetorial), além de PNG, JPEG, TIFF, WebP (com e sem perdas), GIF, BMP, TGA, ICO, QOI, PNM, OpenEXR, Radiance HDR e FITS (imagens astronômicas: 8/16 bits e float de 32 bits, cinza ou RGB, cabeçalho preservado) achatados, e o formato nativo <code>.pcraft</code>. Os formatos achatados mantêm as profundidades que suportam: PNG mantém amostras de 8/16 bits, TIFF mantém 8/16 bits e float de 32 bits, e OpenEXR mantém amostras half/float; JPEG, WebP e os demais formatos de 8 bits reduzem amostras de maior profundidade com um aviso na exportação. Veja a <a href="crates/codecs/README.md#capability-matrix-default-build">matriz de recursos dos codecs</a> para cada formato. Fotos HEIC do iPhone e do Mac são somente leitura (incluído nas builds oficiais; opcional <code>--features heif</code> em builds a partir do código). AVIF é somente gravação com o recurso opcional de build <code>avif</code>; decodificação de AVIF e JPEG XL não estão disponíveis. Documentos do Affinity (<code>.af</code>, <code>.afdesign</code>, <code>.afphoto</code>, <code>.afpub</code>) abrem nativamente, somente leitura, com pranchetas, camadas, vetores, texto, imagens e máscaras; efeitos, ajustes e outras partes não suportadas aparecem em um aviso, e não há exportação para Affinity.
    </td>
    <td width="33%" valign="top">
      <h4>🪄 O essencial do dia a dia</h4>
      Tom, Contraste e Cor Automáticos · Equalizar · Tamanho da Imagem e da Tela · Cortar e Aparar · Revelar Tudo · Editar › Preencher e Traçado · Copiar Mesclado · Colar no Lugar · guias, réguas, grade e ajuste · gravação e reprodução de Ações · paleta de comandos (⌘F).
    </td>
  </tr>
</table>

<br>

## PSD sem concessões

O suporte a PSD do PhotoCraft é um crate independente, escrito a partir da especificação pública da Adobe e testado com um corpus de arquivos reais.

- **Ida e volta fiel:** abrir e salvar de novo um documento mantém a mesma renderização em 307 dos 309 arquivos do conjunto de testes do psd-tools e em 169 de 170 do nosso conjunto misto ag-psd/psd-tools (`crates/io/tests/corpus.rs`; baixe o conjunto psd-tools com `cargo xtask corpus --psd-tools`), e tudo o que ainda não modelamos (blocos brutos, descritores, extras) é preservado em vez de descartado. Um arquivo salvo de novo não é idêntico byte a byte ao original: o PhotoCraft reescreve os recursos de imagem, os registros de camada e a imagem composta. Só o crate independente `photocraft-psd`, lendo e gravando um arquivo sem o modelo de documento, reproduz byte a byte todos os arquivos do corpus que consegue ler (`crates/psd/tests/corpus.rs`).
- **Pixels que batem:** um oráculo de composição compara nossa renderização com a imagem mesclada do próprio Photoshop, cobrindo interpolação de gradiente (Clássica, Perceptual e Linear), efeitos de camada, traçados de forma, recorte e opacidade de preenchimento.
- **Documentos grandes:** PSB, arquivos de 16 e 32 bits e documentos CMYK e Lab abrem nativamente.

## Feito para agentes

Todo item de menu, ferramenta e caixa de diálogo executa um comando de um único registro com mais de 500 comandos. A interface, a CLI, o canal de controle JSON e o servidor MCP chamam os mesmos comandos, então tudo o que você pode clicar, um script ou um agente de IA também pode fazer.

```sh
# Sem interface: abrir, editar, salvar
photocraft-cli run wave.psd \
  --cmd filter.sharpen.smartSharpen     --params '{"amount":80}' \
  --cmd layer.newAdjustmentLayer.curves --params '{"points":[[0,0],[64,48],[192,212],[255,255]]}' \
  --out wave-final.png

# Aplicar uma lista de ações a uma pasta de imagens
photocraft-cli batch --actions grade.json --in ./raw --out ./graded

# Todo subcomando explica a si mesmo
photocraft-cli batch --help

# Deixar um agente controlar via MCP (sem interface, ou ligado ao app em execução)
photocraft-cli mcp
```

O app desktop também oferece um canal de controle autenticado, só em loopback (`photocraft --control`), para inspecionar o estado da interface, usar ferramentas com eventos de ponteiro e tirar capturas de tela fora da tela. Todas as imagens deste README foram renderizadas assim. Veja [`docs/control-protocol.md`](docs/control-protocol.md).

## Por dentro

- **Motor em primeiro lugar:** um modelo de documento feito só de dados e um motor de comandos, com uma interface egui fina por cima. A separação em camadas é garantida na compilação em 24 crates.
- **Dois compositores:** um compositor em CPU serve de oráculo de referência, e um compositor wgpu coloca a tela na GPU. Um é testado contra o outro.
- **Blocos copy-on-write:** blocos esparsos de 256² deixam o desfazer barato e telas enormes leves, e os mapas de efeito ficam em cache por estado da camada.
- **Roda no navegador:** todo o motor e a interface compilam para WebAssembly.
- **Clean-room:** implementado só a partir de especificações públicas e comportamento observado. Nenhum código, shader ou recurso proprietário.
- **Testado:** mais de 1.700 testes, incluindo ida e volta de PSD, geradores sintéticos, oráculos de compositor e verificações em várias profundidades.

## Primeiros passos

```sh
git clone https://github.com/storytold/photocraft
cd photocraft
cargo run --release -p photocraft -- image.psd   # o app desktop
cargo test --workspace                           # a suíte de testes
```

As fontes japonesas da interface e da ferramenta Texto vêm do [craft-fonts](https://github.com/storytold/craft-fonts), uma entrada opcional de build (as builds desktop de release sempre incluem). Sem ele, o PhotoCraft usa as fontes CJK do seu sistema:

```sh
git clone https://github.com/storytold/craft-fonts ../craft-fonts
CRAFT_FONTS_DIR="$PWD/../craft-fonts" cargo run --release -p photocraft
```

Novos colaboradores e agentes de IA: comecem por [`AGENTS.md`](AGENTS.md) e depois [`docs/`](docs/).

Os instaladores para macOS, Windows, Linux, FreeBSD e web estão anexados a cada [release no GitHub](https://github.com/storytold/photocraft/releases). No Linux, você pode escolher AppImage, `.deb`, `.rpm`, tarball ou pacote Flatpak. O pacote precisa do runtime freedesktop do [Flathub](https://flathub.org/setup), que o `flatpak` oferece para instalar junto:

```sh
flatpak install --user photocraft-<version>-linux-x86_64.flatpak   # ou -linux-aarch64
flatpak run ai.storyteller.photocraft
```

O AppImage não precisa de instalação: na primeira execução, ele registra o ícone e a entrada de menu em `~/.local/share` para que a dock mostre o ícone do PhotoCraft no Wayland. Defina `PHOTOCRAFT_NO_DESKTOP_INTEGRATION=1` para pular isso, e veja [`docs/releasing.md`](docs/releasing.md) › Linux para desfazer.

Em uma sessão Wayland, arquivos arrastados para a janela ainda não abrem: o winit 0.30, a biblioteca de janelas por baixo do egui, não tem arrastar e soltar no Wayland (#386). Use Arquivo › Abrir, ou copie a imagem no gerenciador de arquivos e cole com Ctrl+V. Para arrastar e soltar, inicie o PhotoCraft no XWayland: `WAYLAND_DISPLAY= photocraft`, `WAYLAND_DISPLAY= ./photocraft-<version>-linux-x86_64.AppImage` ou `flatpak run --nosocket=wayland --socket=x11 ai.storyteller.photocraft`. No Wayland, o PhotoCraft mostra o comando para a sua instalação em um aviso até você dispensá-lo. Preferências › Desempenho › Servidor de exibição Linux = X11 faz o mesmo em toda inicialização. Com escala de tela fracionada (125%, 150%, 175%), uma janela XWayland é desenhada em resolução menor e ampliada pelo compositor, então a interface fica borrada; o Wayland nativo continua nítido (#1072).

No macOS, a ferramenta de linha de comando vem como `photocraft-cli-<version>-macos-universal.zip`. O binário é assinado com o mesmo Developer ID do app e notarizado pela Apple. Um binário avulso não carrega um ticket de notarização anexado como o DMG, então na primeira execução o macOS verifica a notarização online. Você mesmo pode confirmar:

```sh
ditto -x -k photocraft-cli-<version>-macos-universal.zip .
spctl --assess --type install -vv photocraft-cli-<version>-macos-universal/photocraft-cli
# ... accepted, source=Notarized Developer ID
```

No FreeBSD 14 (x86_64), a release tem um tarball organizado como `/usr/local`. Instale as bibliotecas de runtime e descompacte lá:

```sh
pkg install libxkbcommon wayland libX11 libXcursor libXrandr libXi libxcb mesa-libs vulkan-loader gtk3 fontconfig freetype2 alsa-lib
tar -xzf photocraft-<version>-freebsd-x86_64.tar.gz --strip-components 1 -C /usr/local
photocraft
```

Mantenedores: [`docs/releasing.md`](docs/releasing.md) explica como as releases são compiladas, assinadas e publicadas.

> [!IMPORTANT]
> **Status:** o PhotoCraft está em alpha inicial, e queremos ser francos sobre onde ele está: boa parte dos recursos do Photoshop existe de alguma forma, mas **ele ainda não substitui o Photoshop no trabalho profissional do dia a dia**. As maiores lacunas são recursos de IA/generativos, 15 ferramentas que faltam, profundidade em tipografia e fluxos profissionais, e compatibilidade com plug-ins. Todo item de menu do Photoshop está ligado a um comando ([`docs/parity-checklist.md`](docs/parity-checklist.md)), mas isso mede a ligação, não o comportamento. O quadro honesto, dimensão por dimensão, e os próximos passos estão no [roadmap](ROADMAP.md) e na [avaliação de paridade](docs/target-app-parity.md). Espere arestas, e por favor abra issues (inclua seu sistema operacional, tamanho do documento, número de camadas e uma captura de tela). Você também pode contar o que quebrou no [Discord](https://discord.gg/artcraft).

## Documentação

A documentação de desenvolvimento, arquitetura, automação, formatos e segurança é mantida no [livro de documentação do PhotoCraft](book/).

Para hospedar a versão de navegador com Docker, veja [Hospedagem web com Docker](packaging/web/README.md#docker).

## Segurança

Arquitetura de segurança, modelagem de ameaças, reforço dos parsers, fuzzing e comunicação de vulnerabilidades estão na [documentação de segurança](book/src/security/) e na [política de segurança](SECURITY.md) do repositório.

## Corpora de teste

O PhotoCraft é testado com arquivos reais: nossos próprios PSDs-oráculo criados no Photoshop em
[photocraft-corpus](https://github.com/storytold/photocraft-corpus), além dos conjuntos psd-tools, ag-psd e PngSuite, com versão fixada e
verificados por sha256. Baixe-os com `cargo xtask corpus --all` e rode os testes com
`cargo xtask test-corpus` (detalhes em [docs/development.md](docs/development.md#test-corpora)).

## Downloads

**Novo no PhotoCraft?** Baixe pela [página do PhotoCraft no getartcraft.com](https://getartcraft.com/apps/photocraft). É o jeito mais fácil de instalar.

**Quer uma build ou formato específico?** No GitHub, a [release mais recente](https://github.com/storytold/photocraft/releases/latest) tem todas as builds listadas abaixo, e [todas as releases](https://github.com/storytold/photocraft/releases) tem as versões anteriores e suas notas. `<ver>` nos nomes dos arquivos é o número da versão, e `SHA256SUMS.txt` lista um checksum para cada arquivo.

### Windows

| Build | Instalador | Portátil |
|---|---|---|
| x64 (Intel/AMD 64 bits) | `photocraft-<ver>-windows-x64.msi` | `photocraft-<ver>-windows-x64-portable.zip` |
| arm64 (Snapdragon e outros PCs ARM) | `photocraft-<ver>-windows-arm64.msi` | `photocraft-<ver>-windows-arm64-portable.zip` |
| x86 (32 bits) | `photocraft-<ver>-windows-x86.msi` | `photocraft-<ver>-windows-x86-portable.zip` |

Instaladores e executáveis têm assinatura de código.

### macOS

| Build | Arquivo | Observações |
|---|---|---|
| App, universal (Apple silicon + Intel) | `photocraft-<ver>-macos-universal.dmg` | Assinado e notarizado |
| Ferramenta de linha de comando, universal | `photocraft-cli-<ver>-macos-universal.zip` | Assinada e notarizada |

### Linux

| Formato | x86_64 | aarch64 (ARM64) | Observações |
|---|---|---|---|
| AppImage | `photocraft-<ver>-linux-x86_64.AppImage` | `photocraft-<ver>-linux-aarch64.AppImage` | Roda em qualquer lugar; atualiza-se com o [AppImageUpdate](https://github.com/AppImageCommunity/AppImageUpdate) (arquivos `.zsync`) |
| Flatpak | `photocraft-<ver>-linux-x86_64.flatpak` | `photocraft-<ver>-linux-aarch64.flatpak` | Em sandbox; `flatpak install --user <arquivo>` |
| Debian/Ubuntu | `photocraft-<ver>-linux-x86_64.deb` | `photocraft-<ver>-linux-aarch64.deb` | |
| Fedora/RHEL/openSUSE | `photocraft-<ver>-linux-x86_64.rpm` | `photocraft-<ver>-linux-aarch64.rpm` | |
| Tarball | `photocraft-<ver>-linux-x86_64.tar.gz` | `photocraft-<ver>-linux-aarch64.tar.gz` | Descompacte onde quiser |

RISC-V (riscv64): só `photocraft-<ver>-linux-riscv64.tar.gz`, compilado para Ubuntu 24.04 (precisa de glibc 2.39+).

### FreeBSD

| Build | Arquivo |
|---|---|
| x86_64 | `photocraft-<ver>-freebsd-x86_64.tar.gz` |

### Web (WebAssembly)

| Build | Arquivo | Observações |
|---|---|---|
| Site estático | `photocraft-web-<ver>.zip` | Roda em um navegador moderno; hospede em qualquer servidor estático |

## Os Crafting Apps

O PhotoCraft é um dos **Crafting Apps**: ferramentas criativas gratuitas e de código aberto da equipe
[ArtCraft](https://getartcraft.com/), cada uma escrita do zero em Rust e cada uma capaz de
funcionar sozinha.

| | App | Para que serve | Código | Saiba mais |
|:-:|---|---|---|---|
| <img src="https://raw.githubusercontent.com/storytold/photocraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.photocraft.png" alt="" width="32" height="32"> | **PhotoCraft** | **Edição de imagens: camadas, máscaras, texto e arquivos PSD de verdade · você está aqui** | [GitHub](https://github.com/storytold/photocraft) | [Site](https://getartcraft.com/apps/photocraft) |
| <img src="https://raw.githubusercontent.com/storytold/vectorcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.vectorcraft.png" alt="" width="32" height="32"> | **VectorCraft** | Ilustração vetorial | [GitHub](https://github.com/storytold/vectorcraft) | [Site](https://getartcraft.com/apps/vectorcraft) |
| <img src="https://raw.githubusercontent.com/storytold/filmcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.filmcraft.png" alt="" width="32" height="32"> | **FilmCraft** | Edição de vídeo, cor e som | [GitHub](https://github.com/storytold/filmcraft) | [Site](https://getartcraft.com/apps/filmcraft) |
| <img src="https://raw.githubusercontent.com/storytold/lightcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.lightcraft.png" alt="" width="32" height="32"> | **LightCraft** | Biblioteca de fotos e revelação de raw | [GitHub](https://github.com/storytold/lightcraft) | [Site](https://getartcraft.com/apps/lightcraft) |
| <img src="https://raw.githubusercontent.com/storytold/pdfcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.pdfcraft.png" alt="" width="32" height="32"> | **PdfCraft** | Leitura, organização e proteção de PDFs | [GitHub](https://github.com/storytold/pdfcraft) | [Site](https://getartcraft.com/apps/pdfcraft) |
| <img src="https://raw.githubusercontent.com/storytold/effectcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.effectcraft.png" alt="" width="32" height="32"> | **EffectCraft** | Motion graphics e efeitos visuais | [GitHub](https://github.com/storytold/effectcraft) | [Site](https://getartcraft.com/apps/effectcraft) |
| <img src="https://raw.githubusercontent.com/storytold/designcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.designcraft.png" alt="" width="32" height="32"> | **DesignCraft** | Diagramação e publicação | [GitHub](https://github.com/storytold/designcraft) | [Site](https://getartcraft.com/apps/designcraft) |

E o próprio [**ArtCraft**](https://getartcraft.com/), nosso estúdio de imagem e vídeo com IA para artistas que querem controle de verdade.

Os Crafting Apps seguem as mesmas convenções: clean-room e Rust puro, nativos no macOS, Windows e Linux, no navegador via WebAssembly e totalmente controláveis por agentes.

<br>

<p align="center">
  <a href="https://discord.gg/artcraft"><img alt="Entre na comunidade ArtCraft no Discord" src="https://img.shields.io/badge/Join%20us%20on%20Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" height="40"></a>
</p>

<h3 align="center">Venha criar com a gente</h3>

<p align="center">
  Nosso Discord é onde artistas de todo tipo se encontram: gente que pinta, fotografa, desenha, edita filmes,
  faz tipografia, e gente que ainda está descobrindo o que gosta de criar. Mostre o que você está fazendo,
  peça ajuda, conte o que está quebrado ou o que você gostaria que essas ferramentas fizessem.
  Qualquer que seja seu meio e há quanto tempo você está nisso, você é bem-vindo aqui.
</p>

<p align="center">
  <a href="https://discord.gg/artcraft"><b>discord.gg/artcraft</b></a> ·
  <a href="https://getartcraft.com/">getartcraft.com</a> ·
  <a href="https://getartcraft.com/apps">Os Crafting Apps</a> ·
  <a href="https://getartcraft.com/apps/photocraft">PhotoCraft</a>
</p>

---

## Licença e créditos

O PhotoCraft tem licença dupla [MIT](LICENSE-MIT) ou [Apache-2.0](LICENSE-APACHE), à sua escolha.
Copyright (c) 2026 ArtCraft Team e colaboradores do PhotoCraft. Os avisos obrigatórios estão em [NOTICE](NOTICE).

Fontes, ícones, imagens e outros recursos incluídos mantêm suas próprias licenças abertas; cada um está listado
com autor, fonte e licença em [ATTRIBUTION.md](ATTRIBUTION.md).

Todas as obras de arte mostradas são de domínio público (Wikimedia Commons, NASA, Arquivos Nacionais dos EUA); as fontes estão listadas em [`docs/images/SOURCES.md`](docs/images/SOURCES.md).

O nome, o logotipo e as marcas ArtCraft em [`docs/brand/`](docs/brand/) são marcas registradas da
ArtCraft Team e não estão cobertos por esta licença. Só podem ser usados sem modificação, e apenas como
parte deste repositório e do PhotoCraft, conforme [`docs/brand/LICENSE-brand.txt`](docs/brand/LICENSE-brand.txt).
Forks e versões modificadas devem removê-los.

<sub>Adobe, Photoshop, Illustrator, Premiere Pro, Lightroom, Acrobat, After Effects e InDesign são marcas comerciais ou registradas da Adobe Inc. nos Estados Unidos e/ou em outros países. O PhotoCraft é um projeto independente e de código aberto, sem afiliação, patrocínio ou endosso da Adobe Inc.; esses nomes são usados só para descrever os fluxos de trabalho com que ele é compatível.</sub>

<p align="center">
  <sub>Feito pela equipe e pela comunidade <a href="https://getartcraft.com/">ArtCraft</a>.</sub>
</p>

## Histórico de estrelas

[![Star History Chart](https://api.star-history.com/svg?repos=storytold/photocraft&type=Date&legend=top-left)](https://www.star-history.com/?repos=storytold%2Fphotocraft&type=date&legend=top-left)
