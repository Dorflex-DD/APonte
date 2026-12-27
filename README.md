**Português** · [English](README.en.md)

# APonte

**Um mouse e um teclado para vários PCs Windows.** Mova o ponteiro até a borda de uma tela para continuar no outro computador. O teclado acompanha. Você também pode copiar um arquivo em um PC e colar no outro.

[**Baixar instalador MSI**](https://github.com/Dorflex-DD/APonte/releases/download/v2.0.10/APonte_v2.0.10_instalador_sem-runtime.msi)　·　[**Baixar portátil ZIP**](https://github.com/Dorflex-DD/APonte/releases/download/v2.0.10/APonte_v2.0.10_executavel_sem-runtime.zip)　·　[Última versão](https://github.com/Dorflex-DD/APonte/releases/latest)

**v2.0.10** · Windows 10 (build 19041 ou superior) ou 11, x64 · Requer o [.NET Desktop Runtime 11 x64](https://dotnet.microsoft.com/pt-br/download/dotnet/11.0)

![Painel do Cliente conectado ao PC-SERVIDOR, com três telas no mapa](telas/v2.0.9/cliente-conectado.png)

**Cliente conectado · 2 computadores, 3 telas.** Nesta demonstração, a tela 1 é do notebook cliente. As telas 2 e 3 são do servidor. A lista à esquerda mostra apenas o servidor conectado. Para mudar a posição das telas, use o [painel do Servidor](telas/v2.0.9/painel.png).

## O que mudou na 2.0.10

A busca e os filtros respondem mais rápido em listas grandes. Com o painel em repouso, o APonte evita atualizar informações que continuam iguais. Ao fechar uma janela, seus controles são liberados da memória.

A tela remota e as transferências de arquivos usam menos memória. Configurações abre mais rápido e o mapa de telas evita redesenhos repetidos.

O tema **Claro** continua como padrão para novos perfis. A atualização preserva o tema salvo, a escolha de **Servidor** ou **Cliente** e a posição das telas.

## Como conectar dois PCs

1. Abra o APonte nos dois computadores da mesma rede. Escolha a função na janela principal de cada um.
2. No PC que vai receber o pedido, selecione **Servidor → Permitir conexão**.
3. No outro, selecione **Cliente → Conectar** e informe o nome ou endereço do servidor.
4. Confira o nome e o endereço de quem pediu acesso. Clique em **Permitir** apenas se reconhecer o computador. Para revogar a autorização, abra **Configurações → Computadores aprovados**.
5. Arraste os monitores no mapa para reproduzir a posição deles na sua mesa. Passe o mouse pela borda entre as telas para testar.

| Solicitar conexão | Escolher uma tela remota |
| --- | --- |
| ![Endereço e posição do computador](telas/v2.0.9/conectar.png) | ![Lista de computadores disponíveis para visualização](telas/v2.0.9/tela-remota.png) |

A função define quem inicia a conexão. **Os dois computadores podem controlar um ao outro** se tiverem permissão. Para trocar de função, pare a conexão e escolha o outro botão. O APonte guarda sua escolha e a disposição das telas.

## Compartilhamento e aparência

Em **Copiar e colar**, escolha o que pode passar entre os PCs. Para enviar um arquivo diretamente ou ver um monitor remoto, selecione o computador e use **Enviar arquivos** ou **Ver tela**.

| Textos, imagens, arquivos e pastas | Temas, tamanho e idioma |
| --- | --- |
| ![Opções de copiar e colar](telas/v2.0.9/compartilhamento.png) | ![Configurações de aparência](telas/v2.0.9/aparencia.png) |

*Capturas da versão 2.0.9 com dados de demonstração.*

## Instalar ou atualizar

| Pacote | Quando usar | Como atualizar |
| --- | --- | --- |
| [Instalador MSI](https://github.com/Dorflex-DD/APonte/releases/download/v2.0.10/APonte_v2.0.10_instalador_sem-runtime.msi) | Instala o serviço do Windows e os atalhos. Requer acesso de administrador. | Execute o MSI sobre a instalação atual. **Não desinstale antes**, pois a desinstalação remove os dados. |
| [Portátil ZIP](https://github.com/Dorflex-DD/APonte/releases/download/v2.0.10/APonte_v2.0.10_executavel_sem-runtime.zip) | Para executar a partir de uma pasta, sem instalar. | Feche o APonte, faça uma cópia da pasta atual e extraia o ZIP preservando a pasta de dados. |

O atualizador do APonte verifica a assinatura da lista de hashes antes de aplicar o pacote.

[Histórico de versões](https://github.com/Dorflex-DD/APonte/releases/download/v2.0.10/CHANGELOG.txt) · [Hashes SHA-256](https://github.com/Dorflex-DD/APonte/releases/download/v2.0.10/SHA256.txt) · [Assinatura da lista](https://github.com/Dorflex-DD/APonte/releases/download/v2.0.10/SHA256.txt.sig) · Também disponível no [GitLab](https://gitlab.com/fabioffg/APonte/-/releases/permalink/latest)

© 2024–2026 Fabio Fernando Giacomelli. Uso somente com autorização escrita do autor. [Termos de uso](LICENSE)
