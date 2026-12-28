# ![NOVA Audio — Console para Windows](docs/images/console.svg)

<p align="center">
  <strong>Ouça o jogo, a chamada e a música no mesmo fone. Escolha o que cada pessoa ouve.</strong><br>
  Mixer para Windows com motor em Rust, canais virtuais e efeitos de voz em tempo real.
</p>
<p align="center">
  <a href="https://github.com/dezoitw/nova-audio/releases/download/v0.18.100/NovaAudio-Setup-0.18.100-Preview.exe"><img src="docs/images/download.svg" width="270" alt="Baixar NOVA Audio para Windows"></a><br>
  <sub>Windows x64 · Instalador EXE · Prévia para testes</sub>
</p>
<p align="center">
  <a href="#primeiros-passos">Primeiros passos</a> &nbsp; · &nbsp;
  <a href="#sound-system">Sound System</a> &nbsp; · &nbsp;
  <a href="#galeria">Galeria</a> &nbsp; · &nbsp;
  <a href="https://github.com/dezoitw/nova-audio/releases/latest">Novidades</a>
</p>

[![Mixer com canais de entrada à esquerda, aplicativos no centro e saídas à direita](docs/images/desk-main.png)](docs/images/desk-main.png)

<p align="center"><sub>Console 0.18.99 em demonstração · Clique nas capturas para ampliar.</sub></p>

## Primeiros passos

1. **Instale o NOVA.** Para usar os canais virtuais, inclua os drivers durante a instalação. O Windows pode solicitar permissão de administrador e reinicialização.
2. **Conecte o fone.** Em **A1**, selecione o dispositivo em que você quer ouvir o áudio. Em **Stereo Input 1**, escolha seu microfone.
3. **Ouça os aplicativos.** Defina **AUX Input** como saída padrão do Windows. No canal AUX do NOVA, ligue **A1**.
4. **Envie sua voz.** Ligue **B1** no canal do microfone. Escolha a saída virtual B1 como microfone no aplicativo de chamada.

### Discord sem eco

| Canal no NOVA | A1 · Seu fone | B1 · Quem está na chamada |
| :--- | :---: | :---: |
| Stereo Input 1 · Microfone | Opcional | Ligado |
| Virtual Input · Discord | Ligado | Desligado |
| AUX Input · Jogo e música | Ligado | Desligado |

No Discord, escolha **Virtual Input** como saída de áudio. Mantenha B1 desligado nesse canal para que os participantes não recebam a própria voz de volta. Para compartilhar música, ligue B1 apenas no canal em que ela toca.

## Sound System

Ajuste o corte de frequência, a fase e o atraso de cada saída. Use o equalizador de **31 bandas** e alterne entre os bancos **A e B** para comparar duas curvas no mesmo trecho de música.

[![NOVA Sound System com filtros por saída, limitador e equalizador gráfico de 31 bandas](docs/images/sound-system.png)](docs/images/sound-system.png)

### Mixer completo ou Hi-Res?

| | Mixer completo | Hi-Res direto |
| :--- | :--- | :--- |
| Taxa | 48 kHz por padrão | 44,1 a 192 kHz conforme os dispositivos |
| Roteamento | Vários canais e saídas | Uma entrada estéreo e uma saída física em WASAPI exclusivo |
| Processamento | EQ, efeitos, plugins e transmissão | Volume e mute, com ganho total limitado a 0 dB |

Em **Dispositivos → Hi-Res**, consulte as taxas disponíveis para o par selecionado. Para evitar conversão na origem, use a mesma taxa no player.

> [!IMPORTANT]
> A rota direta desativa o crossover e o limitador. Se suas caixas dependem desses filtros, mantenha o mixer completo.

## Galeria

| Temas personalizados | Automações |
| :--- | :--- |
| [![Editor de cores do NOVA](docs/images/themes.png)](docs/images/themes.png) | [![Editor de regras e sequências](docs/images/automation.png)](docs/images/automation.png) |
| Ajuste cores, confira o contraste e exporte sua paleta. | Acione uma sequência por atalho, aplicativo ou nível de áudio. |

<details>
<summary><strong>Menu, busca e favoritos</strong></summary>

Procure por EQ, A1 ou MIDI e marque com uma estrela os comandos que usa com frequência.

[![Menu do NOVA com busca e favoritos](docs/images/menu.png)](docs/images/menu.png)
</details>

## Voz, aplicativos e rede

- **Microfone** — reduza o ruído com o denoiser, ajuste o gate e adicione plugins VST3 por entrada.
- **Aplicativos** — abaixe o jogo sem mexer na chamada. Use o ducking para reduzir a música enquanto fala.
- **Celular** — controle o mixer pelo NOVA Remote. Use VBAN na rede local ou NOVA Connect para acessar o PC de outra rede.
- **PCs modestos** — em **Aparência e desempenho**, reduza as animações ou ative o modo ultraleve para atualizar os medidores com menos frequência.

## Precisa de ajuda?

Se um canal virtual aparecer em vermelho, abra **Menu → Verificar drivers**. Se o erro continuar, [abra um chamado](https://github.com/dezoitw/nova-audio/issues/new) com a versão do NOVA, os dispositivos usados e a mensagem de erro. Oculte códigos de pareamento e QR codes nas capturas.

---

<p align="center">
  <a href="https://github.com/dezoitw/nova-audio/releases">Histórico de versões</a> &nbsp; · &nbsp;
  <a href="https://dezoitw.pages.dev/">Site do criador</a> &nbsp; · &nbsp;
  <a href="https://github.com/dezoitw">@dezoitw</a>
</p>
