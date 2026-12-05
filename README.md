<div align="center">

<img src="midia/intro-ufcimg-ufci-kart.gif" alt="Vinheta de abertura UFCIMG × UFCI KART" width="820">

### O jogo de kart da UFCI · campus Divinópolis

Professores e alunos da **UFCIMG** (Universidade Federal de Ciência e Inovação de Minas Gerais, antigo CEFET-MG) viram pilotos de kart numa versão estilizada do campus e em circuitos temáticos, com poderes, drift, rampas, criaturas e multiplayer local.

<br>

## ⬇️ Baixe e jogue de graça

<a href="https://github.com/elcioam/ufci-kart/releases/latest"><img src="midia/baixar-windows.svg" alt="Baixar para Windows" width="270"></a>
&nbsp;
<a href="https://github.com/elcioam/ufci-kart/releases/latest"><img src="midia/baixar-linux.svg" alt="Baixar para Linux" width="270"></a>
&nbsp;
<a href="https://github.com/elcioam/ufci-kart/releases/latest"><img src="midia/baixar-macos.svg" alt="Baixar para macOS" width="270"></a>

**Não precisa instalar nada:** baixe o `.zip`, descompacte e abra o jogo. · [Como abrir ›](#como-baixar-e-jogar)

<br>

<img src="midia/tour-menus.gif" alt="Tour pelos menus do UFCI KART" width="820">

</div>

> [!NOTE]
> Este repositório serve **só para distribuir o jogo pronto**. O código-fonte do UFCI KART fica num repositório **privado**, então aqui não tem código, só os downloads e este guia.

---

## Como baixar e jogar

Não precisa instalar nem compilar nada: é só descompactar e abrir.

1. Abra a página de [**Releases**](https://github.com/elcioam/ufci-kart/releases/latest) e baixe o arquivo do seu sistema (cada um tem cerca de 570 MB):
   - **Windows:** `UFCI-KART-<versão>-Windows.zip`
   - **Linux:** `UFCI-KART-<versão>-Linux.zip`
   - **macOS:** `UFCI-KART-<versão>-macOS.zip`
2. **Descompacte o .zip inteiro.** Não abra o jogo de dentro do .zip.
3. Entre na pasta criada e abra o jogo:

| Sistema | Arquivo para abrir | Observação |
|---|---|---|
| **Windows** | `cefet_kart.exe` | Dois cliques. Se aparecer *"O Windows protegeu o computador"*, clique em **Mais informações → Executar assim mesmo**. O aviso aparece porque o jogo não tem assinatura digital paga. |
| **Linux** | `cefet_kart` | Dois cliques ou, no terminal, `./cefet_kart`. Se aparecer *"Permissão negada"*, rode `chmod +x cefet_kart` uma vez. |
| **macOS** | `UFCI KART.app` | Dois cliques. Na primeira vez, o macOS pede para liberar o app: veja [Primeira vez no macOS](#primeira-vez-no-macos). |

> [!IMPORTANT]
> No Windows e no Linux, a pasta `assets` precisa ficar sempre ao lado do executável. Para criar um atalho, use *Enviar para → Área de trabalho (criar atalho)*, mas não mova o executável sozinho. No macOS os assets já vão dentro do `UFCI KART.app`, que pode ser arrastado para a pasta Aplicativos.

Cada pacote tem um `LEIA-ME.txt` com essas instruções, os controles e as soluções para os problemas mais comuns.

### Primeira vez no macOS

O jogo não tem a assinatura paga da Apple, então o macOS avisa que não pode verificar o desenvolvedor. Para liberar, uma vez só:

- **macOS 15 (Sequoia) ou mais novo:** tente abrir o app e feche o aviso. Depois vá em **Ajustes do Sistema → Privacidade e Segurança**, role até o fim, clique em **Abrir Mesmo Assim** ao lado de UFCI KART e confirme com sua senha.
- **macOS 11 a 14:** clique com o botão direito (ou Control + clique) no app, escolha **Abrir** e confirme.
- **Pelo Terminal, em qualquer versão:** `xattr -dr com.apple.quarantine "/Applications/UFCI KART.app"` (ajuste o caminho se o app não estiver em Aplicativos).

### Requisitos

| | Windows | Linux | macOS |
|---|---|---|---|
| **Sistema** | Windows 10 ou 11, 64 bits | 64 bits (x86_64), glibc 2.27+: Ubuntu 18.04+, Debian 10+, Mint 19+, Fedora, Arch… | macOS 11 (Big Sur) ou mais novo, Apple Silicon ou Intel |
| **Vídeo** | OpenGL 3.3 com driver atualizado | OpenGL 3.3 (Mesa em Intel/AMD, driver proprietário na NVIDIA), X11 ou Wayland | Qualquer Mac compatível com macOS 11 |
| **Disco** | ~1,5 GB livres | ~1,5 GB livres | ~1,5 GB livres |

---

## Galeria

<table>
  <tr>
    <td width="50%"><img src="midia/corrida-campus.jpg" alt="Corrida no Campus"></td>
    <td width="50%"><img src="midia/largada-tio-cesar.jpg" alt="Largada com o Tio César"></td>
  </tr>
  <tr>
    <td align="center"><sub>Na pista do Campus</sub></td>
    <td align="center"><sub>Largada com o Tio César</sub></td>
  </tr>
  <tr>
    <td><img src="midia/fundo-do-mar.jpg" alt="Paraíso Tropical, debaixo d'água"></td>
    <td><img src="midia/estacao-espacial.jpg" alt="Estação Espacial"></td>
  </tr>
  <tr>
    <td align="center"><sub>Paraíso Tropical, debaixo d'água</sub></td>
    <td align="center"><sub>Turbo na Estação Espacial</sub></td>
  </tr>
  <tr>
    <td><img src="midia/praca-pilotos.jpg" alt="Praça dos pilotos"></td>
    <td><img src="midia/podio.jpg" alt="Pódio"></td>
  </tr>
  <tr>
    <td align="center"><sub>Praça dos 16 pilotos</sub></td>
    <td align="center"><sub>Pódio da Campus Cup</sub></td>
  </tr>
  <tr>
    <td><img src="midia/caderno-conquistas.jpg" alt="Caderno de conquistas"></td>
    <td><img src="midia/caderno-trofeu.jpg" alt="Vitrine de troféus"></td>
  </tr>
  <tr>
    <td align="center"><sub>Caderno de corrida: conquistas</sub></td>
    <td align="center"><sub>Caderno de corrida: troféus</sub></td>
  </tr>
</table>

---

## O que tem no jogo

| | |
|---|---|
| **Jogadores** | 1 ou 2 no mesmo computador (tela dividida). Bots completam o grid de quatro karts |
| **Conteúdo** | 14 pistas · 16 pilotos · 10 karts · 12 poderes |
| **Modos** | Corrida livre, copas, contra-relógio, aventura, tutorial e multijogador local |
| **Pistas** | Campus Cup (campus Divinópolis), Mineworld, Skate Park, Antártida, Deserto, Laboratório, Shanghai, Mundo de Lava, Paraíso Tropical, Estação Espacial, Toy World, Brasil, Pirâmides e Tumbas |

**Primeiros passos:** crie um perfil, faça o **Tutorial** para aprender os comandos e depois vá em **Jogar → Corrida Livre**. Para jogar em dupla, abra **Multijogador local**.

## Controles

| Ação | Jogador 1 | Jogador 2 | Controle |
|---|---|---|---|
| Acelerar | `W` | `↑` | RT / R2 ou A / Cruz |
| Frear / ré | `S` | `↓` | LT / L2 ou B / Círculo |
| Virar | `A` / `D` | `←` / `→` | Analógico esquerdo ou direcional |
| Drift / pulo curto | `Shift` esquerdo | `Num 0` | LB / L1 |
| Pulo | `Espaço` | `Num 2` | Direcional para cima |
| Usar poder | `E` | `Ctrl` direito | X / Quadrado |
| Olhar para trás | Clique da roda | `Shift` direito | Y / Triângulo |
| Faróis | `F` | `H` | RB / R1 |
| Recuperar o kart | `R` | `Num 1` | Select / Share |
| Pausa | `Esc` | `Esc` | Start / Options |

`F11` alterna a tela cheia (em muitos teclados de Mac, `fn` + `F11`). Os comandos podem ser trocados em **Configurações → Controles**.

## Problemas comuns

- **Jogo lento:** em **Configurações**, baixe a qualidade gráfica.
- **Tela preta ou o jogo fecha ao abrir:** atualize o driver da placa de vídeo. No Linux, abra pelo terminal (`./cefet_kart`) para ver a mensagem de erro.
- **"Assets ausentes":** a pasta `assets` não está ao lado do executável. Descompacte o .zip de novo, inteiro.
- **macOS diz que o app "está danificado":** é o bloqueio de quarentena do macOS. Use o comando do Terminal de [Primeira vez no macOS](#primeira-vez-no-macos).

---

<div align="center">

### Gostou? Chama a galera e baixa aí 🏁

<a href="https://github.com/elcioam/ufci-kart/releases/latest"><img src="midia/baixar-windows.svg" alt="Baixar para Windows" width="260"></a>
&nbsp;
<a href="https://github.com/elcioam/ufci-kart/releases/latest"><img src="midia/baixar-linux.svg" alt="Baixar para Linux" width="260"></a>
&nbsp;
<a href="https://github.com/elcioam/ufci-kart/releases/latest"><img src="midia/baixar-macos.svg" alt="Baixar para macOS" width="260"></a>

<br><br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="midia/simbolo-negativo.svg">
  <img src="midia/simbolo-positivo.svg" alt="Símbolo UFCI KART" width="72">
</picture>

Desenvolvido por **Élcio Amorim** e **Guilherme Alvarenga** para a disciplina de Computação Gráfica da **UFCIMG, campus Divinópolis**.<br>
Os créditos dos modelos, músicas e sons estão no próprio jogo, em **Créditos**.

</div>
