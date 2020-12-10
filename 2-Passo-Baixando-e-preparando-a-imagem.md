Aqui vou tentar organizar as informações relevantes em relação ao projeto## 2- Segunda parte Baixando e preparando a imagem

Certo agora vamos baixar a iso do sistema que vamos usar, no caso é o [Debian netinst] (https://www.debian.org/CD/netinst/), é uma versão reduzida do debian e devemos baixar a versao i386 (x32) ate a presente data esta nesta versão debian-8.6.0-i386-netinst.iso. Neste [link] (https://cdimage.debian.org/debian-cd/8.6.0/i386/iso-cd/) possui todas as versões da iso.

Agora com a iso baixada e o qemu instalado eu vou seguir os passo que utilizei para criar a imagem no Windows, caso esteja usando o Linux para criar a imagem é so adaptar para seu sistema.

Vamos criar a imagem agora para rodar o sistema, abra o CMD e entre na pasta do qemu _C:\Program Files\qemu_ e para criar a imagem use este comando:
obs: no caso do linux somente rodando o comando qemu-img ele ja chama o programa sem a necessidade de entrar na pasta.

**qemu-img.exe create -f qcow2 C:\debian.img 1500M**


**Explicando:**

-qemu-img.exe: É o programa usado para criar a imagem.

-create: Pedindo para criar.

-f: É o formato usado para a imagem.

-C:\debian.img :É o local e o nome que vai ser criado a imagem.

-1500M: É o tamanho que vai ser criado a imagem e neste caso achei que este tamanho esta perfeito.

------