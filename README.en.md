[Português](README.md) · **English**

# APonte

**One mouse and keyboard for multiple Windows PCs.** Move the pointer across the edge of a display to keep working on another computer. The keyboard follows. You can also copy a file on one PC and paste it on the other.

[**Download MSI installer**](https://github.com/Dorflex-DD/APonte/releases/download/v2.0.10/APonte_v2.0.10_instalador_sem-runtime.msi)　·　[**Download portable ZIP**](https://github.com/Dorflex-DD/APonte/releases/download/v2.0.10/APonte_v2.0.10_executavel_sem-runtime.zip)　·　[Latest release](https://github.com/Dorflex-DD/APonte/releases/latest)

**v2.0.10** · Windows 10 (build 19041 or later) or 11, x64 · Requires [.NET Desktop Runtime 11 x64](https://dotnet.microsoft.com/en-us/download/dotnet/11.0)

![Client dashboard connected to PC-SERVIDOR with three displays on the map](telas/v2.0.9/cliente-conectado.png)

**Connected client · 2 computers, 3 displays.** In this demo, display 1 belongs to the client laptop. Displays 2 and 3 belong to the server. The sidebar lists just the connected server. To rearrange the displays, use the [Server dashboard](telas/v2.0.9/painel.png).

## What's new in 2.0.10

Search and filters respond faster on large computer lists. The dashboard avoids refreshing the same information while idle, and closing a window releases its controls.

Remote viewing and file transfers use less memory. Settings opens faster, and the display map skips repeated redraws.

**Light** remains the default for new profiles. The update keeps your saved theme, your choice of **Server** or **Client**, and your display positions.

## Connect two PCs

1. Open APonte on both computers on the same network. Choose a role in each main window.
2. On the PC that will receive the request, select **Server → Allow Connection**.
3. On the other PC, select **Client → Connect** and enter the server name or address.
4. Check the requesting computer's name and address. Select **Allow** only if you recognize it. To revoke access, go to **Settings → Approved Computers**.
5. Drag the displays on the map to match your desk. Move the pointer across the shared edge to test the layout.

| Request a connection | Choose a remote screen |
| --- | --- |
| ![Computer address and position](telas/v2.0.9/conectar.png) | ![Computers available for remote viewing](telas/v2.0.9/tela-remota.png) |

The role determines which PC initiates the connection. **Both PCs can control each other** with permission. Stop the connection to switch roles. APonte remembers your selection and display layout.

## Sharing and appearance

Choose which items can move between PCs under **Copy and Paste**. To send a file directly or view a remote display, select a computer and choose **Send files** or **View screen**.

| Text, images, files and folders | Themes, size and language |
| --- | --- |
| ![Clipboard options](telas/v2.0.9/compartilhamento.png) | ![Appearance settings](telas/v2.0.9/aparencia.png) |

*Screenshots show version 2.0.9 in Portuguese with sample data.*

## Install or update

| Package | When to use it | How to update |
| --- | --- | --- |
| [MSI installer](https://github.com/Dorflex-DD/APonte/releases/download/v2.0.10/APonte_v2.0.10_instalador_sem-runtime.msi) | Installs the Windows service and shortcuts. Requires administrator access. | Run the MSI over your existing installation. **Do not uninstall first** because uninstalling removes your data. |
| [Portable ZIP](https://github.com/Dorflex-DD/APonte/releases/download/v2.0.10/APonte_v2.0.10_executavel_sem-runtime.zip) | Runs from a folder without installation. | Close APonte, back up the current folder and extract the ZIP while keeping your data folder. |

APonte checks the signature of the hash list before applying an update.

[Changelog](https://github.com/Dorflex-DD/APonte/releases/download/v2.0.10/CHANGELOG.en.txt) · [SHA-256 hashes](https://github.com/Dorflex-DD/APonte/releases/download/v2.0.10/SHA256.txt) · [Hash list signature](https://github.com/Dorflex-DD/APonte/releases/download/v2.0.10/SHA256.txt.sig) · Also available on [GitLab](https://gitlab.com/fabioffg/APonte/-/releases/permalink/latest)

© 2024–2026 Fabio Fernando Giacomelli. Use requires written authorization from the author. [Terms of use](LICENSE)
