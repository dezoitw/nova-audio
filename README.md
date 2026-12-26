<p align="center">
  <img src="docs/images/nova.png" width="96" alt="Logo do NOVA Audio">
</p>

<h1 align="center">NOVA Audio</h1>

<p align="center">
  <strong>Mixer de áudio para Windows com motor em Rust</strong><br>
  Controle o volume de cada aplicativo, trate a voz e escolha o que vai para o fone, a chamada ou a transmissão.
</p>

<p align="center">
  <a href="https://github.com/dezoitw/nova-audio/releases/download/v0.18.90/NovaAudio-Setup-0.18.90-Preview.exe"><img src="docs/images/download.svg" width="270" alt="Baixar o instalador do NOVA Audio para Windows"></a>
</p>

<p align="center">
  <strong>Prévia para testes</strong> · Download direto do instalador <code>.exe</code> para Windows.<br>
  <a href="https://github.com/dezoitw/nova-audio/releases">Todas as versões</a> &nbsp;·&nbsp;
  <a href="#primeiros-passos">Primeiros passos</a> &nbsp;·&nbsp;
  <a href="https://github.com/dezoitw/nova-audio/issues">Relatar um problema</a>
</p>

[![Mixer do NOVA Audio com entradas, medidores de nível, efeitos e saídas físicas e virtuais](docs/images/desk-main.png)](docs/images/desk-main.png)

<p align="center"><sub>Console 0.18.82 em modo de demonstração. Clique nas imagens para ampliar.</sub></p>

## O que você pode fazer

| Controle | Na prática |
| --- | --- |
| **Mixagem por aplicativo** | Abaixe o jogo sem mudar o volume da chamada ou do microfone. |
| **Saídas independentes** | Use A1–A8 para dispositivos físicos e B1–B3 para enviar mixes virtuais a outros aplicativos. |
| **Tratamento de voz** | Reduza o ruído de fundo, controle os picos com o compressor e ajuste o gate para os momentos de silêncio. |
| **Ducking** | Reduza a música automaticamente enquanto você fala e ajuste quanto tempo ela leva para voltar. |

## Equalização e plugins

<table>
<tr>
  <th width="50%">Equalizador de seis bandas</th>
  <th width="50%">Efeitos VST3</th>
</tr>
<tr>
  <td valign="top"><a href="docs/images/equalizer.png"><img src="docs/images/equalizer.png" alt="Equalizador com frequência, ganho e largura de banda por filtro"></a></td>
  <td valign="top"><a href="docs/images/plugins-vst3.png"><img src="docs/images/plugins-vst3.png" alt="Cadeia de plugins VST3 de uma entrada em modo de prévia"></a></td>
</tr>
<tr>
  <td valign="top">Ajuste frequência, ganho e largura de banda. Compare duas regulagens com A e B.</td>
  <td valign="top">Combine até quatro efeitos por entrada. Mude a ordem e use o bypass para ouvir a diferença.</td>
</tr>
</table>

## Primeiros passos

1. Baixe o instalador na [página de versões](https://github.com/dezoitw/nova-audio/releases). Se o NOVA já estiver aberto, encerre pelo menu antes de instalar manualmente.
2. Para usar os canais virtuais, inclua os drivers de áudio na instalação. O Windows pode pedir permissão de administrador.
3. Abra o NOVA e selecione seu fone em **A1**. Em **Stereo Input 1**, escolha o microfone. Fale e confira se o medidor se move.

### Discord sem eco

Para ouvir a chamada no fone e enviar apenas o microfone tratado para o Discord, use estas duas rotas.

| No Discord | No NOVA Audio |
| --- | --- |
| **Entrada** → dispositivo virtual B1 | Ative **B1** no canal do microfone. Deixe os demais envios para B1 desligados. |
| **Saída** → Virtual Input | Ative **A1** no canal Virtual Input. Mantenha **B1** desligado nesse canal para evitar que a chamada volte aos participantes. |

Se quiser ouvir a própria voz no fone, ative **A1** também no canal do microfone.

---

<p align="center">
  <a href="https://github.com/dezoitw/nova-audio/releases">Histórico de versões</a> &nbsp;·&nbsp;
  <a href="https://github.com/dezoitw">dezoitw</a> &nbsp;·&nbsp;
  <a href="https://dezoitw.pages.dev/">Site do criador</a>
</p>
