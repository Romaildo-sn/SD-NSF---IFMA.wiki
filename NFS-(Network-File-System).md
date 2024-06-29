# Considerações Iniciais

NFS (Network File System) sistema de arquivos distribuídos com protocolo, feito com base no RPC, com relacionamento client/server entre a máquina que possui um sistema de arquivo a ser distribuído e a máquina que aguarda o acesso a estes sistemas de arquivos. NFS, é útil para o compartilhamento de diretórios de arquivos entre múltiplos usuários em uma mesma rede. Não se tem burocracias como senhas ou comandos especiais para lembrar, os usuários trabalham como se o diretório estivesse em suas máquinas locais assim tendo um trabalho mais eficiente e rápido.  

Este projeto engloba as etapas abaixo discriminadas  
* Instalação (configuração[especificação] de máquina, sistema operacional e prints de instalação dos serviços explicando os passos).
* Montar Servidor/Cliente NFS
* Interligar uma partição entre cliente e servidor usando NFS
* Copiar arquivos de 1M, 10M, 50M, 100M, 1G, 5G e 10G e detalhar cada etapa (prints e informações de saída)
* Documentar os resultados.

# Maquina Server
## Configurações de Hardware (Máquina Virtual)
> Sistema Operacional: Ubuntu Server 24.04 LTS  
Processador: AMD Ryzen 5 5600H with Radeon Graphics 3.30 GHz  
RAM: 2 Gb  
Armazenamento: Sata 25Gb

## Instalação
> Para evitar problemas na implantação todos os comandos serão executados como _*superusuário*_; para tal vamos inicialmente utilizar a instrução ``sudo su``  
 Também utilizaremos previamente a instrução ``apt update && apt upgrade``, para garantira que o gerenciador de pacotes esteja atualizado.

 Agora Vamos iniciar instalando o pacote do NFS através do comando ``apt install nfs-kernel-server``  


<img src="https://github.com/Romaildo-sn/SD-NSF---IFMA/assets/173056802/2db0e653-7b30-4808-aa9e-1de2e478f934" width=75% >

## Configuração

Iniciaremos a configuração no Server criando uma pasta a ser compartilhada, no nosso caso vamos nomea-la de ``intranet`` pra melhor identificação; para tal utilizamos o comando ``mkdir /intranet``. 

Em seguida, acesse o arquivo de configuração do NFS para configurar o compartilhamento desses recursos.

vamos utilizar o edito nano e abri o arquivo /etc/exports:  ``nano /etc/exports``  
![image](https://github.com/Romaildo-sn/SD-NSF---IFMA/assets/173056802/e17d7f68-9a62-4077-af16-347a830e5ae0)  

Adicionaremos a linha com a instrução ``/intranet *(rw,sync,no_subtree_check,no_root_squash)``  
> nessa instrução estamos editando as permissões para o compartilhamento.  

![image](https://github.com/Romaildo-sn/SD-NSF---IFMA/assets/173056802/b4ee25d8-cd8d-4216-99fd-17e14bf17311)  

* Também vamos configurar as permissões editando as diretrizes do arquivo ``hosts.deny``.   vamos executar o comando ``nano /etc/hosts.deny``; com o arquivo aberto vamos inserir a linha:  
```
ALL: portmap, lockd, mountd, rquotad
```  

![image](https://github.com/Romaildo-sn/SD-NSF---IFMA/assets/173056802/5832d4c0-d613-445d-b82f-365926b0cf1a)  

Igualmente iremos a seguir, conceder as autorizações aos clientes específicos. Abrimos o arquivo ``hosts.allow`` utilizando o seguinte comando: ``sudo nano /etc/hosts.allow```, e utilizaremos a linha abaixo:  
```
192.168.0.0/24: portmap, lockd, mountd, rquotad
```
> Utilizando o IP 192.168.0.0 (range de ip da rede client) permitimos que todos os hosts dentro dessa faixa, tenho as permissões concedidas.  

![image](https://github.com/Romaildo-sn/SD-NSF---IFMA/assets/173056802/eab3271e-9314-4f0d-8c44-7e349f1ad94c)  

* Após a conclusão da configuração na máquina server, para que as alterações entre em vigor devemos reiniciar o serviço utilizaremos a instrução:
```
/etc/init.d/nfs-kernel-server restart
```

# Maquina Client
## Configuração de Hardware (Maquina Virtual)
> Sistema Operacional: Linux Mint  
Processador: AMD Ryzen 5 5600H with Radeon Graphics 3.30 GHz  
RAM: 3 Gb  
Armazenamento: Sata 15Gb

## Instalação
> Como de praxe, vamos garantir que o gerenciador de pacotes esteja atualizado rodando a instrução ``apt update && apt upgrade``<img src="https://github.com/Romaildo-sn/SD-NSF---IFMA/assets/173056802/aa87f15e-5e2e-4f90-a53e-47195f49d7bc" width=50%>

* Agora na máquina cliente vamos executar a instrução ``apt install nfs-common``, para instalação do NFS.
![image](https://github.com/Romaildo-sn/SD-NSF---IFMA/assets/173056802/6e5872a5-e953-41e3-b892-0765a024de7e)


## Configuração

Para tornar os compartilhamentos remotos disponíveis no cliente, precisamos montar os diretórios que queremos compartilhar no servidor em diretórios vazios no cliente.

Crie o diretório com o comando: ``mkdir /media/intranet``  

* Vamos efetuar um procedimento onde iremos adicionar o link do servidor no arquivo ``/etc/fstab`` para nosso caso é o IP: ``192.168.0.112``. Para adicionar utilizaremos a instrução: ``nano /etc/fstab``.  

![image](https://github.com/Romaildo-sn/SD-NSF---IFMA/assets/173056802/e8d44642-26bd-4062-85ed-314e9af18282)


* Após a criação podemos montar o diretório entre cliente e servidor utilizaremos a instrução:
```
mount 192.168.0.112:/intranet /media/intranet
```

* Podemos verificar se a montagem foi bem sucedida através do comando ``df -h``, constatando o compartilhamento montado.  

![image](https://github.com/Romaildo-sn/SD-NSF---IFMA/assets/173056802/762b5b19-6437-4801-a502-a5ad850c2d78)

> Podemos ainda efetuar o teste de gravação de arquivos e verificar o compartilhamento utilizando os respectivos comandos abaixo separadamente.  
``touch /media/intranet/arquivo.test``  
``ls -l /media/intranet/arquivo.test``