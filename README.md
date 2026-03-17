# Dados-com-power-BI

Preparação da Base de Dados na Azure
Se você ainda não tem a instância rodando, o primeiro passo é garantir que o banco de dados esteja acessível:
Criar o Recurso: No portal da Azure, crie uma instância de "Azure Database for MySQL".
Configurar Firewall: Vá em "Segurança de rede" dentro da sua instância e adicione o seu IP atual e habilite a opção "Permitir acesso a serviços Azure". Sem isso, o Power BI não conseguirá "conversar" com o banco.
Importar Dados: Use o MySQL Workbench ou outra ferramenta para rodar os scripts SQL fornecidos no curso (geralmente criação de tabelas de Employee, Department, Project, etc.).

2. Obtenção de Dados com Power BI
Agora, vamos levar esses dados para o ambiente de BI:
Conectar: No Power BI Desktop, vá em Obter Dados > Banco de Dados > Banco de Dados MySQL.
Credenciais: Insira o nome do servidor (ex: meuservidor.mysql.database.azure.com) e o nome do banco. Use o usuário e senha que você definiu na Azure.
Importar: Selecione todas as tabelas relacionadas ao esquema da empresa e clique em Transformar Dados (isso abrirá o Power Query). 

3. Transformação e Limpeza (Power Query)
Esta é a parte mais importante para o desafio. Siga estas diretrizes:
Cabeçalhos e Tipos: Verifique se os nomes das colunas estão corretos e se os tipos de dados (número, texto, data) foram identificados automaticamente de forma certa.
Valores Nulos: Identifique se há valores nulos (especialmente na coluna de Super_ssn ou Gerente). Decida se vai substituí-los por um valor padrão ou removê-los.
Mesclagem de Tabelas (Merge):
Mescle a tabela Employee com Department para trazer o nome do departamento para a tabela de funcionários.
Combine nomes e sobrenomes em uma única coluna Nome Completo.
Agrupamentos: Se o desafio pedir, crie agrupamentos para ver quantos colaboradores existem por gerente ou por departamento.
Limpeza de Colunas: Remova colunas redundantes ou que não serão usadas no relatório final para deixar o modelo mais leve. 

4. Verificação Final
No Power BI, vá na aba de Modelagem (ícone das tabelas interligadas) e verifique se os relacionamentos (1:N) foram criados corretamente entre as chaves primárias e estrangeiras.
Clique em Fechar e Aplicar. 
Dica de Ouro: Fique atento aos campos de Salário. Certifique-se de que eles estão configurados como "Número Decimal Fixo" ou "Moeda" para que as somas nos gráficos funcionem perfeitamente
