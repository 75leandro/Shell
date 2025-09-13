# Acesso Remoto P_1
## Testando pacate instalado
>  dpkg-query -l | grep -i openssh-server

### Comandos 

> Script de configuração do ssh. ==> " nano /etc/ssh/ssh_config "....

>ssh -V ... Versão instalada

> systemctl status sshd ... Vereficação da execução do serviço 

> systemctl stop ssh ... Para o serviço...

> systemctl start ssh... Inicia o serviço

> systemctl restart ssh ... Reinicia o serviço

> ip addr show ... Dedmonstra o endereço IP

#### Acesso 

> ssh hoher534@10.0.11.128 ... Nome da máquina seguido do número do endereço do servidor
Ou:
> ssh 10.0.11.128 -l hoher534 ... Acessa a maquina do usuário informado...

> ssh  -X hoher534@10.0.11.128 ... Exporta o  ambiente para interação com programas na maquina

##### Criando chave SSH

> ssh-k

>sh-keygen -f /home/leandro/.ssh/known_hosts -R [localhost]:3000

###### Consulta gpt

Analise a seguinte frase : Failed to restart sshd.service: Unit sshd.service not found. avalie a possivel causa e apresente  a solução  de forma tecnica demonstrando e descrevevndo o passo a passo das devidas correções feitas para rodar o programa ssh

###### ssh -R PORTA:destino:porta servidor "-R ==> Remoto

> Terminal 1

leandro@leandro:~$ ssh -R 3000:127.0.0.1:22 hoher534@hoher534-X102BA
hoher534@hoher534-x102ba's password: 

Last login: Tue Aug 26 22:46:58 2025 from 10.0.11.170
hoher534@hoher534-X102BA:~$ 

> Terminal 2

leandro@leandro:~$ ssh -X hoher534@10.0.11.128
hoher534@10.0.11.128's password: 

Last login: Tue Aug 26 21:17:07 2025 from 10.0.11.170
hoher534@hoher534-X102BA:~$ 
sair
Connection to 10.0.11.128 closed.
leandro@leandro:~$ ssh -X hoher534@10.0.11.128
hoher534@10.0.11.128's password: 

Last login: Tue Aug 26 22:46:18 2025 from 10.0.11.170


hoher534@hoher534-X102BA:~$ ss -ntpl | grep 3000
LISTEN 0      128        127.0.0.1:3000      0.0.0.0:*          
LISTEN 0      128            [::1]:3000         [::]:*

hoher534@hoher534-X102BA:~$ ssh -p 3000 leandro@localhost
The authenticity of host '[localhost]:3000 ([127.0.0.1]:3000)' can't be established.
ED25519 key fingerprint is SHA256:qucQ2NknsVJJWHb18qUC20BmAdA7x6XDyNFNGCOHoLU.
This host key is known by the following other names/addresses:
    ~/.ssh/known_hosts:2: [hashed name]
    ~/.ssh/known_hosts:5: [hashed name]
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '[localhost]:3000' (ED25519) to the list of known hosts.
leandro@localhost's password: 
Connection closed by 127.0.0.1 port 3000
hoher534@hoher534-X102BA:~$ ssh -p 3000 leandro@10.0.11.170
ssh: connect to host 10.0.11.170 port 3000: Connection refused
hoher534@hoher534-X102BA:~$ ssh -p 3000 leandro@10.0.11.255
ssh: connect to host 10.0.11.255 port 3000: Network is unreachable
hoher534@hoher534-X102BA:~$ ss -ntpl | grep 3000
LISTEN 0      128        127.0.0.1:3000      0.0.0.0:*          
LISTEN 0      128            [::1]:3000         [::]:*   

OBS: 2ª Tentativa... Resultou em exito!!!

hoher534@hoher534-X102BA:~$ ssh -p 3000 leandro@localhost
leandro@localhost's password: 

Manutenção de Segurança Expandida para Applications não está ativa.

1 a atualização pode ser aplicada imediatamente.
Para ver as actualizações adicionais corre o comando: apt list --upgradable

Ativar ESM Apps para poder receber possiveis futuras atualizações de segurança.
Consulte https://ubuntu.com/esm ou execute: sudo pro status


Last login: Tue Aug 26 20:40:57 2025 from 10.0.11.128

> ss -ntpl | grep 3000 .... Filtra a lista de todas as portas que estão abertas .... 'Listen' Escutando....

###### ssh -L PORTA:destino:porta servidor "-L ==> Local"

> ssh -L 8000:localhost:80 hoher534@10.0.11.128

###### Virtualização

> OBS: Devido a incompátibilidade de Hardware de Ambas as Maquinas disponíveis  no momento, é importante ressaltar que assim que possível, já com Máquina devidamente  dentro dos requisítos minímos, sejafeia a  revisão  das Aulas: 30 e 31 referentes a "Virtualização" e demais procedimentos para a instalação e uso devidamenete corretos...

###### Configuração de Rede

> ip l / ip link.... Demonstra o nome da Interface da Máquina.

Obs: Loopback => Interface que representa o nome  da maquína...
     Enps0 => Rede cabeada...
    (Mac Adrress, Endereço  da placa de rede) link/ether => 52:54:f2:60:92 ....
    inet =>10.0.11.170/24 ... Endereço  IP/ Mascara de Rede...
    brd => Broadcast 10.0.11.255...

    > ping -c 3 1.1.1.1 .... Teste de conectividade de rede.... ou:
    > ping -c 4 8.8.8.8

    > ip route => Demostra as rotas definidas... link src => a própria maquína...


> ping 0.0.0.0 teste o envio de pacotes para a própria maquina...

> comando para colorir o programa ip => ip -c a.... Display colorido...

> iw dev wlp1s0 scan | grep SSID > Demonstra todas as redes ao alcance  da maquína...

> nmtui => network manager .... 

###### systemd

> systemd-analyze => Demonstra o processo de Boot....

> systemd-analyze blame => Lista todos os processos....

> systemctl status => 

> w => Demostra usúarios logados na sessão...

> systemctl status ssh => Demonstra  a condição do serviço...

> systemctl stop ssh => Interrompe o serviço 'standby'...

> systemctl start ssh => Reinicia o serviço...

> systemctl --failed => Demostra as falhas do processo

> journalctl -xe => Demonstra estado de falha do processo...

> journalctl -b -u casper-md5check.service => 
-------------------------------------------------------
_Gestão de serviços...

> systemctl is-enabled ssh => Retorna a condição do programa...

> systemctl disable ssh.service --now => Interrompe o serviço até a próxima sessão... 

> systemctl enable ssh.service =>

> systemctl enable ssh.service --now => Habilita o serviço nesta e nas próximas sessoẽs...

> systemctl mask ssh.service => Mascara o serviço "Esconde"

> systemctl unmask ssh.service => Desmascara o serviço "Disponibiliza"

> systemctl cat ssh.service => Demostra o arquivo de configuração do serviço...

> systemctl get-default => Demostra qual o alvo padrão 'ambiente gráfico'....

> systemctl isolate multi-user.target => Isola o ambiente gráfico " Uso para manutenção quando o ambiente gráfico nao responde"...

> systemctl set-default multi-user.target => Define que o ambiente gráfico não será inicíado no próxima sessão...

> systemctl set-default graphical.target => Restaura o ambiente gráfico....


> systemctl list-units -t services => Lista todos os serviços que estão  carregados...

> 


 -b => Informações de log do boot atual...

> journalctl -xe => Log de erros...

> journalctl -f => Segue o serviço em andamento...

###### Boot 

> fdisk/dev/sda => Configura e cria partições...

###### Chave Gpg

> gpg --gen-key ... Gera par de chaves criptografadas....

> gpg --list-keys.... Demostra a lista de chaves disponíveis...

> gpg --list--secret-keys

* Pesquisa de chaves no servidor:

> gpg --keyserver keyserver.ubuntu.com --search-keys leandro

> 
> 