## AS/IS
![BPMN](https://github.com/ccfei652/MotoRent/assets/143043797/34caddc1-611c-4e13-b53c-6c76a093cd55)

## To BE

### Alugar Moto
Dados de entrada - Modelo da motocicleta e planos para locação 
<br>
<br>
Sequência de atividades - O sistema exibi modelos de motocicletas disponíveis para locação para o cliente, o mesmo escolhe o modelo desejado, o sistema busca planos de locação para modelo escolhido, o cliente escolhe o plano e o sistema o redireciona para a etapa de pagamento.<br>
<br>
Dados de saída - Modelo e Plano Escolhido<br>

![aluguelDeMoto](https://github.com/ccfei652/MotoRent/assets/143043797/33a1877f-024c-4d0c-bef7-e08a0805f9fa)

### Pagamento
Dados de entrada - Forma de pagamento, como cartão de crédito/débito ou PIX<br>
<br>
Sequência de atividades - Cliente escolhe a forma de pagamento(cartão de crédito/débito ou PIX), após o preenchimento dos dados de pagamento o cliente submete o mesmo. O sistema da MotoRent recebe os dados de pagamento e enviar para o sistema do Pagar.me para que a transação seja realizada e validada.  <br>
<br>
Dados de saída - Confirmação de Pagamento<br>

![Pagamento](https://github.com/ccfei652/MotoRent/assets/143043797/f0c92618-fea6-49fe-bb4d-d5938ec5374f)

### Alugar Moto - Retirada da Motocicleta
<br>
Dados de entrada - Protocolo de Aluguel<br>
<br>
Sequência de atividades - Cliente demonstra protocolo de aluguel, um funcionário da MotoRent valida o protocolo no sistema, caso o sistema encontre o protocolo, o sistema informa a seguradora sobre a retirada e o funcionário entrega a moto ao cliente. Caso o sistema não encontre o protocolo é informado o cliente que o protocolo não existe.
<br>
<br>
Dados de saída - N/A<br>

![retirada](https://github.com/ccfei652/MotoRent/assets/143043797/fe55f13f-eb1e-44e2-9880-271e65bd9721)

### Devolução da Motocicleta (Sem Renovação de plano)
Dados de entrada - Intenção de não renovar o plano<br>
<br>
Sequência de atividades - Sistema enviai uma notificação de vencimento e cliente opta por não renovar. O cliente realiza a devolução da moto, um funcionário do MotoRent verifica a data de entrega e se existe multas. Após essa primeira validação, é verificado se a motocicleta possuí danos, caso tenha, a mesma é enviada para a seguradora para uma revisão e conserto, caso a motocicleta não tenha danos, é registrado no sistema a devolução da motocicleta. <br>
<br>
Dados de saída - Registro de motocicleta como disponível para aluguel.

![devolucao_sem_renovacao](https://github.com/ccfei652/MotoRent/assets/143043797/708ad3d7-962c-4076-9c30-9564e13e9d4f)

### Renovação de plano
Dados de entrada - Confirmação de renovação de plano<br>
<br>
Sequência de atividades - O sistema envia uma notificação antes do vencimento do plano, o cliente terá a opção de renovar ou não o mesmo. Caso o cliente optar pela renovação, o sistema registra a intenção do cliente, informa a seguradora e redireciona o cliente para a etapa de pagamento.<br>
<br>
Dados de saída - Protocolo de Renovação<br>
![renovacaoDePlano](https://github.com/ccfei652/MotoRent/assets/143043797/5e93c0a3-8808-4798-9f55-9e601f1c7afc)

### Cadastro e Login
Dados de entrada: <br>
Login - Email e senha <br>
Cadastro - Email, senha, CNH e comprovante de residência<br>
<br>
Sequência de atividades: <br>
<br>
Login - O cliente irá inserir seu email e sua senha na área de login, logo após o sistema do MotoRent irá validar se ambos estão corretos, com a validação positiva é realizado o login do mesmo, caso a validação seja negativa o sistema pede para que o cliente preencha os dados novamente.<br>
<br>
Cadastro - O cliente irá inserir um email para cadastro, criar uma senha, enviar sua CNH frente e verso e um comprovante de residência. Após submeter o envio dos dados, o sistema realiza uma validação, caso a validação seja positiva o cadastro do cliente é realizado, caso a validação seja negativa o sistema pede para que o cliente preencha os dados novamente.<br>
<br>
Dados de saída  <br>
Mensagem de sucesso ou falha
![Cadastro](https://github.com/ccfei652/MotoRent/assets/143043797/fb1771e8-6b40-48d6-878d-488f5cbdc65f)
