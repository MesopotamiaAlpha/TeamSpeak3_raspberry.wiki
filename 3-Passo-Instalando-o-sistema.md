## 3- Terceira parte Instalando o sistema
Agora continuando dentro da pasta do quemu use este comando no CMD para iniciar a maquina e instalar o sistema:

**qemu-system-i386.exe -cpu SandyBridge -hda C:\debian.img -cdrom C:\debian-8.6.0-i386-netinst.iso -boot d -m 512 -smp 1**

**Explicando**:

-qemu-system-i386.exe: É o programa para iniciar a maquina virtual.

-cpu: É o tipo de cpu que vai ser usado e neste caso eu tive problemas com a arquitetura 486 proposta por outras pessoas, e pesquisando encontrei este SandyBridge no qual funcionou sem problemas.

-cdrom: É onde esta a iso do netinst.

-boot: Nao sei XD

-m: Aqui é a quantidade de memoria que vai ser alocada para esta maquina, por ser instalação recomendo que deixe 512 mesmo somente para ser mais rapidinho.

-smp não sei tambem XD

Após isto o qemu vai iniciar a sua imagem criada (debian.img) e instalar o sistema dentro dele, desta parte você pode seguir da forma que prefirir.

------