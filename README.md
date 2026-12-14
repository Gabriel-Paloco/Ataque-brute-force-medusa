# Ataque-brute-force-medusa
Ataque de brute force com medusa dentro de um ambientecontrolado, utilizando o kali linux e o metasploitable

FORÇA BRUTA EM FTP:

1. Configuração da rede no VirtualBox
<img width="940" height="681" alt="img2" src="https://github.com/user-attachments/assets/7c8cb7da-bab7-4959-9633-09b0305a7905" />


A primeira etapa consiste em configurar a comunicação entre as máquinas virtuais.

No VirtualBox, foi selecionado o modo Placa de rede exclusiva de hospedeiro (Host-Only Adapter) para a máquina Kali Linux.

Esse modo permite que as máquinas virtuais se comuniquem por meio de uma rede privada criada pelo VirtualBox, sem precisar expor o laboratório diretamente à rede externa.

Objetivo: criar um ambiente isolado para realizar os testes de segurança.

2. Identificação do endereço IP da máquina-alvo
<img width="600" height="337" alt="imagem1" src="https://github.com/user-attachments/assets/e3170780-8c0a-460f-a97b-8f772a1c4025" />

Na máquina Metasploitable, foi executado o comando:
ifconfig


Esse comando permite visualizar as interfaces de rede e seus respectivos endereços IP.

Na saída apresentada, identificamos:
Informação	Resultado
Interface	eth0
Endereço IP	192.168.56.103
Máscara	255.255.255.0
MAC Address	08:00:27:b7:80:53

O endereço 192.168.56.103 é o endereço IP que será utilizado como destino nos testes realizados pelo Kali Linux.

Objetivo: identificar o endereço da máquina que será submetida à avaliação de segurança.

3. Teste de conectividade entre as máquinas
<img width="774" height="684" alt="img3" src="https://github.com/user-attachments/assets/69f235a2-a5bd-41f9-8c35-5eb2cac5953b" />

No Kali Linux, foi digitado o seguinte comando:
ping -c 3 192.168.56.103


O comando ping utiliza mensagens ICMP para verificar se existe comunicação com o endereço informado.

O parâmetro -c 3 determina que sejam enviados três pacotes.
<img width="797" height="844" alt="img4" src="https://github.com/user-attachments/assets/7c1eb2db-4280-4472-b81e-499638ff034b" />
– Comunicação confirmada
O resultado apresentado foi:
- 3 pacotes transmitidos.
- 3 pacotes recebidos.
- 0% de perda de pacotes.
Isso confirma que o Kali Linux consegue alcançar a máquina Metasploitable pela rede configurada.

Objetivo: confirmar que a máquina atacante consegue estabelecer comunicação com a máquina-alvo antes de iniciar os testes.

4. Identificação dos serviços e portas abertas com Nmap
<img width="802" height="863" alt="img5" src="https://github.com/user-attachments/assets/4983084e-8dc4-443e-ad46-0d1aba33f6f3" />

Após confirmar a conectividade, foi utilizada a ferramenta Nmap para identificar as portas abertas e descobrir quais serviços estavam sendo executados na máquina-alvo.

Comando utilizado:
nmap -sV -p 21,22,80,445,139 192.168.56.103


Entendendo os parâmetros:
- nmap: ferramenta de análise de rede.
- -sV: identifica as versões dos serviços.
- -p: especifica as portas que serão verificadas.
- 192.168.56.103: endereço IP do alvo.
O resultado identificou os seguintes serviços:
Porta	Serviço	Versão identificada
21	FTP	vsFTPd 2.3.4
22	SSH	OpenSSH 4.7p1
80	HTTP	Apache 2.2.8
139	NetBIOS	Samba 3.X–4.X
445	SMB	Samba 3.X–4.X

Análise: a porta 21, correspondente ao serviço FTP, está aberta e executando o vsFTPd 2.3.4.

Como o objetivo do trabalho é demonstrar um ataque de força bruta contra o serviço FTP, essa será a porta utilizada nas próximas etapas.

5. Primeiro contato com o serviço FTP
<img width="798" height="867" alt="img6" src="https://github.com/user-attachments/assets/555dc383-eb37-4476-a9f2-5cad16a8405e" />

Antes de iniciar o teste automatizado, foi realizada uma conexão manual com o serviço FTP utilizando:
ftp 192.168.56.103


A resposta apresentada foi:
Connected to 192.168.56.103.
220 (vsFTPd 2.3.4)
Name (192.168.56.103:kali):


Essa resposta demonstra que o serviço FTP está ativo e respondendo às solicitações de conexão.

O código 220 indica que o servidor está pronto para receber uma solicitação de autenticação.

Objetivo: verificar se o serviço FTP está acessível e preparado para receber tentativas de autenticação.

6. Criação da lista de usuários
<img width="793" height="870" alt="img7" src="https://github.com/user-attachments/assets/8a1f0710-dc24-4151-b838-5c1485359881" />

Nesta etapa, foi criada uma lista de possíveis nomes de usuários, que será utilizada pela ferramenta Medusa durante o teste de força bruta.

O comando apresentado foi:
echo -e 'admin\nmsfadmin\nuser\nroot' > users.txt


O comando utiliza echo -e para interpretar as quebras de linha e gravar os nomes em um arquivo chamado users.txt.

A lista contém quatro possíveis usuários:
- admin
- msfadmin
- user
- root
Objetivo: preparar um arquivo com diferentes possibilidades de nomes de usuários para o teste de autenticação.

7. Criação da lista de senhas
<img width="800" height="865" alt="img8" src="https://github.com/user-attachments/assets/eb3b1033-f8f8-4b69-a2dc-428c667c3dce" />

Em seguida, foi criada uma lista contendo possíveis senhas para o teste.

Comando apresentado:
echo -e 'password\n123456\nqwerty\nmsfadmin' > pass.txt


O arquivo pass.txt contém quatro possíveis senhas:
- password
- 123456
- qwerty
- msfadmin
Essas senhas serão utilizadas em conjunto com a lista de usuários criada anteriormente.

Objetivo: preparar uma lista de senhas que será testada automaticamente contra o serviço FTP.

8. Preparação do ataque com Medusa
<img width="798" height="865" alt="img9" src="https://github.com/user-attachments/assets/a6feb275-a4cd-442a-b6ce-27092c56695c" />

Nesta etapa, foi preparado o comando responsável por executar o teste de força bruta utilizando a ferramenta Medusa.

O comando exibido na imagem é:
medusa -h 192.168.56.103 -U user.txt -P pass.txt -M ftp -t 4


Entendendo os parâmetros:
Parâmetro	Função
medusa	Executa a ferramenta de auditoria de autenticação.
-h	Define o endereço IP do alvo.
-U	Informa o arquivo contendo os usuários.
-P	Informa o arquivo contendo as senhas.
-M ftp	Seleciona o módulo de autenticação FTP.
-t 4	Define quatro tarefas paralelas.

Objetivo: configurar a ferramenta para testar combinações de usuários e senhas no serviço FTP.

9. Execução do ataque de força bruta
<img width="794" height="783" alt="img10" src="https://github.com/user-attachments/assets/35ddb985-37cf-456c-83cf-becc20473fd3" />

Nesta etapa, o comando foi executado no Kali Linux.

A imagem mostra a execução:
medusa -h 192.168.56.103 -U user.txt -P pass.txt -M ftp -t 6


Observe que, na execução apresentada, foi utilizado -t 6, em vez de -t 4 da imagem anterior.

Isso significa que a ferramenta foi configurada para executar até seis tarefas paralelas.

Durante a execução, a Medusa realizou diversas tentativas de autenticação utilizando as combinações disponíveis nas listas de usuários e senhas.

Na saída do terminal, aparece o seguinte resultado:
ACCOUNT FOUND: [ftp]
Host: 192.168.56.103
User: msfadmin
Password: msfadmin
[SUCCESS]


Credenciais encontradas
Esse resultado demonstra que a ferramenta conseguiu identificar uma combinação válida de usuário e senha:
- Usuário: msfadmin
- Senha: msfadmin
Análise: o teste demonstrou que o serviço FTP aceita uma credencial fraca, presente na lista utilizada durante a auditoria.

A ferramenta identificou a combinação correta automaticamente, sem necessidade de realizar manualmente cada tentativa de autenticação.

10. Validação manual das credenciais encontradas
<img width="798" height="791" alt="img11" src="https://github.com/user-attachments/assets/5845c633-20ac-488a-8b3e-282e63bb1cd4" />

Após a identificação das credenciais pela Medusa, foi realizado um novo acesso manual ao serviço FTP para confirmar o resultado.

Primeiramente, foi executado:
ftp 192.168.56.103


Em seguida, foram informados os dados encontrados:
Name: msfadmin
Password: msfadmin


O servidor respondeu:
230 Login successful.
Remote system type is UNIX.
Using binary mode to transfer files.
ftp>


A mensagem 230 Login successful confirma que a autenticação foi realizada com sucesso.

O prompt ftp> indica que a sessão FTP está autenticada e pronta para receber comandos.

Objetivo: confirmar manualmente que as credenciais identificadas pela ferramenta Medusa são válidas.

11. Resultado final do experimento
Após a realização de todas as etapas, foi possível demonstrar, em laboratório, que:
1. As máquinas Kali Linux e Metasploitable estavam conectadas corretamente.
2. O endereço IP da máquina-alvo foi identificado.
3. O Nmap identificou o serviço FTP ativo na porta 21.
4. A conexão manual com o FTP confirmou que o serviço estava acessível.
5. Foram criadas listas de usuários e senhas para o experimento.
6. A ferramenta Medusa realizou as tentativas automatizadas de autenticação.
7. Foi encontrada uma combinação válida de credenciais.
8. O acesso foi confirmado manualmente por meio da mensagem 230 Login successful.
Conclusão: o experimento demonstrou como uma política de senhas fracas pode comprometer a segurança de um serviço de autenticação. A utilização de uma senha igual ao nome do usuário facilitou sua descoberta durante o teste.
