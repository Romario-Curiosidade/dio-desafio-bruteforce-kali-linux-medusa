## [Ataque de Brute Force em Formulário Web pela Ferramenta Hydra](../README.md)

A Ferramenta Hydra pode buscar vulnerabilidades em campos de formulários web pelos navegadores.

Vamos utilizar o formulário web do site que está na máquina virtual do Metasploitable. 

O Passo-a-Passo para entender o que fazer.

O endereço URL no meu caso é <em>http://192.168.56.101/dvwa/login.php</em>, coloque o IP correspondente da sua máquina virtual do Metasploitable.

![Nova máquina virtual](../imagens/k-site-dvwa.png)<br>

Depois, clique no botão com desenho de 3 traços no canto superior direito chamado Open Application Menu.

![Nova máquina virtual](../imagens/k-site-dvwa-application-menu.png)

Clique na lista em More tools.

![Nova máquina virtual](../imagens/k-site-dvwa-more-tools.png)

Então, clique em Web Developer Tools.

![Nova máquina virtual](../imagens/k-site-dvwa-web-develop.png)

Agora, Clique em Network, e teste o formulário, eu utilizei no campo Username, a palavra teste, e o campo Password, a palavra teste e cliquei no botão Login do formulário.

![Nova máquina virtual](../imagens/k-site-dvwa-teste.png)

<br>Depois disso, clique na primeira linha que tem um POST na tabela, e clique na palavra Request que está do lado direito da tela. Veja no print abaixo.

![Nova máquina virtual](../imagens/k-site-dvwa-post-request.png)

<p style="text-align: justify;">Isso que fizemos mostra a entrada e saída de variáveis e valores. Em Form data, as variáveis <strong>username</strong>, <strong>password</strong> e <strong>Login</strong> são usadas nesse site uma informação bem importante para utilizar na ferramenta Hydra, e o site fornece a confirmação de failed na tela do formulário, quer dizer que enquanto estiver sem combinar login e senha, a resposta será failed.</p><br><br> 


![Nova máquina virtual](../imagens/l-enum-dvwa-hydra.png)

<strong>hydra -L users.txt -P pass.txt 192.168.56.101 http-post-form "/dvwa/login.php:username=^USER^&password=^PASS^&Login=Login:F=Login failed"</strong>

<p style="text-align: justify;"><em>Comando: Hydra, a ferramenta para o brute force, o parâmetro -L é uma lista de usuários, o parâmetro -P lista de senhas, 192.168.56.101 é o IP do alvo, http-post-form é que um tipo de requisição de formulário web HTTP, /dvwa/login.php é o caminho da página PHP, ^USER^ e ^PASS^ são marcadores onde a Hydra injeta o usuário e cada senha da wordlist, e o Login failed é a frase de resposta do site quando não há combinação de palavras da wordlist, se não aparecer essa frase, a ferramenta Hydra vai entender que o login de usuário e a senha funcionou no formulário Web. A frase valid password found confirma que o ataque obteve êxito.</em></p>

