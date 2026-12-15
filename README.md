# GsAnimMaker

Editor de animações no estilo Minecraft que roda direto no navegador. Você monta a cena em 3D, anima com uma linha do tempo e exporta em **MP4, WebM ou GIF**.

**Usar online:** https://gswolf101.github.io/GsAnimMaker/

O GsAnimMaker usa o mesmo motor do [GsThumbMaker](https://github.com/gswolf101/GsThumbMaker), o editor de thumbs (https://gswolf101.github.io/GsThumbMaker/). Tudo o que existe lá existe aqui: jogadores com skin pelo nick, mobs, blocos, itens, texto, céus e efeitos de luz. A diferença é a **linha do tempo** e a exportação em vídeo.

---

## Sumário

- [Como abrir](#como-abrir)
- [Primeiros passos](#primeiros-passos)
- [A linha do tempo](#a-linha-do-tempo)
- [Animações prontas](#animações-prontas)
- [Animar a câmera](#animar-a-câmera)
- [Quadros-chave e curvas](#quadros-chave-e-curvas)
- [Exportar](#exportar)
- [Montar a cena](#montar-a-cena)
- [Salvar e abrir](#salvar-e-abrir)
- [No celular](#no-celular)
- [Atalhos](#atalhos)
- [Texturas e privacidade](#texturas-e-privacidade)
- [Para quem quer mexer no código](#para-quem-quer-mexer-no-código)

---

## Como abrir

Use o link acima. Para exportar em **MP4 ou WebM**, use o **Chrome ou o Edge atualizados**: o vídeo é montado pela API WebCodecs do navegador. O GIF funciona em qualquer navegador atual.

Também dá para baixar o repositório e abrir o `index.html` direto, sem servidor e sem instalação. Só precisa de internet na primeira vez, para o Three.js, as fontes e as texturas.

## Primeiros passos

O editor abre com uma **cena de exemplo** de 5 segundos: o jogador entra andando, vira para a câmera, acena e pula, e o texto "MINHA ANIMAÇÃO" pula na tela.

1. Aperte **▶** (ou Espaço) para ver.
2. Clique na régua da linha do tempo, ou arraste o cursor vermelho, para ir a qualquer momento.
3. Selecione o jogador no palco e abra a aba **Animar** (primeiro ícone da esquerda) para aplicar uma ação pronta.
4. Clique em **🎬 Exportar vídeo**.

**Novo** (no topo) limpa tudo. A cena de exemplo volta sempre que você começa um projeto novo.

## A linha do tempo

Ela fica embaixo do palco. Na barra de cima:

| Controle | O que faz |
| --- | --- |
| ⏮ ◀ ▶ ▶︎ | início, quadro anterior, tocar/pausar, próximo quadro |
| tempo | onde está o cursor (em segundos) |
| "de 5 s" | duração total da animação (até 120 s) |
| 24 / 30 / 60 fps | quadros por segundo do vídeo |
| **● Gravar** | ligado: mexer em algo grava um quadro-chave no tempo atual |
| **🎥 Animar câmera** | ligado: a câmera também anima (veja abaixo) |
| 🔁 | repetir ao tocar |
| **◆ Marcar** | grava um quadro-chave do selecionado com tudo como está agora |

Embaixo ficam as linhas: uma para a câmera e uma para cada camada. Cada **◆** é um quadro-chave.

**O jeito mais simples de animar:**

1. Ponha o cursor em **0 s** e deixe a cena como deve começar.
2. Leve o cursor para **2 s** e mova, gire ou mude a pose de alguém.
3. Pronto: com **● Gravar** ligado, o editor cria sozinho um quadro-chave em 0 s (como estava) e outro em 2 s (como ficou). Entre os dois, o movimento é feito suave.

Isso vale para posição, rotação, tamanho, opacidade, cada junta da pose, ângulo do item na mão, e em texto e imagens também. Também anima o sol e o brilho do fundo.

## Animações prontas

Aba **Animar**. As ações começam **onde está o cursor**. A duração de cada uma pode ser mudada no campo ao lado (em segundos). Depois de aplicadas, viram quadros-chave normais, que dá para ajustar.

**Jogadores e mobs**

| Ação | O que faz |
| --- | --- |
| 🚶 Andar / 🏃 Correr | balança braços e pernas e anda para a frente, na direção em que o personagem olha |
| ⤴️ Pular | sobe e desce, com os braços abrindo |
| 👋 Acenar | levanta o braço direito e balança |
| ⚔️ Atacar | golpe com o braço direito, com giro do tronco |
| 🕺 Dançar | braços alternando, corpo balançando e quicando |
| 🎉 Comemorar | braços para cima e pulinhos |
| 👀 Olhar em volta | a cabeça vira para um lado e para o outro |
| 👉 Apontar | estica o braço para a frente e volta |
| 😵 Cair | tomba para trás e fica no chão |

Mobs de quatro patas (porco, vaca, lobo, cavalo…) andam e correm mexendo as patas em pares.

**Blocos, itens 3D e também personagens**

Girar, aparecer, sumir, quicar, flutuar, tremer e crescer.

**Texto, itens 2D, imagens e efeitos de luz**

Aparecer (com pulo), sumir, pulsar, tremer, entrar pela esquerda, entrar pela direita, cair de cima, girar e aparecer aos poucos.

Depois de andar ou girar, o personagem **continua de onde parou**: os quadros-chave que vinham depois acompanham o deslocamento.

## Animar a câmera

Por padrão a câmera **não anima**. Você pode girar e aproximar à vontade para trabalhar, e o vídeo sai do jeito que está na tela.

Para a câmera se mexer no vídeo, ligue **🎥 Animar câmera**. A partir daí:

- mover a câmera (arrastar, roda do mouse, WASD) num tempo diferente de 0 grava quadros-chave na linha "Câmera";
- as ações de câmera ficam na aba **Animar**: aproximar, afastar, girar em volta (¼ de volta), volta completa, subir olhando de cima e tremor.

Desligar a opção mantém os quadros-chave da câmera guardados, só que ignorados.

## Quadros-chave e curvas

- **Clique num ◆** para selecioná-lo. O cursor vai até ele e aparece a escolha da **curva**, que define como o movimento chega naquele ponto:

  | Curva | Uso |
  | --- | --- |
  | Suave | padrão: começa e termina devagar |
  | Linear | velocidade constante (bom para andar e girar sem parar) |
  | Rápido → devagar | entrada de texto, freada |
  | Devagar → rápido | queda, arrancada |
  | Com elástico | passa um pouco do ponto e volta (efeito "pop") |
  | Pulo (sem transição) | troca de uma vez, sem movimento |

- **Arraste um ◆** para mudar o tempo dele. Ele encaixa nos quadros do fps escolhido.
- **Del** (ou 🗑) apaga o ◆ selecionado.
- **Duplo clique** numa linha cria um ◆ ali, com tudo como está.
- Clicar no **nome da linha** seleciona a camada no palco.
- Desfazer (Ctrl+Z) também desfaz mudanças na animação.

## Exportar

**🎬 Exportar vídeo**, no topo ou na linha do tempo:

| Formato | Para quê | Opções |
| --- | --- | --- |
| **MP4** (H.264) | celular, WhatsApp, CapCut, YouTube, TikTok, Reels | tamanho cheio ou metade |
| **WebM** (VP9) | navegador, YouTube, Discord | tamanho cheio ou metade |
| **GIF** | figurinhas, Discord, fóruns | 320, 480 ou 640 px de largura, com 10, 15 ou 20 quadros/s |

- O tamanho cheio é o do formato escolhido no topo: 1280×720, 1920×1080, 1080×1920 (Shorts) ou 1080×1080.
- O vídeo é desenhado **quadro a quadro**, então sai sem engasgos mesmo num computador lento. Só demora mais.
- Uma barra mostra o progresso, e dá para cancelar.
- **PNG do quadro** (no topo) salva só a imagem do momento atual. Serve de thumb do próprio vídeo.
- O GIF usa uma paleta de 255 cores tirada da animação e só grava o que muda de um quadro para o outro, o que deixa o arquivo menor.

## Montar a cena

Os ícones da esquerda são iguais aos do GsThumbMaker. O [README dele](https://github.com/gswolf101/GsThumbMaker#o-que-dá-para-fazer) tem a lista completa:

- **Jogador:** skin pelo nick ou por arquivo, poses e item na mão.
- **Blocos:** encaixe ao arrastar, modo construir, plataformas, árvores e planícies.
- **Mobs:** 20 e poucos, com pose editável.
- **Itens:** em 3D ou 2D.
- **Texto e imagem:** estilos de thumb, contorno, brilho e sombra.
- **Luz:** efeitos 2D e clima da cena 3D.
- **Fundo:** céus prontos com sol, nuvens, chuva, neve e aurora.

**Editar pose:** selecione o personagem, clique em "Editar pose" (ou P) e **arraste o braço, a perna ou a cabeça**. Com **● Gravar** ligado, cada pose vira um quadro-chave no tempo do cursor. É o jeito de fazer animações próprias, quadro a quadro.

## Salvar e abrir

- O projeto é salvo sozinho no navegador.
- **Salvar** baixa um `.anim.json` com a cena, a animação, as skins e as imagens. **Abrir** carrega esse arquivo.
- **Abrir também aceita projetos do GsThumbMaker** (`.thumb.json`): a thumb vira o começo de uma animação.

## No celular

**App para Android:** baixe o [GsAnimMaker.apk](https://github.com/gswolf101/GsAnimMaker/releases/latest) pelo celular, abra o arquivo e permita instalar apps de fontes desconhecidas. O app roda melhor que o navegador e salva os vídeos e GIFs em **Downloads/GsWolf**. Na primeira vez, precisa de internet para baixar as texturas. Para gerar o APK a partir do código, rode `android\build.ps1 -Version x.y.z` (precisa do Android SDK e do JDK).

Funciona, mas a linha do tempo fica apertada. No computador é bem mais confortável.

- A barra de controles rola para o lado e os painéis abrem como gaveta.
- Um dedo move, dois dedos dão zoom.
- Exportar no celular depende do navegador. O GIF funciona em todos. Se o navegador não gravar MP4 ou WebM, o site avisa.

## Atalhos

| Tecla | Ação |
| --- | --- |
| Espaço | tocar / pausar |
| K | marcar quadro-chave do selecionado (ou da câmera, sem seleção) |
| , e . | quadro anterior / próximo |
| Home / End | início / fim |
| Del | apagar o quadro-chave selecionado (sem ◆ selecionado, apaga a camada) |
| W A S D | andar com a câmera (E sobe, Q ou Shift desce) |
| G / R | mover / girar o selecionado |
| Setas | mover o selecionado |
| P | editar pose |
| B | construir (estruturas) |
| I / L | painel de ajustes / camadas |
| F | tela cheia |
| Ctrl+Z / Ctrl+Y | desfazer / refazer |
| Ctrl+D | duplicar (a cópia leva a animação junto) |
| Ctrl+S | salvar o projeto |
| Esc | voltar um passo / tirar a seleção |

## Texturas e privacidade

Na primeira visita, as texturas do Minecraft são baixadas no navegador de quem usa, a partir de um espelho público dos arquivos do jogo, o [InventivetalentDev/minecraft-assets](https://github.com/InventivetalentDev/minecraft-assets). Elas ficam guardadas para as próximas visitas.

Também dá para abrir o `.jar` do seu próprio Minecraft na aba Blocos, Mobs ou Itens. **Nenhuma textura da Mojang fica neste repositório.**

Tudo roda no seu navegador: projetos, vídeos e GIFs são gerados e guardados aí, e nada é enviado para servidor nenhum. O site só busca na internet:

- o Three.js e as fontes;
- as texturas, no espelho citado acima;
- as skins pelo nick, em mc-heads.net ou minotar.net.

## Para quem quer mexer no código

A estrutura, o modelo da animação, os codificadores de vídeo, os atalhos de teste e a publicação estão em [docs/DESENVOLVIMENTO.md](docs/DESENVOLVIMENTO.md).

---

Projeto independente, sem ligação com a Mojang ou a Microsoft. Minecraft é marca da Mojang Studios.
