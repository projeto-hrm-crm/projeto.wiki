# Introdução
O sistema de módulo é responsável pelo gerenciamento de ações e funcionalidades que um usuário irá realizar no sistema. 

# Gerenciamento de Módulos e Submódulos
Os módulos já são pre-definidos sendo o HRM (Gestão de Recursos Humanos) e o CRM (Gerenciamento do Relacionamento com o Cliente). A partir das funcionalidades desenvolvidas criado submódulos e atribuídos a seus respectivos módulos em relacionamento de 1:N.

![](https://github.com/projeto-hrm-crm/projeto/blob/master/documentacao/images/modulo_submodulo.jpg)

# Gerenciamento de Menus e Permissões
O sistema de gerenciamento de menu funciona de maneira similar aos módulos em um relacionamento 1:N com submenu, onde é cadastrado os menus do sistema e seus submenus correspondentes. A tabela permissão é responsável por determina o que cada tipo de usuário terá acesso e poderá realizar dentro do sistema.

![](https://github.com/projeto-hrm-crm/projeto/blob/master/documentacao/images/gerencimento_de_permissoes.jpg)

No caso de criação de novas funcionalidades e módulos, é necessário que as novas rotas criadas sejam adicionadas ao banco de dado e as devidas permissões desses caminhos atribuídas aos respectivos tipo usuário. Além disto na sessão de cadastro de novas empresas ao sistema é necessário verificar as dependências de submódulos.