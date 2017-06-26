Para a instalação do Ammit, sugerimos os seguintes passos. Lembramos que todos os arquivos utilizados para o desenvolvimento desta solução se encontram dentro da estrutura deste repositório Git.

**Passo 1: Implementação do banco de dados**

O Ammit usa banco de dados MySQL. Desta forma, assumimos que o usuário já tenha uma instância do servidor MySQL em pleno funcionamento no equipamento onde o Ammit será executado. Para demais informações sobre o Mysql, consulte [MySQL Community Server](https://dev.mysql.com/downloads/mysql/). Para a criação do banco de dados, deverá ser importado o arquivo [ammit.sql](https://github.com/sergiohcosta/ammit/blob/master/dist/SQL/ammit.sql)

**Passo 2: Implementação da aplicação**

Método 1) Efetuar deploy da aplicação no seu servidor web Java, por exemplo, Tomcat. Para tal, poderá ser feito uso do arquivo [ammit.war](https://github.com/sergiohcosta/ammit/blob/master/dist/ammit.war)

Método 2) Clonar este repositório Git para sua aplicação Netbeans e executar a partir do mesmo. O Netbeans deverá estar com a integração com o Servidor Glassfish habilitada e funcionando.

**Passo 3: Execução da aplicação**

A aplicação, após corretamente implementada, poderá ser acessada por qualquer navegador Web. Por exemplo, assumindo que seu servidor web Java esteja sendo executado na porta 8080, a URL para acessar o sistema será http://localhost:8080/ammit