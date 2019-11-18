# Setup Install - via executável

_**Se a versão a ser instalada no cliente não for através do netbeans esse tutorial deve ser seguido.**_


***
1) Acessar o diretório padrão. E Acessar a pasta Setup, que contém os arquivos **.dump** do banco de dados mysql.

![](https://github.com/USJProjetoReuniao/trabalhoJaime/blob/master/Images_wiki/executar_aplicativo_reuniao.png)


***
2) Instalar o **MySQL 8**. Link: https://dev.mysql.com/downloads/installer/

![](https://github.com/USJProjetoReuniao/trabalhoJaime/blob/master/Images_wiki/mysql.jpg)


***
3) Se for utilizar no computador do cliente certificar de que não há senhas, para facilitar ao usuário. 

![](https://github.com/USJProjetoReuniao/trabalhoJaime/blob/master/Images_wiki/mysql8_senhas.jpg)

***
4) Após realizar item 3, fetuar o import do dumb em `Setup` em `Server > Data Import`.

![](https://github.com/USJProjetoReuniao/trabalhoJaime/blob/master/Images_wiki/mysql_dataimport.jpg)

***
5) Uma opção alternativa ao passo 4 é criar as tabelas manualmente conforme o arquivo em `Setup`. 

Certificar de que o nome do banco seja **reuniaoprojeto** e que as tabelas iniciem com underscore **"_usuario"**, **"_pauta"**, **"_reuniao"**. 

![](https://github.com/USJProjetoReuniao/trabalhoJaime/blob/master/Images_wiki/tabelas.png)

Essa etapa de construção do banco de dados é fundamental visto que o aplicativo que será utilizado para o **deploy** já está configurado para esses caminhos.

***
6) Acessar o diretório padrão. E executar o aplicativo **Reuniao**. Caso a página não abrir automaticamente seguir os próximos procedimentos. 

![](https://github.com/USJProjetoReuniao/trabalhoJaime/blob/master/Images_wiki/executar_aplicativo_reuniao.png)

***
7) Acesse a página, via browser, digitando a seguinte url: `http://localhost:4848/common/index.jsf `

Acesse `Applications` e efetue um `Deploy` manual.

Nenhuma configuração extra é necessária.

![](https://github.com/USJProjetoReuniao/trabalhoJaime/blob/master/Images_wiki/deploy.png)

Com os passos apresentados o aplicativo **reuniao** deve executar corretamente a aplicação.


***


