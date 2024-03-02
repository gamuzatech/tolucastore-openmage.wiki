# Instalando o servidor gráfico MobaXterm

[https://mobaxterm.mobatek.net/download.html](https://mobaxterm.mobatek.net/download.html)

Reinicie o Windows.

#

# Instalando o WSL no Windows

Execute como Admnistrador o ***Prompt de Comando***.

Digite o seguinte comando para **Instalar o WSL no Windows (Windows Subsystem for Linux)**:

`wsl --install -d Ubuntu-22.04`

Após a instalação reinicie o Windows.

#

**Erro: WslRegisterDistribution failed with error: 0x80370102**

Esse erro é exibido caso sua máquina não suporte o WSL2. Nesse caso será necessário instalar o WSL1.

Digite o seguinte comando para forçar a instalação do WSL1:

`Dism /online /Enable-Feature /FeatureName:Microsoft-Windows-Subsystem-Linux /All`

`wsl --set-default-version 1`

#

# Acessando o Ubuntu no Windows ( WSL )

Acesse o menu Iniciar e escolha a opção *Ubuntu* para exibir o prompt de comandos do WSL:

Primeiramente, digite os seguintes comandos para atualizar o seu Ubuntu:

`sudo apt update`

`sudo apt upgrade`

#

# Instalando o MEGA CMD no Ubuntu ( Backup )

Digite o seguinte comando para baixar e instalar o *MEGA CMD* no Ubuntu:

`wget https://mega.nz/linux/repo/xUbuntu_22.04/amd64/megacmd-xUbuntu_22.04_amd64.deb`

`sudo apt install ./megacmd-xUbuntu_22.04_amd64.deb`

#

# Instalando o Toluca Store Desktop no Ubuntu ( PDV )

Digite o seguinte comando para baixar o *Toluca Store Desktop* no Ubuntu:

`wget --content-disposition https://go.toluca.com.br/desktop-ubuntu`

`sudo apt install ./tolucastore-desktop_amd64.deb`

#

# Baixe os atalhos para a área de trabalho do Windows:

[Toluca Store Desktop](https://dl.dropboxusercontent.com/scl/fi/h85lckuu63kgfcc2di9bv/Toluca-Store-Desktop.moba?rlkey=hm4mm1jwkm0kwaj4bmojplh2x&dl=1)

[Toluca Store PDV](https://dl.dropboxusercontent.com/scl/fi/4kj76yd9kp65k31mx3z07/Toluca-Store-PDV.moba?rlkey=ahrs8ow2wz0whcdhofm8k44xr&dl=1)

[Toluca Store Bot](https://www.dropbox.com/scl/fi/kyw9o3jhsnl3qxvtk6g7n/Toluca-Store-Bot.moba?rlkey=jbfb8sz9f2qy2yz3p4i232u9g&dl=1)
