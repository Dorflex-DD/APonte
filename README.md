<p align="center"><img src="telas/moderno-escuro.png" alt="APonte v2.0.6 — Moderno Escuro (WinUI 3 + Mica GPU)" width="90%"></p>

<p align="center">
<img src="https://img.shields.io/github/v/release/Dorflex-DD/APonte?label=vers%C3%A3o&color=1D5FB4" alt="versão">
<img src="https://img.shields.io/badge/Windows-10%20%7C%2011%20(64%20bits)-0078D6" alt="Windows 10 e 11">
<img src="https://img.shields.io/badge/WinUI%203-.NET%2011%20Native%20AOT-512BD4" alt="WinUI 3 e .NET 11 Native AOT">
<img src="https://img.shields.io/badge/Motor-Rust%202024%20(QUIC%20%2B%20DXGI)-B7410E" alt="Motor Rust 2024">
<img src="https://img.shields.io/badge/Runtime-Autocontido%20(sem%20depend%C3%AAncias)-107C10" alt="Autocontido">
<img src="https://img.shields.io/badge/idiomas-portugu%C3%AAs%20%7C%20english-2B579A" alt="Português e inglês">
</p>

<p align="center"><b>Use um mouse e um teclado em vários PCs Windows, como se fossem uma mesa só.</b><br><i>Use one mouse and keyboard across several Windows PCs, as if they were one desk.</i></p>

## O que é / What it is
O APonte liga os PCs Windows da mesma rede: o ponteiro passa da borda de uma tela para o outro computador e o teclado vai junto. Ele também copia e cola textos, imagens e arquivos entre os PCs, envia arquivos por arrastar ou pelo Explorador de Arquivos e mostra a tela do outro computador via DXGI. Tudo sobre QUIC TLS 1.3 com motor em Rust e interface nativa WinUI 3 autocontida (sem precisar instalar `.NET Desktop Runtime` separado).

*APonte links Windows PCs on the same network: the pointer crosses from the edge of one screen to the other computer and the keyboard follows. It also copies and pastes text, images, and files between PCs, transfers files via drag-and-drop or File Explorer, and streams the remote screen via DXGI. Built on a Rust QUIC TLS 1.3 engine and a self-contained WinUI 3 Native AOT interface (no separate `.NET Desktop Runtime` installation required).*

## Os 3 Visuais na Mesma Versão / All 3 Visual Styles in One Release
Troque o visual instantaneamente em **Configurações → Aparência** sem reiniciar ou baixar outra versão:

*Switch visual styles immediately in **Settings → Appearance** with no restart or separate build:*

| | |
|---|---|
| **Moderno (Fluent 2 / Carbon Pro — Escuro e Claro)**<br>Mica/Acrylic reais via GPU, paleta Azul Ardósia e ícones Fluent.<br>*Real GPU Mica/Acrylic, Slate Blue palette, and Fluent icons.* | <img src="telas/moderno-claro.png" alt="Moderno Claro" width="420"> |
| **Windows 7 Normal (Basic)**<br>Moldura azul-clara opaca fiel ao Windows 7 Basic, 10 cores oficiais e ícones coloridos de 16 px.<br>*Faithful Windows 7 Basic light-blue frame, 10 official colors, and 16 px color icons.* | <img src="telas/w7-normal.png" alt="Windows 7 Normal" width="420"> |
| **Windows 7 Clássico**<br>Cinza `#D4D0C8` com relevo 3D, barra de título em degradê azul-marinho e cantos retos.<br>*Classic `#D4D0C8` gray with 3D bevels, navy gradient title bar, and sharp corners.* | <img src="telas/w7-classico.png" alt="Windows 7 Clássico" width="420"> |

## Como funciona / How it works
1. Instale o APonte (`.msi`) ou abra o portátil (`.zip`) nos PCs — tudo já vem incluído, sem instalar runtime adicional. / *Install APonte (`.msi`) or extract the portable `.zip` on your PCs — everything is self-contained, no extra runtime needed.*
2. Em um PC clique em **Permitir conexão**; no outro, em **Conectar** (ou use `Ctrl+K`), e aprove o pedido uma vez. / *On one PC click **Allow connection**; on the other, click **Connect** (or press `Ctrl+K`), and approve the request once.*
3. Arraste as telas na **Sua mesa** e leve o mouse até a borda: ele passa para o outro PC. / *Drag the screens in **Your desk** and move the pointer to the edge: it crosses to the other PC.*

## Funcionalidades / Features
| Recurso / Feature | O que faz / What it does |
|---|---|
| Mouse e teclado / Mouse and keyboard | O ponteiro passa pela borda da tela; o teclado acompanha. `Ctrl+Alt+Pause` devolve o controle. / *The pointer crosses at the screen edge; the keyboard follows. `Ctrl+Alt+Pause` returns control.* |
| Sua mesa / Your desk | Telas arrumadas como na mesa, monitor a monitor, nos 4 lados; passagem configurável por monitor. / *Screens arranged like your desk, monitor by monitor, on all 4 sides; per-monitor edge crossing.* |
| Paleta de comandos / Command palette | `Ctrl+K` abre qualquer ação, computador ou tela de configuração instantaneamente. / *`Ctrl+K` jumps to any action, computer, or settings page.* |
| Copiar e colar / Copy and paste | Textos, imagens e prints, arquivos e pastas entre os PCs. / *Text, images, screenshots, files, and folders across PCs.* |
| Enviar arquivos / Send files | Arraste para a janela ou use o item do APonte no menu do Explorador de Arquivos. / *Drag onto the window or use the APonte entry in File Explorer.* |
| Ver a tela do outro / View remote screen | Numa janela, por monitor ou em tela cheia, com captura DXGI acelerada. / *In a window, per monitor, or fullscreen, accelerated via DXGI.* |
| Só com aprovação / Approval only | Cada computador novo é aprovado uma vez; transporte cifrado QUIC TLS 1.3. / *Each new computer is approved once; encrypted QUIC TLS 1.3 transport.* |
| Serviço do Windows / Windows service | Funciona também na tela de entrada do Windows e comandos de elevação. / *Also works on the Windows sign-in screen and UAC prompts.* |
| Atualização verificada / Verified updates | O próprio app baixa e instala, conferindo manifesto assinado com ECDSA P-256. / *Built-in updater verified against an ECDSA P-256 signed manifest.* |

## Galeria / Gallery
| | |
|---|---|
| <img src="telas/paleta-ctrl-k.png" width="420"><br>Paleta de comandos (`Ctrl+K`) / *Command palette (`Ctrl+K`)* | <img src="telas/configuracoes-moderno.png" width="420"><br>Configurações — Aparência (Moderno) / *Settings — Appearance (Modern)* |
| <img src="telas/configuracoes-aparencia.png" width="420"><br>Configurações — Aparência (Windows 7 Normal) / *Settings — Appearance (Windows 7 Normal)* | <img src="telas/menu-janela.png" width="420"><br>Menus completos da janela / *Window menu bar* |
| <img src="telas/menu-contexto-pc.png" width="420"><br>Menu de clique direito no PC / *Computer context menu* | <img src="telas/menu-contexto-monitor.png" width="420"><br>Menu de clique direito no monitor / *Monitor context menu* |
| <img src="telas/menu-bandeja.png" width="320"><br>Menu da bandeja perto do relógio / *System tray flyout menu* | <img src="telas/conectar.png" width="420"><br>Conectar a um computador / *Connect to a computer* |
| <img src="telas/aprovar.png" width="320"><br>Pedido de aprovação / *Connection approval dialog* | <img src="telas/transferencia.png" width="420"><br>Transferência de arquivos / *File transfer* |
| <img src="telas/tela-remota.png" width="420"><br>Tela do outro computador / *Remote computer screen* | <img src="telas/atividade.png" width="420"><br>Registro de atividade / *Activity log* |
| <img src="telas/ajuda.png" width="420"><br>Ajuda e atalhos / *Help and shortcuts* | <img src="telas/confirmacao.png" width="320"><br>Diálogo de confirmação / *Confirmation dialog* |

## Baixar / Download
- [Instalador `.msi` e portátil `.zip` — versão mais nova (v2.0.6) / `.msi` installer and `.zip` portable — latest release (v2.0.6)](https://github.com/Dorflex-DD/APonte/releases/latest)

Windows 10/11 x64 · Autocontido (`.NET 11 Native AOT` + `WinUI 3` + motor `Rust`, sem precisar instalar runtime adicional). / *Self-contained (`.NET 11 Native AOT` + `WinUI 3` + `Rust` engine, no separate runtime installation required).*

## Novidades / What's new — v2.0.6

- A janela principal abre em Sua mesa. Organize os monitores à esquerda e acompanhe a conexão, o compartilhamento e a atividade à direita.
- Corrigido o congelamento ao abrir Computadores aprovados. Os nomes longos no mapa podem ocupar duas linhas e o nome completo aparece na dica.
- No instalador, a cópia de segurança dos dados antes da atualização funciona sem depender da instalação separada do .NET.
- Adicionado menu de contexto com botão direito nos computadores aprovados em "Conectar a…" e em "Configurações > Computadores aprovados".
- Ajustado o limite mínimo de legibilidade de monitores pequenos na mesa e atualizada a tradução de avisos de abertura em inglês.

- The main window opens on Your desk. Arrange monitors on the left and see the connection, sharing options and activity on the right.
- Fixed the freeze when opening Approved computers. Long names on the desk map can wrap to two lines, with the full name in a tooltip.
- The installer can back up your data before upgrading without requiring a separate .NET installation.
- Added right-click context menu on approved computers in "Connect to…" and "Settings > Approved computers".
- Refined small-monitor legibility threshold on the desk map and updated English launch warning translation.

<sub>© 2024-2026 Fabio Fernando Giacomelli. Uso somente com autorização escrita do autor. / Use only with the author's written authorization.</sub>
