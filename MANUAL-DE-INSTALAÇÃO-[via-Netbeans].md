# Setup install - via Netbeans

***

1) Acessar `Sistema` e depois acessar `Configurações avançada de sistema ` ou `Propriedades do Sistema`.

![](https://github.com/USJProjetoReuniao/trabalhoJaime/blob/master/Images_wiki/sistema_windows.png)

***

2) Então acessar `Variáveis de Ambiente`.

![](https://github.com/USJProjetoReuniao/trabalhoJaime/blob/master/Images_wiki/vars_ambiente.png)

***

3) Verificar os `PATH` de `Java JDK` em `variáveis de usuário`.

![](https://github.com/USJProjetoReuniao/trabalhoJaime/blob/master/Images_wiki/path.png)

***

4) Garantir o correto caminho ao `PATH`. 

![](https://github.com/USJProjetoReuniao/trabalhoJaime/blob/master/Images_wiki/path_jdk.png)

***

5) Acessar `servers` na aba `services` do **netbeans**.

![](https://github.com/USJProjetoReuniao/trabalhoJaime/blob/master/Images_wiki/servers_netbeans.png)

***

6) Incluir o correto caminho ao **Glassfish** (foi testado com a versão 5).

![](https://github.com/USJProjetoReuniao/trabalhoJaime/blob/master/Images_wiki/caminho_glassfish.png)

***

7) Instalar o **MySQL 8**. Link: https://dev.mysql.com/downloads/installer/ 

![](https://github.com/USJProjetoReuniao/trabalhoJaime/blob/master/Images_wiki/mysql8_install.jpg)

***

8) Se for utilizar no computador do cliente certificar de que não há senhas, para facilitar ao usuário. 

![](https://github.com/USJProjetoReuniao/trabalhoJaime/blob/master/Images_wiki/mysql8_senhas.jpg)

***

9) Após passo 8, efetuar o import do dumb em `Setup` em `Server > Data Import`.

![](https://github.com/USJProjetoReuniao/trabalhoJaime/blob/master/Images_wiki/mysql_dataimport.jpg)

***

10) Caso opte por não realizar o passo 9, criar as tabelas manualmente conforme o arquivo em `Setup`. 
Certificar de que o nome do banco seja **reuniaoprojeto** e que as tabelas iniciem com underscore **"_usuario"**, **"_pauta"**, **"_reuniao"**.

![](https://github.com/USJProjetoReuniao/trabalhoJaime/blob/master/Images_wiki/tabelas.png)

***

11) Verificar o **PATH** de conexão com o **driver do JDBC**. aso não esteja presente, talvez seja necessário, setar` &useSSL=false` ao final da **PATH** para que não de problemas com o **Glassfish**.

![](https://github.com/USJProjetoReuniao/trabalhoJaime/blob/master/Images_wiki/jdbc.png)

***

12) Faça a instalação do **driver** do **MySQL** e **JDBC**.

![](https://github.com/USJProjetoReuniao/trabalhoJaime/blob/master/Images_wiki/driver_jdbc.png)

***

13) Certifique de que a conexão com o **MySQL** através do **driver** do **JDBC** esteja funcionando corretamente.

![](https://github.com/USJProjetoReuniao/trabalhoJaime/blob/master/Images_wiki/checar_driver_jdbc.png)

***

14) Observe se já existe um arquivo **.war** compilado.

![](https://github.com/USJProjetoReuniao/trabalhoJaime/blob/master/Images_wiki/checar_war.png)

***

15) Caso não exista, certifique de **desligar** os **servidores** do **Glassfish** e/ou **Tomcat**, pois podem acusar erro na próxima operação.

E **execute** um **Clean and Build**, através do ícone de martelo e vassoura.

![](https://github.com/USJProjetoReuniao/trabalhoJaime/blob/master/Images_wiki/clean_build_netbeans.png)

***

16) Se todas as etapas forem seguidas corretamente um simples **PLAY** deve executar o **servidor** e abrir a aplicação no navegador corretamente.

***
