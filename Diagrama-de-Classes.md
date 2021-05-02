![uml](https://github.com/Biz1999/HouseCare/blob/main/wiki_images/uml.png)

## Dicionário

### Classe Login
| |Entidade: Login |
| ------------------- | ------------------- |
|  Id |  Identificador único para cada login |
|  Nome | Nome completo da pessoa |
|  CPF |  Código de pessoa física |
|  Email |  Email para acesso |
|  Senha |  Senha para acesso |

### Classe Usuário
Classe filha de Login, assim herda seus atributos.


| |Entidade: Usuário |
| ------------------- | ------------------- |
|  Endereço |  Endereço do usuário |
|  Idade | Idade do usuário |
|  Data de Nascimento |  Data de nascimento do usuário |
|  Celular |  Número de celular do usuário |

### Classe Funcionário
Classe filha de Login, assim herda seus atributos.

| |Entidade: Funcionário |
| ------------------- | ------------------- |
|  Salário |  Salário (em reais) do funcionário |
|  Cargo | Posição do funcionário |

### Classe Cliente
Classe filha de Usuário, assim herda seus atributos.

| |Entidade: Funcionário |
| ------------------- | ------------------- |
|  Salário |  Salário (em reais) do funcionário |
|  Cargo | Posição do funcionário |
