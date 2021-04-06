# Especificação do processo de busca de serviços

Aluno: Islan Silva

![](https://github.com/Biz1999/HouseCare/blob/main/wiki_images/imagem_2021-04-05_224832.png)

|   |  Busca de serviços |
| ------------------- | ------------------- |
|  Identificador | HC04  |
|  Atores |  Principal: Cliente e Prestador - Secundário: HouseCare |
|  Sumário |  Permitir que o cliente busque os serviços desejados |
|  Complexidade |  Baixa |
|  Pré-Condições |  Listar todos os serviços disponíveis |
|  Pós-Condições |  Interagir com o prestador de serviço para contratação do serviço |
|  Ponto de Inclusão |  Não há |
|  Ponto de Extensão|  Não há |

## Fluxo Principal

| Ações do Ator |  Ações do Sistema  |
| ------------------- | ------------------- |
|  1- Buscar por serviços disponíveis | Listar todas as opções |
|  2- Se não existir fornecedor disponível, o time HouseCare entra em ação para busca do serviço do cliente | Disponibilizar a opção de entrar em contato com o time HouseCare |
|  3- Se não for encontrado, é informado para o cliente e encerrado a busca sem êxito. | Disparado um e-mail com o feedback para o cliente |
|  4- Se encontrado, é listado para o cliente e a opção de iniciar a negociação com o fornecedor é disponibilizada | Mostrar o serviço com a opção de Entrar em contato |
|  5- Caso seja do interesse do cliente, ele realiza a contratação do serviço | Clicar em contratar o serviço e enviado um convite para o fornecedor |
|  6- O fornecedor visualiza o serviço e tem a opção de aceitar ou não aceitar| Enviado para o cliente o feedback do fornecedor (se aceitou ou não) |

