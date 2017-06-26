Para a instalação do Ammit, sugerimos os seguintes passos. Lembramos que todos os arquivos utilizados para o desenvolvimento desta solução se encontram dentro da estrutura deste repositório Git.

**Passo 1: Implementação do banco de dados**

O Ammit usa banco de dados MySQL. Desta forma, assumimos que o usuário já tenha uma instância do servidor MySQL em pleno funcionamento no equipamento onde o Ammit será executado. Para demais informações sobre o Mysql, consulte [MySQL Community Server](https://dev.mysql.com/downloads/mysql/). Para a criação do banco de dados, deverá ser importado o arquivo [ammit.sql](https://github.com/sergiohcosta/ammit/blob/master/dist/SQL/ammit.sql)

**Passo 2: Configuração do Compilador C e Pastas Temporárias**

O Ammit requer que o compilador Tiny C Compiler esteja pré-configurado no equipamento onde a solução será executada. Orientamos que o compilador seja baixado em [https://bellard.org/tcc/](https://bellard.org/tcc/) e seja configurado na pasta "c:\tcc". Também para que a compilação de códigos funcione adequadamente, deverá ser criada a pasta "c:\tmp"

**Passo 3: Implementação da aplicação**

Método 1) Efetuar deploy da aplicação no seu servidor web Java, por exemplo, Tomcat. Para tal, poderá ser feito uso do arquivo [ammit.war](https://github.com/sergiohcosta/ammit/blob/master/dist/ammit.war)

Método 2) Clonar este repositório Git para sua aplicação Netbeans e executar a partir do mesmo. O Netbeans deverá estar com a integração com o Servidor Glassfish habilitada e funcionando.

**Passo 4: Execução da aplicação**

A aplicação, após corretamente implementada, poderá ser acessada por qualquer navegador Web. Por exemplo, assumindo que seu servidor web Java esteja sendo executado na porta 8080, a URL para acessar o sistema será http://localhost:8080/ammit