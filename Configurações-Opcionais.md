## Configuração que gostei do Conkyrc
background yes
use_xft yes
xftfont 123:size=8
xftalpha 0.1
update_interval 0.5
total_run_times 0
own_window yes
own_window_type normal
own_window_transparent yes
own_window_hints undecorated,below,sticky,skip_taskbar,skip_pager
double_buffer yes
minimum_size 250 5
maximum_width 400
draw_shades no
draw_outline no
draw_borders no
draw_graph_borders no
default_color gray
default_shade_color red
default_outline_color green
alignment bottom_right
gap_x 10
gap_y 10
no_buffers yes
uppercase no
cpu_avg_samples 2
net_avg_samples 1
override_utf8_locale no
use_spacer right

TEXT
${font Arial:size=20}${color Tan1}RPI3${color Ivory}Servidor

${voffset -90}
${color DimGray}
${font}
${font Arial:bold:size=10}${color Tan1}Sistema ${color DarkSlateGray} ${hr 2}
$font${color DimGray}$sysname $kernel $alignr $machine
Frequencia $alignr${freq_g cpu0}Ghz
Ligado $alignr${uptime}
Tipo de particao $alignr${fs_type}

${font Arial:bold:size=10}${color Tan1}CPU ${color DarkSlateGray}${hr 2}
$font${color DimGray}Temp: $alignr ${exec /opt/vc/bin/vcgencmd measure_temp | cut -c6-9} C
$font${color DimGray}CPU1  ${cpu cpu1}% ${cpubar cpu1}
CPU2  ${cpu cpu2}% ${cpubar cpu2}
CPU3  ${cpu cpu3}% ${cpubar cpu3}
CPU4  ${cpu cpu4}% ${cpubar cpu4}
${cpugraph DimGray DarkSlateGray} $color

${font Arial:bold:size=10}${color Tan1}MEMORIA ${color DarkSlateGray}${hr 2}
$font${color DimGray}MEM $alignc $mem / $memmax $alignr $memperc%
$membar
$font${color DimGray}SWAP $alignc $swap / $swapmax $alignr $swapperc%
$swapbar

${font Arial:bold:size=10}${color Tan1}HDD ${color DarkSlateGray}${hr 2}
$font${color DimGray}/home $alignc ${fs_used /home} / ${fs_size /home} $alignr ${fs_free_perc /home}%
${fs_bar /home}

${font Arial:bold:size=10}${color Tan1}PROCESSOS TOP ${color DarkSlateGray}${hr 2}
${color DimGray}$font${top_mem name 2}${alignr}${top mem 2} %
$font${top_mem name 3}${alignr}${top mem 3} %
$font${top_mem name 4}${alignr}${top mem 4} %
$font${top_mem name 5}${alignr}${top mem 5} %

${font Arial:bold:size=10}${color Tan2}REDE ${color DarkSlateGray}${hr 2}
$font${color DimGray}IP on wlan0 $alignr ${addr wlan0}

Down $alignr ${downspeed wlan0} kb/s
Up $alignr ${upspeed wlan0} kb/s

Downloaded: $alignr  ${totaldown wlan0}
Uploaded: $alignr  ${totalup wlan0}

***
## Desabilitando a tela de descanso 
Desabilitando a tela de descanso no raspberry
Abra o arquivo /etc/lightdm/lightdm.conf e adicione dentro de  [SeatDefaults] o comando:

[SeatDefaults]
xserver-command=X -s 0 -dpms
 
Edite sendo root o arquivo lightdm.conf caso contrario ele nao vai aceitar as mudanças.

***
## Para desabilitar o screensaver dentro da maquina virtual:

The easiest way is to add the parameter consoleblank=0 to your kernel command-line at boot-time.

Open /etc/default/grub in your favorite editor; you will need to use sudo (for vi, nano, etc.) or gksudo (for gedit, etc.).
Then add consoleblank=0 to the GRUB_CMDLINE_LINUX_DEFAULT=, parameter.
e.g. yours may say:
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash consoleblank=0"
Then run sudo update-grub, and reboot.

***
## Para deixar o grub iniciar o sistema automaticamente

Precisamos acessa-lo com um editor de texto como super usuário. Neste exemplo vou utilizar o Gedit para editar o arquivo do grub.

O arquivo de configuração do gerenciador de boot fica localizado na pasta /etc.

Clique aqui para saber mais SOBRE PASTAS E DIRETÓRIOS NO UBUNTU LINUX. 

O que temos que fazer é bem simples, abra o terminal, CTRL+ALT+T. O arquivo de configuração é o Grub. 

~$sudo gedit /etc/default/grub

Ao abrir o arquivo procure pela linha onde há a seguinte diretiva:

GRUB_DEFAULT=0

Agora troque o "0" por "5", sem aspas, como de fato está, ficando assim:

GRUB_DEFAULT=5

Agora utilize o menu do Gedit e salve a alteração. Feito isso, volte para o terminal, vamos atualizar o Grub. Digite o comando:

~$sudo update-grub

Está feito, inicialize o sistema e veja a alteração.

***
## Para colocar um script para rodar assim que o sistema é iniciado.

Caso queira colocar o script para iniciar automaticamente assim que o sistema começar a subir edite o arquivo /etc/profile, adicione o caminho do script no inicio deste arquivo

***
## Para logar automaticamente na maquina virtual
acesse este arquivo
etc/systemd/system/getty.target.wants/getty@tty1.service

mude a linha

  ExecStart=-/sbin/agetty --noclear %I $TERM
para

  ExecStart=-/sbin/agetty --noclear -a root %I $TERM
This just follows from the agetty manual page, which states, among other things:

-a, --autologin username

Log the specified user automatically in without asking for a login name and password. The -f username option is added to the /bin/login command line by default. The --login-options option changes this default behavior and then only \u is replaced by the username and no other option is added to the login command line.

***
Para conferir se a porta 9055 (porta usada para este projeto) está online use o netcat para pingar na porta UDP, nc -zuvv calbox.ddns.net 9055,na resposta vai mostrar se teve sucesso ou nao ao conectar a porta,verifiquei que caso a porta esteja fechada ele nao esta trazendo nenhum resultado.
E para verficar se a porta TCP esta funcionando use o comando -zvv e a porta

***
## Creditos ao novaspirit https://github.com/novaspirit/rpi_zram
# rpi_zram
script to enable zram for raspberry pi

Download the script and copy to /usr/bin/ folder
> sudo wget -O /usr/bin/zram.sh https://raw.githubusercontent.com/novaspirit/rpi_zram/master/zram.sh

make file executable
> sudo chmod +x /usr/bin/zram.sh

edit /etc/rc.local file to run script on boot
> sudo nano /etc/rc.local

add line before exit 0
> /usr/bin/zram.sh &
