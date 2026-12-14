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

AUTOMAÇÃO DE TENTATIVAS EM FORMULÁRIO WEB (DVWA):

1. Preparação das listas de usuários e senhas
<img width="802" height="787" alt="img1" src="https://github.com/user-attachments/assets/845166b3-eb5e-447a-8a2c-2d5386199a53" />


Inicialmente, foram criados dois arquivos no Kali Linux para serem utilizados durante o teste de autenticação.

Lista de usuários:
echo -e 'user\nmsfadmin\nadmin\nroot' > users.txt


O arquivo users.txt contém quatro possíveis nomes de usuários:
- user
- msfadmin
- admin
- root
Lista de senhas:
echo -e '123456\npassword\nqwerty\nmsfadmin' > pass.txt


O arquivo pass.txt contém quatro possíveis senhas:
- 123456
- password
- qwerty
- msfadmin
Objetivo: preparar as listas que serão utilizadas pela Medusa para realizar as tentativas automatizadas de autenticação no DVWA.

2. Execução do teste de força bruta HTTP com Medusa
<img width="877" height="780" alt="img2" src="https://github.com/user-attachments/assets/0e8366fe-f16f-4750-b29c-da2f0658e995" />



Nesta etapa, foi utilizada a ferramenta Medusa para realizar tentativas de autenticação no formulário de login do DVWA.

O comando apresentado na imagem utiliza o módulo HTTP e configura parâmetros relacionados ao formulário de autenticação.

Comando identificado:
medusa -h 192.168.56.103 -U users.txt -P pass.txt -M http \
-m PAGE:'/dvwa/login.php' \
-m FORM:'username=^USER^&password=^PASS^&Login=Login' \
-m FAIL='Login failed' -t 6


Entendendo os parâmetros:
Parâmetro	Descrição
-h	Endereço IP da máquina-alvo.
-U	Arquivo contendo os usuários.
-P	Arquivo contendo as senhas.
-M http	Seleciona o módulo HTTP.
-m PAGE	Define o caminho da página de autenticação.
-m FORM	Define os campos enviados pelo formulário.
-m FAIL	Define a mensagem utilizada para identificar falhas de autenticação.
-t 6	Define seis tarefas paralelas.

O que acontece nesta etapa?

A Medusa utiliza os dados dos arquivos para realizar tentativas de autenticação no formulário web.

A ferramenta substitui as variáveis ^USER^ e ^PASS^ pelos valores encontrados nas listas e envia as solicitações HTTP ao servidor.
Análise do resultado apresentado
A saída do terminal apresenta mensagens como:
ACCOUNT FOUND: [http]
Host: 192.168.56.103
User: admin
Password: password
[SUCCESS]


Também aparecem outras combinações identificadas como SUCCESS.

Entretanto, há um detalhe técnico importante: o terminal apresenta repetidamente:
WARNING: Invalid method: PAGE.


Isso indica que a configuração do módulo HTTP possui um problema na interpretação do parâmetro PAGE.

Portanto, não é possível considerar automaticamente todas as combinações exibidas como credenciais válidas. O resultado precisa ser validado no formulário web.

3. Verificação de uma tentativa de autenticação malsucedida
<img width="876" height="780" alt="img3" src="https://github.com/user-attachments/assets/8796cb12-7688-4f49-b515-eaeb6fe45d28" />



Após o teste automatizado, temos a tela de autenticação do DVWA apresentando uma mensagem de falha.

Na imagem, observamos:
- Aplicação: DVWA.
- Endereço: 192.168.56.103.
- Página: /dvwa/login.php.
- Usuário informado: admin.
- Resultado: Login failed.
Essa etapa demonstra que uma tentativa de autenticação não foi aceita pela aplicação.

Objetivo: observar a resposta da aplicação quando são fornecidas credenciais incorretas.

É importante destacar que essa imagem, isoladamente, não demonstra qual senha foi utilizada, pois o campo aparece mascarado.

4. Confirmação do acesso à aplicação DVWA
<img width="872" height="785" alt="img4" src="https://github.com/user-attachments/assets/81dd98ca-2065-4b66-9089-103b4ef9e01a" />



Na última imagem, observamos a página inicial do DVWA após a autenticação.

O principal detalhe está na parte inferior da página:
You have logged in as 'admin'


Também podemos observar:
Username: admin
Security Level: high
PHPIDS: disabled


Essa informação demonstra que existe uma sessão autenticada com o usuário admin.

Diferentemente da imagem anterior, que apresentava uma falha de autenticação, aqui a aplicação permite o acesso à área interna.

Objetivo: demonstrar que a autenticação foi concluída e que a aplicação disponibilizou sua área interna ao usuário autenticado.

Conclusão:
O segundo ataque teve como finalidade avaliar a segurança do mecanismo de autenticação de uma aplicação web vulnerável, utilizando o Kali Linux e a ferramenta Medusa.

O DVWA foi utilizado como ambiente de testes, permitindo observar o funcionamento do formulário de login e as respostas da aplicação diante de diferentes tentativas de autenticação.

O experimento também evidenciou a importância de validar os resultados de ferramentas automatizadas, pois configurações incorretas podem produzir falsos positivos.

Como medidas preventivas, destacam-se a utilização de senhas fortes, limitação de tentativas consecutivas, implementação de mecanismos de bloqueio temporário, monitoramento de logs e autenticação multifator
