<body id="topo">
## [A técnica de Ataque Password Spraying e como utilizar no serviço SMB](../README.md)

<p style="text-align: justify;">A Password Spraying é uma técnica diferente do Bruce Force, Spraying de espalhar, vamos espalhar uma senha uma única vez, porém pra todos os logins de uma lista de usuários. Por exemplo, você consegue uma lista de uma empresa com 2.000 funcionários a possibilidade de um desses funcionários utilizar uma senha fraca é alta, se a empresa não usar controle de senhas. Então, supondo que a senha comum 123456, seja espalhada para os 2.000 funcionários por Password Spraying, talvez em um desses 2.000 logins ache alguém que criou uma senha assim. E claro, é algo bem silencioso, porque será apenas uma tentativa para cada login.

Nessa didática, o cenário é o seguinte você já conseguiu um acesso externo por meio de phishing, ou interno a uma máquina de uma empresa, e você encontra um servidor SMB vulnerável. Após isso, você deve fazer o processo de enumeração que é descobrir quais logins existem, você não sabe os logins da empresa e com o processo de enumeração, você não vai buscar qualquer login aleatório, será um login certo que já existe.</p>

Portanto, utilize o comando <strong>enum4linux -a 192.168.56.101 | tee enum4_output.txt</strong>

![Nova máquina virtual](../imagens/m-enum-smb.png)

<p style="text-align: justify;"><em>O comando enum4linux -a executa uma enumeração completa e automatizada de informações em sistemas Windows e Samba através dos protocolos SMB (Server Message Block) e RPC. Muito utilizado no Kali Linux durante testes de invasão (pentests), o parâmetro -a (de all) agrupa todas as opções simples de varredura em um único comando, o pipe (|) no Linux pega a saída padrão (stdout) de um comando e a envia direto como entrada padrão (stdin) do próximo comando, permitindo encadear vários processos sem criar arquivos temporários, e o comando tee no Linux lê a entrada padrão (stdin) e envia o mesmo conteúdo para a saída padrão (stdout, geralmente o terminal) e para um ou mais arquivos ao mesmo tempo. O nome vem da conexão em formato de "T", dividindo o fluxo de dados sem interromper o que aparece na tela.</em>

Então você está fazendo a busca por informações pertinentes pelo comando enum4linux com todas as enumerações possíveis do parâmetro -a (all), no IP alvo 192.168.56.101 e depois você usa o pipe(|) para continuar o comando jogando o conteúdo de saída adquirido para um arquivo de texto enum4_output.txt. Economizando tempo ao fazer dois comandos de uma só vez.</p>
<br>

Agora, com o comando <strong>less enum4_output.txt</strong>

![Nova máquina virtual](../imagens/m-enum-smb-arquivo.png)

<em>O comando less exibe arquivos de texto ou saídas de comandos no terminal de forma paginada, permitindo rolar para cima e para baixo sem carregar o arquivo inteiro na memória.</em>
<br><br>

O comando Less pergunta se queremos ver mesmo o arquivo, porque ele encontrou caracteres que podem identificar um arquivo como binário. <strong>Apenas coloque Y.</strong>

![Nova máquina virtual](../imagens/m-enum-smb-arquivo-a.png)

<br><br>

Esse é o resultado mais valioso nesse arquivo enum4_output.txt, pois encontramos os logins de usuários do servidor SMB.

![Nova máquina virtual](../imagens/m-enum-smb-resultado.png)

<br><br>

Bom, crie um arquivo com os 35 usuários encontrados, o nome do arquivo foi chamado smb_users.txt

![Nova máquina virtual](../imagens/m-enum-smb-smbusers.png)

<strong>echo -e "user\ngames\nnobody\nbind\nproxy\nsyslog\nwww-data\nroot\nnews\npostgres\nbin\nmail\ndistccd\nproftpd\ndhcp\ndaemon\nsshd\nman\nlp\nmysql\ngnats\nlibuuid\nbackup\nmsfadmin\ntelnetd\nsys\nklog\npostfix\nservice\nlist\nirc\nftp\ntomcat55\nsync\nuucp" > smb_users.txt</strong>

<em>Comando: echo - exibe um texto, o parâmetro -e vai interpretar as barras, a barra \n cria uma linha (Quebra de linha),
o símbolo > cria um arquivo, e smb_users.txt é o nome do arquivo que será criado.</em>

<br><br>

Crie um arquivo com as senhas mais comuns que são utilizadas, o nome do arquivo foi chamado senhas_spray.txt

![Nova máquina virtual](../imagens/m-enum-smb-senhas-spray.png)

<strong>echo -e "password\n123456\nWelcome123\nmsfadmin" > senhas_spray.txt</strong>

<em>Comando: echo - exibe um texto, o parâmetro -e vai interpretar as barras, a barra \n cria uma linha (Quebra de linha),
o símbolo > cria um arquivo, e senhas_spray.txt é o nome do arquivo que será criado.</em>

<br><br>

Por fim, coloque o comando da ferramenta da Medusa.

![Nova máquina virtual](../imagens/m-enum-smb-medusa.png)

<strong>medusa -h 192.168.56.101 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50</strong>

<p style="text-align: justify;"><em>Comando: A ferramenta medusa para fazer o Password Spraying, o parâmetro -h que será o IP alvo do ataque, parâmetro -U para colocar a lista de usuários, no caso o arquivo texto smb_users.txt que contém os logins encontrados na nossa pesquisa do enum4linux, o parâmetro -P  para colocar as senhas mais comuns utilizadas, no caso o arquivo texto senhas_spray.txt que contém algumas senhas comuns que são mundialmente usadas, o parâmetro -M é o Método ou serviço que será observado, no caso smbnt, que é um módulo de ataques via SMB, e o parâmetro -t é os threads que são os processos ao mesmo tempo que executarão essa tarefa, e o parâmetro -T (em maiúsculo) define o número total de hosts que serão testados simultaneamente. Assim dando velocidade a pesquisa.</em></p>

Observação: Como no nosso caso só estamos testando um host apenas o parâmetro -T (maiúsculo) é somente ilustrativo.

<br><br>

<p style="text-align: justify;">O resultado da Medusa: O ACCOUNT CHECK é a tentativa, e foi alcançado o sucesso pelo <strong>ACCOUNT FOUND</strong> Login msfadmin e a senha msfadmin, foram 140 tentativas no total, pois eram 35 usuários e 4 senhas usadas. Até 4 senhas, eu considero silencioso, normalmente as empresas bloqueiam as senhas após 5 tentativas. Você pode fazer um Password spraying com menos senhas uma por vez também é muito válido.</p>

![Nova máquina virtual](../imagens/m-enum-smb-medusa-final.png)

Obrigado por ler até aqui!

<a href="#topo">Voltar ao Início do texto</a>
</body>




