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

