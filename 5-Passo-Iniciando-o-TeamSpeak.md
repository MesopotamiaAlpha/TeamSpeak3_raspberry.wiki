## 5- Quinta parte Iniciando o Teamspeak

Bom agora que seu sistema ja esta rodando vamos baixar o Teamspeak dentro da maquina, no caso vamos baixar o Teamspeak Server versão 32 bits para Linux com o comando:

wget http://dl.4players.de/ts/releases/3.0.13.6/teamspeak3-server_linux_x86-3.0.13.6.tar.bz2

Depois disso vamos descompactar o Teamspeak:

**tar -jxvf teamspeak3-server_linux_x86-3.0.13.6.tar.bz2**

Vamos dar permissão total ao ts:

**sudo chmod 777 teamspeak3-server_linux_x86-3.0.13.6**
obs: se der erro de nao ser sudoer entre como root, execute o comando su e coloque a sua senha de root.

Certo depois disso vamos dentro da pasta do Teamspeak:

**cd teamspeak3-server_linux_x86-3.0.13.6**

E inicie o servidor, vou recomendar o script minimal por que mais para frente vai ter mais comando para usar todas as funcionalidades do servidor:

**./ts3server_minimal_runscript.sh**

E depois disso aguarde ele iniciar o servidor somente para você configurar ele de inici e registrar o token de server admin.
Obs: Para iniciar o servidor ele demora BASTANTE, leva em torno de 15-20 min somente para iniciar. Quando aparecer na tela que a palavra de Query onde mostra as portas utilizadas e etc o servidor ja terminou de levantar, caso contrario aguarde.

Depois de iniciado configure e finalize ele.
