
# Introducão

Esse material é focado na distribuição Ubuntu Linux. Os comandos em outras distribuições podem ser um pouco diferentes, mas a ideia é a mesma.

Comandos que contêm o símbolo # na frente, devem ser executados como usuário administrador (root).
Utilize o comando "sudo su" para virar root.

Utilize o comando "man" para ler o manual de um comando, caso tenha dúvidas sobre seu funcionamento. Exemplo:

`man chmod`

Entrega:

Submeter via Moodle um arquivo contendo a saída dos comandos (basta copiar/colar do terminal).

IMPORTANTE: nesse semestre teremos tanto alunos de forma on-line quanto presencial executando a mesma atividade. Por isso, o roteiro vai ter algumas marcações em VERMELHO para diferenciar o que muda para quem estiver trabalhando de casa.

0. Acessando a máquina Linux:

ON-LINE: Para quem estiver trabalhando remotamente, é necessário se conectar a um servidor remoto via SSH. Caso esteja usando Windows, consultar as instruções de acesso via PuTTY disponibilizadas no Moodle. Caso esteja usando Linux ou MAC, abrir um terminal e executar os seguintes comandos:

chmod 400 infrati2021.pem

ssh -i "infrati2021.pem" ubuntu@54.198.0.23
Quem estiver no modelo presencial, basta abrir um terminal e pular para o próximo passo.

Configuração Básica

1. Verificar a versão do sistema operacional:

lsb_release -a

2. Verificar o nome do computador:

hostname
hostname -f

3. Alterar o nome do computador:

Para versões atuais do Ubuntu (16.04 ou mais novos):

# hostnamectl set-hostname example_hostname

Para versões anteriores:

# echo "exemplo" > /etc/hostname
# hostname -F /etc/hostname


Diagnóstico do sistema

4. Verificar a utilização de memória:

free -m

5. Monitorar a utilização de CPU, memória e processos em execução:

top

6. Listar todos os processos em execução

ps auxf

7. Matar um processo

ON-LINE: pular esse item para não matar processos dos colegas

kill -9 PID

Onde PID é o número identificador do processo.

8. Monitorar o uso de I/O:

vmstat 1 20

9. Verificar utilização de espaço em disco de cada partição:

df -h

10. Listar arquivos abertos e os processos que estão usando os arquivos:

lsof
lsof | more

Diagnóstico de rede

11. Verificar conectividade de rede

ping -c 4 www.google.com

12. Verificar endereço IP da interface de rede:

ifconfig

Gerenciamento de arquivos

13. Listar arquivos do diretório local:

ls -l

14. Listar arquivos e diretórios ocultos:

Diretórios ocultos no Linux possuem um . no inicio do nome.

ls -la

15. Criar um diretório:

mkdir diretorio

16. Entrar em um diretório:

cd diretorio

17. Criar um arquivo vazio:

touch arquivo.txt

18. Adicionar conteúdo a um arquivo usando o cat:

cat > arquivo.txt

exemplo de conteúdo

CONTROL+D

19. Adicionar uma linha ao final do arquivo:

echo "exemplo linha" >> arquivo.txt

20. Verificar o conteúdo de um arquivo:

cat arquivo.txt

21. Criar um link simbólico:

ln -s /etc/hosts arquivo2.txt

ls -l

cat arquivo2.txt

22. Apagar um arquivo:

rm arquivo.txt

23. Apagar um diretório:

rm -rf diretorio

24. Conectar via SSH a um computador remoto


ON-LINE: pular esse item

Logar em um computador remoto via SSH.

ssh labredes@10.32.143.132

Deslogar do computador:

exit

25. Copiar arquivos para um computador remoto:

ON-LINE: pular esse item

No computador local, executar o comando scp

scp local.txt labredes@ip-da-maquinaremota:~/

O arquivo local.txt será copiado da máquina local para o diretório home (~/) da máquina remota

26. Copiar um diretório para um computador remoto:

ON-LINE: pular esse item

scp -r diretorio labredes@ip-da-maquinaremota:~/

Gerenciamento de pacotes:

27. Atualizar base de dados de pacotes:

# apt-get update

28. Buscar por um pacote através do nome ou parte do nome:

apt-cache search htop

29. Instalar um pacote:

# apt-get install htop

htop

30. Desinstalar um pacote:

# apt-get remove htop

Trabalhando com Shell Scripts

31. Editando arquivos em modo texto:

As principais opções são nano (mais fácil) e vim.

nano -w teste.sh

ou

vim teste.sh

Obs: para sair do vim, pressione ESC, depois :!q

32. Criar seu primeiro script:

Adicionar o seguinte conteúdo:

1
2
3
#!/bin/bash
 
echo "Hello world"
33. Dar permissão de execução para o script:

chmod u+x teste.sh

34. Executar o script:

./teste.sh

35. Obter a saída de um arquivo dentro do script:

1
2
3
4
5
6
#!/bin/bash
        
x=`ls -1`
echo "Os arquivos deste diretorio sao:"
echo $x
 


36. Obter o retorno de um comando executado:

O comando normalmente retorna zero se foi executado com sucesso ou 1 se ocorreu um erro.

1
2
3
4
#!/bin/bash
        
date
echo $?


37. Utilizar if/else:

1
2
3
4
5
6
7
8
9
10
#!/bin/bash
        
x=1
 
if [ $x -eq 0 ]
then
    echo "OK"
else
    echo "Erro"
fi 
38. Utilizar laço for:

1
2
3
4
5
6
7
8
9
10
11
12
13
14
#!/bin/bash
 
for i in `seq 1 10`
do
    echo "Hello $i"
done
 
echo "Lista de arquivos:"
for i in `ls -1`
do
    echo "arquivo: $i"
done
