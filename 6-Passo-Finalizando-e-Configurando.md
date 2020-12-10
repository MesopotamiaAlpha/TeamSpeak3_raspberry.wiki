## 6- Sexta parte Terminando a configuração

Agora vamos configurar o restante das portas de uso do Teamspeak, o servidor usa as seguintes portas:
voz udp 9055
arquivo  tcp 30033
query tcp 10011

E agora no momento de iniciar o servidor vamos ter que dizer para o Teamspeak usar estas portas por fato de caso você colocar mais de um servidor no seu raspberry você vai precisar direcionar para outras portas, mas caso queira ficar somente com as portas padrão nao tem necessidade de mudar as portas.

Esta parte pode ficar um pouco complicado mas como o servidor precisa de 3 portas para usar todas as funcionalidades nós precisamos iniciar a nossa maquina virtual com redir para 3 portas tirando a de ssh caso queira usar.
Entao vamos usar este comando para iniciar a nossa maquina virtual: 

**qemu-system-i386 -cpu SandyBridge -hda debian.img -m 80 -smp 1 -redir tcp:9022::22 -redir udp:9055::9987 -redir tcp:30035::30035 -redir tcp:10015::10015**

**Explicando**

-qemu-system-i386: É o programa para iniciar a maquina virtual.

-cpu: O tipo de cpu que vai ser usada.

-hda: Aqui é onde esta a imagem que criamos e ele vai simular um hd apartir da imagem.

-m: É a quantidade de memoria que vai ser alocada para cada maquina virtual, no caso eu optei por 80 megas e gostei.

-smp: Ainda nao sei XD</p>

**redir: Agora vamos para as portas, preciso de 3 portas para a voz,arquivo e query então adicinei as 3 mais a ssh.**

Obs: Caso tenha certeza que esta correto você pode iniciar a maquina com a opção --nographic para nao aparecer a tela do qemu.

E agora dentro da sua maquina virtual você vai iniciar o Teamspeak e pedindo para que ele use as portas que você abriu, assim você vai conseguir usar todas as portas de forma normal:

**./ts3server_minimal_runscript.sh filetransfer_ip=0.0.0.0 filetransfer_port=30035 query_ip=0.0.0.0 query_port=10015**

Desta forma quando alguem for upar algum arquivo no seu servidor ou fazer alguma query o proprio TS vai direcionar para a porta que você pediu.