
![Diagrama de caso de uso drawio](https://github.com/user-attachments/assets/e7b8b5dc-14d0-4d05-81ff-c00c8c097634)


# Especificação dos Casos de Uso
## UC - 01  Gerenciar Usuários do Sistema
| Identificação     | UC - 01  Gerenciar Usuários do Sistema | 
|-------------------|-------------------------|
| Função            | Gerenciar Usuários do Sistema  | 
| Atores            | Usuário Master  | 
| Pré-condição      |  - |
| Pós-condição      | Determinar o que cada usuário de controle poderá acessar. |
| Fluxo Principal   | 1. Faz a autenticação no sistema. <br> 2. Libera o acesso dos usuários de controle.|
| Fluxo Alternativo | - |
| Fluxo de Exceção  |  1. O usuário master recebe uma solicitação para liberar ou não o usuário de controle que tentou acessar determinada função.<br> 2. O sistema envia uma devolutiva para o usuário de controle informando se foi liberado ou não o acesso.

## UC - 02  Chamar Elevador
| Identificação     | UC - 02  Chamar Elevador | 
|-------------------|-------------------------|
| Função            | Chamar Elevador  | 
| Atores            | Usuário Comum | 
| Pré-condição      |  - |
| Pós-condição      | Chegar ao andar desejado. |
| Fluxo Principal   | 1. Na botoeira externa, o usuário seleciona o andar desejado. <br> 2. O sistema informa no display a letra correspondente do elevador que o usuário utilizará e o sentido do elevador. |
| Fluxo Alternativo | - |
| Fluxo de Exceção  | 1. O usuário tenta chamar o elevador enquanto um emergência foi identificada. <br> 2. O sistema emite um aviso no display que o elevador está parado.|
