
![Diagrama de caso de uso drawio](https://github.com/user-attachments/assets/e7b8b5dc-14d0-4d05-81ff-c00c8c097634)


# Especificação dos Casos de Uso
## UC - 01  Gerenciar Usuários do Sistema
| Identificação     | UC - 01  Gerenciar Usuários do Sistema | 
|-------------------|-------------------------|
| Função            | Gerenciar Usuários do Sistema  | 
| Atores            | Usuário Master  | 
| Pré-condição      |  - |
| Pós-condição      | Determinar o que cada usuário de controle poderá acessar. |
| Fluxo Principal   | 1. O usuário faz a autenticação no sistema. <br> 2. Seleciona o que gostaria de acessar. <br>  |
| Fluxo Alternativo | 1.1 O usuário seleciona liberar o acesso dos usuários de controle. <br> 1.2. O usuário informa o CPF do usuário controlador que deseja liberar. <br><br> 2.1 O usuário seleciona verificar a data e horário do último acesso de cada usuário de controle. <br> 2.2. O usuário informa o CPF do usuário controlador que deseja verificar.|
| Fluxo de Exceção  |  1. O usuário master recebe uma solicitação para liberar ou não o usuário de controle que tentou acessar determinada função.<br> 2. O sistema envia uma devolutiva para o usuário de controle informando se foi liberado ou não o acesso.|

## UC - 02  Chamar Elevador
| Identificação     | UC - 02  Chamar Elevador | 
|-------------------|-------------------------|
| Função            | Chamar Elevador  | 
| Atores            | Usuário Comum | 
| Pré-condição      |  - |
| Pós-condição      | Chegar ao andar desejado. |
| Fluxo Principal   | 1. Na botoeira externa, o usuário seleciona o andar desejado. <br> 2. O sistema informa no display a letra correspondente do elevador que o usuário utilizará e o sentido do elevador. |
| Fluxo Alternativo | 1. O usuário deseja acessar o andar VIP. <br> 2. O sistema solicita o reconhecimento facial. <br> 3. Caso reconhecido, o sistema informa no display a letra correspondente do elevador que o usuário utilizará e o sentido do elevador.  |
| Fluxo de Exceção  | 1.1. O usuário tenta chamar o elevador enquanto um emergência foi identificada. <br> 1.2. O sistema emite um aviso no display que o elevador está parado. <br> <br> 2.1. O usuário enquanto está dentro do elevador, identifica uma situação de emergência. <br> 2.2. O usuário aciona o botão de emergência. <br> 2.3. O elevador automaticamente se direciona ao andar mais próximo e abre as portas.<br> 2.4. Extensão para o passo 5.3 do caso de uso 03. <br><br> 3.1. O usuário deseja acessar o andar VIP <br> 3.2. O sistema solicita o reconhecimento facial. <br> 3.3. O usuário não é reconhecido, portanto, seu acesso é negado.  |

## UC - 03 Configurar Elevadores 
| Identificação     | UC - 03 Configurar Elevadores | 
|-------------------|-------------------------|
| Função            | Configurar Elevadores  | 
| Atores            | Usuário Controlador| 
| Pré-condição      | Possuir acesso as funções que deseja configurar. |
| Pós-condição      | As funções dos elevadores estarem configuradas. |
| Fluxo Principal   | 1. O usuário informa o CPF e a senha pré cadastrados pelo usuário master e seleciona a função que deseja alterar.|
| Fluxo Alternativo | 1.1. O usuário seleciona a opção de configurar logs o qual registra no sistema todas as ações realizadas pelo elevador. <br><br> 2.1. O usuário configura quais elevadores atenderão determinados andares. <br><br> 3.1. O usuário de controle deverá fazer o cadastro do reconhecimento facial do usuário comum que tem acesso ao andar VIP no sistema. <br><br> 4.1. O usuário configura a sensibilidade do sensor de fumaça e quando detectada os elevadores automaticamente se direcionam ao andar zero e abrem as portas. <br><br> 5.1. O usuário deve configurar um detector de presença no interior do elevador. <br> 5.2. O usuário configura no sistema que ao botão de emergência ser acionado, o elevador deve se direcionar ao andar mais próximo e abrir as portas. <br> 5.3. O detector de presença, ao identificar que não tem mais nenhuma pessoa no elevador, o mesmo deve fechar as portas e permanecer parado. |
| Fluxo de Exceção  | 1. As credenciais do usuário de controle não estarem habilitadas para ele realizar determinadas configurações. <br> 2. O usuário de controle deve solicitar liberação para o usuário master. <br> 3. Retorna ao passo 1 do fluxo de exceção do caso de uso 01.|
