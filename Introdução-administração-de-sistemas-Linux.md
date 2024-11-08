
# Introducão

Esse material apresenta os principais comandos para utilização do sistema operacional Linux pela linha de comando. Ele foi criado para servir como um roteiro de estudo em laboratório. 

O material é focado na distribuição Ubuntu Linux, mas a maioria dos comandos deve funciona para também para demais distribuições.

Comandos que contêm o símbolo # na frente, devem ser executados como usuário administrador (root).
Utilize o comando "sudo su" para virar root.

Utilize o comando "man" para ler o manual de um comando, caso tenha dúvidas sobre seu funcionamento. Exemplo:

`man chmod`

IMPORTANTE: esse roteiro de atividades foi pensando para ser executado tanto por alunos no laboratório de forma presencial, quanto para alunos remotos/on-line, neste caso utilizado uma máquina virtual na nuvem. Por isso, o roteiro vai ter algumas marcações em **ON-LINE** para diferenciar o que muda para quem estiver trabalhando de casa.

# Roteiro

Acessando a máquina Linux:

**ON-LINE:** Para quem estiver trabalhando remotamente, é necessário se conectar a um servidor remoto via SSH antes de começar.

Quem estiver no modelo presencial, basta abrir um terminal e começar.

## Configuração Básica

### 1. Verificar a distribuição e versão do sistema operacional:

<pre>
lsb_release -a
</pre>

### 2. Verificar a versão do kernel do sistema operacional:

<pre>
uname -a
</pre>

### 3. Verificar o nome do computador:

<pre>
hostname
hostname -f
</pre>

### 4. Alterar o nome do computador:

Para versões atuais do Ubuntu (16.04 ou mais novos):

<pre>
# hostnamectl set-hostname example_hostname
</pre>

Para versões anteriores:

<pre>
# echo "exemplo" > /etc/hostname
# hostname -F /etc/hostname
</pre>


## Diagnóstico do sistema

### 5. Verificar a utilização de memória:

<pre>
free -m
</pre>

### 6. Monitorar a utilização de CPU, memória e processos em execução:

<pre>
top
</pre>

Pressione 'q' para sair do comando.

### 7. Listar todos os processos em execução

<pre>
ps auxf
</pre>

### 8. Matar um processo

ON-LINE: pular esse item para não matar processos dos colegas

<pre>
kill -9 PID
</pre>

Onde PID é o número identificador do processo.

### 9. Monitorar o uso de I/O:

<pre>
vmstat 1 20
</pre>

### 10. Verificar utilização de espaço em disco de cada partição:

<pre>
df -h
</pre>

### 11. Listar arquivos abertos e os processos que estão usando os arquivos:

<pre>
lsof
</pre>

Obs: para comandos que possuem um saída muito longa, pode-se utilizar um "pipe" seguido do comando more.

<pre>
lsof | more
</pre>

## Diagnóstico de rede

### 12. Verificar conectividade de rede

<pre>
ping -c 4 www.google.com
</pre>

### 13. Verificar endereço IP da interface de rede:

<pre>
# ifconfig
</pre>

ou

<pre>
ip address
</pre>

### 14. Listar todos os computadores ligados na rede local

<pre>
# nmap -sP 10.32.143.0/24
</pre>

## Gerenciamento de arquivos

### 15. Listar arquivos do diretório local:

<pre>
ls -l
</pre>

### 16. Listar arquivos e diretórios ocultos:

Diretórios ocultos no Linux possuem um . no inicio do nome.

<pre>
ls -la
</pre>

### 17. Criar um diretório:

<pre>
mkdir diretorio
</pre>

### 18. Entrar em um diretório:

<pre>
cd diretorio
</pre>

### 19. Criar um arquivo vazio:

<pre>
touch arquivo.txt
</pre>

### 20. Adicionar conteúdo a um arquivo usando o cat:

<pre>
cat > arquivo.txt
</pre>

exemplo de conteúdo

CONTROL+D

### 21. Adicionar uma linha ao final do arquivo:

<pre>
echo "exemplo linha" >> arquivo.txt
</pre>

### 22. Verificar o conteúdo de um arquivo:

<pre>
cat arquivo.txt
</pre>

### 23. Criar um link simbólico:

<pre>
ln -s /etc/hosts arquivo2.txt
ls -l
cat arquivo2.txt
</pre>

### 24. Apagar um arquivo:

<pre>
rm arquivo.txt
</pre>

### 25. Apagar um diretório:

<pre>
rm -rf diretorio
</pre>

## Trabalhando com servidores remotos

### 26. Conectar via SSH a um computador remoto

ON-LINE: pular esse item.

Logar em um computador remoto via SSH.

Obs: escolher o endereço IP de uma das máquinas do laboratório.

<pre>
ssh labredes@10.32.143.132
</pre>

Deslogar do computador:

<pre>
exit
</pre>

### 27. Copiar arquivos para um computador remoto:

ON-LINE: pular esse item.

No computador local, executar o comando scp

<pre>
scp local.txt labredes@ip-da-maquinaremota:~/
</pre>

O arquivo local.txt será copiado da máquina local para o diretório home (~/) da máquina remota

### 28. Copiar um diretório para um computador remoto:

ON-LINE: pular esse item.

<pre>
scp -r diretorio labredes@ip-da-maquinaremota:~/
</pre>

## Gerenciamento de pacotes:

### 29. Atualizar base de dados de pacotes:

<pre>
# apt-get update
</pre>

### 30. Buscar por um pacote através do nome ou parte do nome:

<pre>
apt-cache search htop
</pre>

### 31. Instalar um pacote:

<pre>
# apt-get install htop
</pre>

<pre>
htop
</pre>

### 32. Desinstalar um pacote:

<pre>
# apt-get remove htop
</pre>

## Trabalhando com Shell Scripts

### 33. Editando arquivos em modo texto:

As principais opções são nano (mais fácil) e vim.

<pre>
nano -w teste.sh
</pre>

ou

<pre>
vim teste.sh
</pre>

Obs: para sair do vim, pressione ESC, depois :!q para sair sem salvar ou :wq para sair salvando as modificações.

### 34. Criar seu primeiro script:

Criar um arquivo teste.sh e adicionar o seguinte conteúdo:

<pre>
#!/bin/bash
 
echo "Hello world"
</pre>

### 35. Dar permissão de execução para o script:

<pre>
chmod u+x teste.sh
</pre>

### 36. Executar o script:

<pre>
./teste.sh
</pre>

### 37. Obter a saída de um arquivo dentro do script:

<pre>
#!/bin/bash
        
x=`ls -1`
echo "Os arquivos deste diretorio sao:"
echo $x
</pre>


### 38. Obter o retorno de um comando executado:

O comando normalmente retorna zero se foi executado com sucesso ou 1 se ocorreu um erro.

<pre>
#!/bin/bash
        
date
echo $?
</pre>

### 39. Utilizar if/else:

<pre>
#!/bin/bash
        
x=1

if [ $x -eq 0 ]
then
    echo "OK"
else
    echo "Erro"
fi
</pre>

### 40. Utilizar laço for:

<pre>
#!/bin/bash

for i in `seq 1 10`
do
    echo "Hello $i"
done
</pre>


<pre>
#!/bin/bash

echo "Lista de arquivos:"
for i in `ls -1`
do
    echo "arquivo: $i"
done
</pre>
