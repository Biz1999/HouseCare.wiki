Especificação do Processo de Realizar o Cadastro/Login 

Aluno: Alessandro Biz

![cadastro_login](https://github.com/Biz1999/HouseCare/blob/main/wiki_images/especifica%C3%A7%C3%A3o_cadastro_e_login2.png)

## Casos de Finalização de Serviço e Pagamento  - Visão do cliente e Prestador

|   |  Finalização de Serviço e Pagamento|
| ------------------- | ------------------- |
|  Identificador | HC01  |
|  Atores |  Principal: Cliente e Prestador - Secundário: HouseCare |
|  Sumário |  Permitir que o usuário consiga realizar cadastro, caso não possua, e realizar o login se já possui |
|  Complexidade |  Baixa |
|  Pré-Condições |  Perguntar se o usuário possui cadastro |
|  Pós-Condições |  Informações de cadastro armazenadas para futuras operações como login/pedir agendamento |

## Fluxo Principal - Visão do Usuário que já possui cadastro

| Ações do Ator |  Ações do Sistema  |
| ------------------- | ------------------- |
|  1- Usuário solicita a entrada no aplicativo |  2- Sistema pergunta se usuário já possui cadastro |
|  3- Usuário responde que já possui cadastro|  4- Sistema pede informações para efetuar o login (email e senha)|
|  5- Usuário realiza login |  6- Sistema exibe a página home para efetuar novos agendamentos |

## Fluxo Alternativo - Visão do Usuário que não possui cadastro

| Ações do Ator |  Ações do Sistema  |
| ------------------- | ------------------- |
|  1- Usuário solicita a entrada no aplicativo |  2- Sistema pergunta se usuário já possui cadastro |
|  3- Usuário responde que não possui |  4- Sistema pede informações para efetuar o cadastro (Nome Completo, endereço, email e senha)|
|  5- Usuário realiza cadastro |  6- Sistema exibe mensagem de cadastro efetuado com sucesso, e realiza login do usuário|
|  7- Usuário realiza login |  8- Sistema exibe a página home para efetuar novos agendamentos |
