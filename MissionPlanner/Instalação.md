# Mission Planner

Documentação oficial: https://ardupilot.org/planner/

Demonstração de voo: https://youtu.be/Z7gT0sVJw84

## Como instalar no Linux
O tutorial de instalação no Linux Ubuntu está disponível no site oficial do Mission Planner. Deixo aqui o guia de instalação para distribuições baseadas no Arch Linux, em específico no EndeavourOS.

### Parte 1
### Instalação das dependências e do Mission Planner:
```
sudo pacman -Syu mono unzip wget git base-devel
```

* O comando atualiza o repositório do Arch/EndeavourOS e instala o Mono, necessário para abrir o executável, além de wget e unzip para baixar e desempacotar os binários.

* Para verificar se o comando funcionou rode ```mono --version```.

### Adicionar o usuário ao grupo de acessos das portas seriais:
```
sudo usermod -aG uucp $USER
```

* Esse comando permite que as portas USB sejam usadas para conectar o controlador de voo (após executar é necessário reiniciar o computador/notebook).

### Baixar e extrair a versão mais recente do Mission Planner:
```
mkdir -p ~/mission_planner
cd ~/mission_planner
wget https://firmware.ardupilot.org/Tools/MissionPlanner/MissionPlanner-latest.zip
unzip MissionPlanner-latest.zip
```
* Cria uma pasta dedicada na home, baixa o pacote oficial compilado diretamente dos servidores do ArduPilot e extrai todos os arquivos e DLLs necessários.

### Parte 2
Para testar missões autônomas sem precisar de um drone físico conectado, devemos instalar o ArduCopter SITL.

### Instalar as dependências Python e de compilação SITL:
```
sudo pacman -S python python-pip python-pyserial python-numpy python-scipy python-matplotlib
pip install --user MAVProxy pymavlink empy==3.3.4 pexpect future
```
* Instala as bibliotecas matemáticas e de comunicação MAVLink, fazendo a ponte entre o simulador físico do drone e a estação de controle.
* Para verificar rode `mavproxy.py --version`, deve retornar a versão instalada.

### Clonar o repositório do ArduPilot e inicializar os submódulos:
```
cd ~
git clone --recurse-submodules https://github.com/ArduPilot/ardupilot.git
cd ~/ardupilot
```
* Esse comando irá baixar o código-fonte completo do firmware ArduPilot junto com as bibliotecas internas de simulação de física.

### Parte 3
Para poder rodar o simulador, é necessário utilizar dois terminais ao mesmo tempo.

### Iniciar o simulador físico do drone:
```
cd ~/ardupilot/ArduCopter
../Tools/autotest/sim_vehicle.py -v ArduCopter --console --map
```
* O comando irá compilar e executar o firmware do drone em modo de simulação, definindo o tipo de veículo como multirrotor. Além disso irá abrir as portas TCP (5760/5762) para a conexão.

### Abrir o Mission Planner e conectar o simulador:
```
cd ~/mission_planner
mono MissionPlanner.exe
```
* Esse comando irá iniciar a interface gráfica completa. Para encerrar basta teclar Ctrl+C.

O simulador deve abrir a partir daqui, para conectar e rodar a simulação basta assistir ao início do vídeo tutorial onde ensino como simular o voo com o drone.

Uma observação interessante: É possível criar um container Docker com a imagem do Linux Ubuntu na versão pedida pela documentação oficial, e rodar o Mission Planner dentro desse container. Talvez isso dê mais trabalho do que seguir esse guia, mas vale a experiência.

**Autor:**

Diêgo S. Queiroz