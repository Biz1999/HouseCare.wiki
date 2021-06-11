![diagrama de classes](https://github.com/Biz1999/HouseCare/blob/main/wiki_images/diagrama%20de%20classe.png)

## Dicionário

### Classe Login
|Entidade: Login| Descrição |
| ------------------- | ------------------- |
|  id |  Identificador único para cada login |
|  nome | Nome completo da pessoa |
|  email |  Email para acesso |
|  senha |  Senha para acesso |

### Classe Usuário
Classe filha de Login, assim herda seus atributos.

|Entidade: Usuário| Descrição |
| ------------------- | ------------------- |
|  endereço |  Endereço do usuário |
|  idade | Idade do usuário |
|  data_nascimento |  Data de nascimento do usuário |
|  celular |  Número de celular do usuário |
|  nota |  Nota ao usuário caso seja prestador |
|  biografia |  Bio do usuário caso seja prestador |
|  cartao_pag |  Cartões de pagamento caso seja cliente |
|  cpf |  Código de pessoa física |
|  tipo_usuario |  Usuário pode ser separado em cliente, prestador ou cliente&prestador |
|  especializacao |  Especializações do usuário caso seja prestador |

### Classe Funcionário
Classe filha de Login, assim herda seus atributos.

|Entidade: Funcionário| Descrição |
| ------------------- | ------------------- |
|  salario |  Salário (em reais) do funcionário |
|  cargo | Posição do funcionário |

### Classe Lojas
Classe filha de Login, assim herda seus atributos.

|Entidade: Lojas| Descrição |
| ------------------- | ------------------- |
|  itens | Itens para venda ao Prestador/Cliente |
|  cnpj | Cadastro de pessoa jurídica |

### Classe Pagamento
Esta classe contém os atributos necessários para o cliente realizar o pagamento ao prestador de serviço.

|Entidade: Pagamento| Descrição |
| ------------------- | ------------------- |
|  forma_pagamento | Forma de pagamento (PIX, Cartão ou dinheiro) |
|  valor | Valor do serviço realizado pelo prestador|
|  gorjeta | Porcentagem de gorjeta em relação ao valor total |
|  nota_servico | Nota do serviço realizado |

### Classe Serviço
Esta classe contém os atributos referentes ao serviço que o prestador realizará ao cliente.

|Entidade: Serviço| Descrição |
| ------------------- | ------------------- |
|  id_serviço | Identificador único para cada serviço |
|  data_inicio | Data de início do serviço |
|  duracao | Duração total do serviço |
|  preco | Preço total do serviço |
|  data_fim | Data do fim do serviço |

### Classe Insumos
Classe referente aos insumos vendidos pelas lojas e que o cliente/prestador podem comprar.

|Entidade: Insumos| |
| ------------------- | ------------------- |
|  item | Identificador único do item |
|  quantidade | Quantidade de itens disponíveis |
|  preco | Valor unitário do insumo |
