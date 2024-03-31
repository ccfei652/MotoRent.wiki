## AS/IS
![BPMN](https://github.com/ccfei652/MotoRent/assets/143043797/34caddc1-611c-4e13-b53c-6c76a093cd55)

## To BE

### Locação da Motocicleta
Dados de entrada - Escolha de modelo da motocicleta, planos para locação <br>
Sequência de atividades - Exibir modelos de motocicletas disponíveis para locação, Escolher Modelo de Motocicleta, Buscar Planos de locação para modelo escolhido, Exibição do Plano e Escolha de locação<br>
Dados de saída - Modelo e Plano Escolhido<br>

![locacao](https://github.com/ccfei652/MotoRent/assets/143043797/a56f9a17-6dca-4492-b006-1613a01e6dd6)<br>

### Pagamento
Dados de entrada - Forma de Pagamento<br>
Sequência de atividades - Escolha a forma de Pagamento, Efetua pagamento e Processa Pagamento <br>
Dados de saída - N/A<br>
![Pagamento](https://github.com/ccfei652/MotoRent/assets/143043797/f0c92618-fea6-49fe-bb4d-d5938ec5374f)

### Retirada da Motocicleta
Dados de entrada - Protocolo de Aluguel<br>
Sequência de atividades - Demonstra protocolo de aluguel, busca protocolo, informa seguradora, entrega a motocicleta.<br>
Dados de saída - N/A<br>
![retirada](https://github.com/ccfei652/MotoRent/assets/143043797/fe55f13f-eb1e-44e2-9880-271e65bd9721)

### Devolução da Motocicleta (Sem Renovação de plano)
Dados de entrada - Registro de devolução<br>
Sequência de atividades - Enviar Lembrete de vencimento, registrar devolução de motocicleta;<br>
Dados de saída - Registro de retorno<br>
![devolucao_sem_renovacao](https://github.com/ccfei652/MotoRent/assets/143043797/708ad3d7-962c-4076-9c30-9564e13e9d4f)

### Renovação de plano
Dados de entrada - Renovação de plano<br>
Sequência de atividades - Informar renovação de plano, registra devolução e estende seguro<br>
Dados de saída - Protocolo de Renovação<br>
![devolucao_com_renovacao](https://github.com/ccfei652/MotoRent/assets/143043797/40edac18-75ef-4343-b76b-7496dd0730bd)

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
