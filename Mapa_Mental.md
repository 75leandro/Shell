


# Anotações Mapa_Mental_Shell_Bash

> Referência de pesquisa de material em video 'youtube'

- Leandro Ramos.

- Vim:
   • Grupylango - Vim - mais que um editor - co...  
   • How to Do 90% of What Plugins Do (With Jus...  

> Comandos Navegação Diretorios...
ls -la ... Lista todos os arquivos existentes incluindo os ocultos!

ls -lrt ... Lista por ordemde criação do mais velho para o mais novo...

> Ex: Multiplos diretórios...

ls / /boot/ ... Lista multiplos diretórios no caso 'barra' e 'boot', ao mesmo tempo...

> Copiar arquivos  de  diretorios distantes...

cp /boot/virtualarqui-098_blablabla .  "." Ponto referência o local atual... para onde a cópia será enviada: exemplo /home/leandro/documentos.

> Percorrer e pesquisar arquivos grandes...

less /etc/passwd ... Abre o arquivo para visualização...
/"Termo" ...  Pesquisa e localiza a ocorrênncia do mesmo....

> Filtrando conteudo...

grep lean /etc/passwd ... Demostra a linha que consta o termo procurado...

Ou, usando o redirecionamento com 'pipe'...

cat /etc/passwd | grep lean ... Apresenta o mesmo resultado...
==> Saída de 'cat'  para  ==> Entrada 'pipe'....

> Procura direcionada...

find / -name leandro ... Retorna algumas permissões  negadas ERRO.

Ou redirecionando saídas de erro... 

"Saídas padrão" 0 true, 1 false, 2 error

find / -name leandro 2>/dev/null ... Filtradas e direcionadas para o nada...

Ou:

find / 2>/dev/null | grep leandro

> Redirecionando a saída para:

find / 2>erros | grep leandro...
Obs:
Criára o arquivo 'erros' e direcionara o  conteúdo para o mesmo...

Ou:

find . "." busca no local corrente.

find . > arquivo ... redirecionamento da saída para: "arquivo"...
(less arquivo) => saída de dados...

> Redirecionamento " Direto"

cat /etc/passwd >>erros ... (Redireciona e adiciona o novo conteúdo ao final do arquivo)... Leitura:(less erros)...

Ou:

> Númerando as linhas:

cat -n /etc/passwd ... Númera as linhas de saída do arquivo...

> Contador de palavras e linhas:

wc /etc/passwd ... Conta linhas, palavras e letras...

wc -l /etc/passwd ... Conta apenas linhas.

>  Tamanho da ocupação do processo:

du -shc /*

> Espaço dentro do diretório 'x'

du -shc /var/log/*
         "x"

Verificando a gravação de  log:

*less syslog

grep rsyslog syslog

> Parar o servidor de log

systemctl stop rsyslog.service

> Continuar o servidor log

systemctl stpart rsyslog.log

> Ultimas linhas do log

tail syslog

> Acompanhamento do sistema full-time
 
tail -f syslog

## Módulos Kernel

> lsmod  => Demostra os modulos carregados no momentos da execução do processo...

> lsmod |wc -l => Demonstra o número de módulos carslbr46464av   

regados...

> less /proc/mo


dules => Demostra oo módulos de forma  técnica com o  endereçamento  em binário...

> cat /proc/filesystems => Demostra os módulos que estão disponíveis para comunicação 






direta com o kernel...

> modprobe vfat => Carrega o módulo responsável pela a leitura e comunicação dos arquivos fat32....

> modprobe -r  vfat => Carrega o módulo no para execução no  kernel...

> rmmod vfat => Descarrega  o  módulo...

> modinfo vfat |less => Demonstra a informação do  módulo alvo...

> cd /lib/modules/6.8.0.-71-generic/ => Demostra todos os módulos carregados por padrão no kernel...

brave -f /var/log/syslog => Panorama da execução em tempo real...

> lspci -nnk => Demosntra os modulos de rede em uso...

### Usuários e Grupos

> which  Interpretador de comandos  que demostra o caminho ou local do comando pesquisado....

> file Demostra o tipo de arquivo selecionado...

> vipw Editar o script de usuŕios

> 'Editor' /etc/group/ Demostra os usuários logados

> 'Editor' /etc/gshadow/ Edita permissões : Cria e remove Usuários e senhas....


#### Leitura de Arquivos
> Permissão  octal

r w x
4 2 1  

> ls -l /dev/sda* Mostra todo o bloco de arquivos exixtentes

> chmod 777 => Habilita todas as permissões do arquivo...

##### Processador CPU

> Ghz -> Instruções...
Obs: 1x/seg (k 1000, Mega 1.000.000, Giga 1 Bilhão)... ou 1 Ghz, Velocidade de processamento = 1 Bilhão de instruções por segundo....
###### Gerenciamento de processo

> ps -ef | grep "Programa" brave-browser --incognito... Demostrara quantidade e núnero da sessão que estiverem rodadnodo no terminal...

> sleep 300 ... Processo rodando tempo de  300 segundos
> Ctrl C ... Encerra o processo...
> Ctrl Z ... Coloca o processo em plano na espera parado'standby'...
> jobs Processos associados ao termonal...
> fg 'four  ground' continua a execução do processo...
> bg 'back ground' coloca o processo em 2° plano...
> sleep 400 & ... Novo processo em execução no terminal...

Obs: Capiturando o processo...
> fg 2 ... destaca o processo...
> Ctrl z ... para o processo...
> bg 2 ... retoma o processo...

Obs: Encerrando o processo...
> kill -l ..... Demostra a lista de sinais para serem enviados....

> pstree |less ... Demostra o desenho de arvore do processo...

> pkill "Nome processo".... Encerra todos os processos de uma uníca vez...

> pkill -u "Nome Usuário"... Encerra processos do usuario logado...

> killall... Mesma função pkill...

###### TOP

> top -p "n° processo'... Demostra a condição do processo...

> Tecla '1' ... Nº de núcleos de procesamento...
>  T, M, Z, Direcional .... COnfiguraçãodo Top ... Shift W ... Grava  setup.









