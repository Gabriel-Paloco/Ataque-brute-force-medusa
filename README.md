# Ataque-brute-force-medusa
Ataque de brute force com medusa dentro de um ambiente controlado, utilizando o kali linux e o metasploitable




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

Porem, há um detalhe  importante: o terminal apresenta repetidamente:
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









PASSWORD SPRAYING EM SMB:

1 – Enumeração inicial do serviço SMB

<img width="959" height="1038" alt="img1" src="https://github.com/user-attachments/assets/e28fa80b-f1cb-484f-9e18-23f962aae562" />


Comando associado: enum4linux -a 192.168.56.103 | tee enum4_output.txt

Explicação: O Enum4linux enumera informações do servidor SMB. O parâmetro -a solicita uma coleta abrangente; o IP identifica o alvo; o pipe (|) encaminha a saída ao tee, que mostra o resultado e o grava em enum4_output.txt.<img width="959" height="1038" alt="download"

2 – Usuários identificados

<img width="956" height="1035" alt="WhatsApp Image 2026-12-05 at 21 08 31" src="https://github.com/user-attachments/assets/b1ea055e-bd7e-4777-b4a6-adc2c0a119d6" />

Comando associado: Saída do comando Enum4linux executado na Figura 1.

Explicação: A tela apresenta contas e identificadores RID encontrados durante a enumeração. Não há um novo comando visível nesta captura.

3 – Compartilhamentos SMB encontrados

<img width="956" height="1034" alt="WhatsApp Image 2026-12-05 at 21 09 15" src="https://github.com/user-attachments/assets/da7843ed-8ca1-4302-8b9b-26c9700aec81" />

Comando associado: Saída do comando Enum4linux executado na Figura 1.

Explicação: A saída lista compartilhamentos como print$, tmp, opt, IPC$ e ADMIN$, além dos resultados das tentativas de mapeamento.

4 – Política de senhas e grupos

<img width="960" height="1040" alt="WhatsApp Image 2026-12-05 at 21 09 37" src="https://github.com/user-attachments/assets/789326ec-6cf4-459f-931c-24af0e71e373" />

Comando associado: Saída do comando Enum4linux executado na Figura 1.

Explicação: A tela mostra parâmetros da política de senhas, como comprimento mínimo e complexidade, além do início da enumeração de grupos.

5 – Enumeração por RID

<img width="1108" height="1032" alt="WhatsApp Image 2026-12-05 at 21 10 05" src="https://github.com/user-attachments/assets/07ab3336-70b1-454f-8a9a-499c5af60461" />


Comando associado: Saída do comando Enum4linux executado na Figura 1.

Explicação: A ferramenta consulta identificadores RID associados ao SID do domínio para identificar nomes de contas e grupos.

 6 – Continuação dos resultados de RID Cycling

<img width="1110" height="1031" alt="WhatsApp Image 2026-12-05 at 21 11 13" src="https://github.com/user-attachments/assets/bc0e8592-c26c-4d3b-9233-7191c4384ed6" />


Comando associado: Saída do comando Enum4linux executado na Figura 1.

Explicação: A tela continua exibindo contas e grupos identificados pelo RID e informações adicionais do servidor.

 7 – Finalização da enumeração e abertura do arquivo

<img width="1104" height="1035" alt="WhatsApp Image 2026-12-05 at 21 11 40" src="https://github.com/user-attachments/assets/af431ea5-d5a7-491a-ac8f-031fc0771f5d" />


Comando associado: less enum4_output.txt

Explicação: O less abre o arquivo para leitura no terminal. O aviso sobre possível conteúdo binário pode ocorrer porque a saída contém códigos de controle e formatação do terminal.

 8 – Visualização da saída armazenada

<img width="1110" height="1035" alt="WhatsApp Image 2026-12-05 at 21 12 55" src="https://github.com/user-attachments/assets/f1f8b4ff-c327-4f7c-990e-1f678aec1f49" />


Comando associado: Conteúdo do arquivo enum4_output.txt, aberto na etapa anterior.

Explicação: A tela mostra o conteúdo salvo com sequências de controle ANSI visíveis. É uma consulta ao resultado anterior.

9 – Continuação da saída de enumeração

<img width="963" height="1036" alt="WhatsApp Image 2026-12-05 at 21 13 55" src="https://github.com/user-attachments/assets/e5bd9fda-11e6-4bcd-9f83-f1224be00c64" />


Comando associado: Conteúdo do arquivo enum4_output.txt, aberto na etapa anterior.

Explicação: A saída apresenta novamente informações de usuários e compartilhamentos coletadas pelo Enum4linux.

 10 – Política de senhas e grupos

<img width="1112" height="1040" alt="WhatsApp Image 2026-12-05 at 21 14 38" src="https://github.com/user-attachments/assets/44c55d44-19c7-4383-b930-f2f2500b72a7" />


Comando associado: Conteúdo da enumeração realizada pelo Enum4linux.

Explicação: A imagem registra dados da política de senhas e a etapa de enumeração de grupos. Não há um comando novo visível.

 11 – Usuários e grupos identificados

<img width="961" height="1034" alt="WhatsApp Image 2026-12-05 at 21 14 59" src="https://github.com/user-attachments/assets/e695341a-77e0-4ca5-9ed2-791f1c68b04e" />


Comando associado: Conteúdo da enumeração realizada pelo Enum4linux.

Explicação: A tela exibe contas locais e grupos do domínio associados aos respectivos RIDs.


 12 – Continuação/finalização da enumeração por RID

<img width="960" height="1041" alt="WhatsApp Image 2026-12-05 at 21 15 47" src="https://github.com/user-attachments/assets/54b90e45-355f-4e23-ab87-4a251815b2af" />


Comando associado: Saída do comando Enum4linux executado na Figura 1.

Explicação: A captura ainda apresenta resultados da enumeração de usuários e grupos por RID. Não mostra a criação das listas nem a execução do Medusa.

 13 – Criação das listas e execução do Medusa

<img width="1111" height="1036" alt="WhatsApp Image 2026-12-05 at 21 24 43" src="https://github.com/user-attachments/assets/dab24309-7ed4-4ce3-a98f-3c80b65da37f" />


Comando associado: echo -e "user\nmsfadmin\nservice" > smb_users.txt echo -e "password\n123456\nWelcome123\nmsfadmin" > senhas.spray.txt  medusa -h 192.168.56.103 -U smb_users.txt -P senhas.spray.txt -M smbnt -t 2 50

Explicação: Os comandos echo -e criam os arquivos de usuários e senhas; \n separa os itens em linhas e > grava o conteúdo. No Medusa, -h define o alvo, -U aponta para a lista de usuários, -P para a lista de senhas, -M smbnt seleciona o módulo SMB NT e -t 2 define duas tarefas simultâneas por host. O argumento final 50 aparece na captura; confira a ajuda da versão instalada antes de atribuir a ele uma função específica.


 14 – Validação com smbclient

<img width="1108" height="1031" alt="WhatsApp Image 2026-12-05 at 21 26 50" src="https://github.com/user-attachments/assets/a65e6205-160d-4cb8-864c-3e743b7f4079" />





Comando associado: smbclient -L //192.168.56.103 -U msfadmin

Explicação: O smbclient interage com o serviço SMB. A opção -L solicita a listagem dos compartilhamentos; //192.168.56.103 identifica o servidor; -U msfadmin informa o usuário. Após a senha, a listagem confirma que a autenticação foi aceita.<img 

Diferenças entre os três ataques simulados
1. Força bruta em FTP
Protocolo FTP
O objetivo é descobrir credenciais válidas de acesso ao serviço FTP (File Transfer Protocol).
- O ataque realiza diversas tentativas de senha para uma conta.
- Utiliza listas de senhas ou combinações de caracteres.
- O serviço FTP é o responsável por validar as credenciais.
- O objetivo é conseguir autenticação no servidor FTP.
Característica principal: testar várias senhas contra uma conta ou conjunto de contas por meio do serviço FTP.
2. Automação de tentativas em formulário Web (DVWA)
Aplicação Web
Nesse cenário, o ataque é direcionado ao formulário de login da aplicação DVWA (Damn Vulnerable Web Application).
- As tentativas são realizadas diretamente pelo formulário de autenticação.
- Uma ferramenta automatiza o envio de requisições HTTP.
- São testadas diferentes combinações de usuário e senha.
- A aplicação verifica se as credenciais enviadas são válidas.
Característica principal: automatizar o preenchimento e envio de credenciais por meio de requisições HTTP, simulando tentativas de login de um usuário.
3. Password Spraying em SMB com enumeração de usuários
Protocolo SMB
Nesse cenário, o objetivo é identificar contas existentes e verificar se utilizam senhas fracas ou previsíveis.
- Primeiro, ocorre a enumeração de usuários do serviço SMB.
- Depois, são identificadas contas que poderão ser utilizadas no teste.
- Uma mesma senha é testada contra várias contas.
- O objetivo é encontrar contas com credenciais vulneráveis.
Característica principal: testar uma mesma senha em diferentes usuários, em vez de testar muitas senhas em uma única conta.

2. Comparação dos três ataques
Característica	FTP	DVWA	SMB
Alvo	Servidor FTP	Formulário Web	Servidor SMB
Método	Força bruta	Automação de login	Password Spraying
Comunicação	FTP	HTTP/HTTPS	SMB
Usuários	Contas FTP	Contas da aplicação	Usuários enumerados
Estratégia	Muitas senhas	Tentativas automatizadas	Uma senha em várias contas

3. Lista de comandos e ferramentas
Com base nas capturas que você enviou, consigo identificar os comandos utilizados na parte de SMB:
Comando	Finalidade
enum4linux -a	Enumeração de usuários, grupos e compartilhamentos SMB.
tee enum4_output.txt	Salvar os resultados da enumeração.
less enum4_output.txt	Consultar os resultados salvos.
echo -e	Criar arquivos de usuários e senhas.
medusa	Automatizar tentativas de autenticação SMB.
smbclient -L	Consultar compartilhamentos SMB.

