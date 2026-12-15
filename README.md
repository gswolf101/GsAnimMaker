# GsAnimMaker

Editor de animações estilo Minecraft que roda no navegador: https://gswolf101.github.io/GsAnimMaker/

Usa o mesmo motor 3D do [GsThumbMaker](https://gswolf101.github.io/GsThumbMaker/): jogadores com skin pelo nick, mobs, blocos, itens, texto, céus e efeitos de luz. A diferença é a **linha do tempo**.

## Como animar

1. Arraste o cursor vermelho da linha do tempo até um momento.
2. Mexa em alguém: mover, girar, pose, tamanho. Com **● Gravar** ligado, isso vira um quadro-chave (◆) sozinho.
3. Aperte **▶** (ou Espaço) para ver.

Também tem **animações prontas** na aba **Animar**. Elas começam no ponto do cursor:

- **Jogador e mobs:** andar, correr, pular, acenar, atacar, dançar, comemorar, olhar em volta, apontar e cair.
- **Blocos e itens 3D:** girar, aparecer, sumir, quicar, flutuar, tremer e crescer.
- **Texto e imagens:** aparecer, sumir, pulsar, tremer, entrar pelos lados, cair de cima, girar e aparecer aos poucos.
- **Câmera:** aproximar, afastar, girar em volta, volta completa, subir e tremor. Precisa ligar **🎥 Animar câmera**.

Para editar os quadros-chave (◆):
- arraste para mudar o tempo;
- clique para escolher a curva (suave, linear, com elástico, sem transição…);
- Del apaga;
- duplo clique numa linha marca um quadro novo.

## Exportar

**🎬 Exportar vídeo** tem três formatos:

- **MP4** (H.264): para celular, CapCut, YouTube e TikTok.
- **WebM** (VP9).
- **GIF**: 320, 480 ou 640 px, com 10, 15 ou 20 quadros por segundo.

O vídeo é montado quadro a quadro no próprio navegador, com WebCodecs. Nada é enviado para fora. Para MP4 e WebM, use o Chrome ou o Edge atualizados.

Um projeto do GsThumbMaker (`.thumb.json`) também abre aqui e vira o começo de uma animação.

## Atalhos

| Tecla | Ação |
| --- | --- |
| Espaço | tocar / pausar |
| K | marcar quadro-chave do selecionado |
| , e . | quadro anterior / próximo |
| Home / End | início / fim |
| W A S D | andar com a câmera (E sobe, Q desce) |
| G / R | mover / girar o selecionado |
| P | editar pose |
| I / L | painel de ajustes / camadas |
| Ctrl+Z / Ctrl+Y | desfazer / refazer |
| Del | apagar (o quadro-chave selecionado, ou a camada) |

## Texturas

As texturas do Minecraft são baixadas no navegador na primeira visita, de um espelho público dos assets do jogo, e ficam guardadas nele. Também dá para abrir o `.jar` do seu Minecraft. Nenhuma textura da Mojang fica neste repositório.

Projeto independente, sem ligação com a Mojang ou a Microsoft.
