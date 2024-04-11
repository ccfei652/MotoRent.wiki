### Serviço Pagamento
![image](https://github.com/ccfei652/MotoRent/assets/143043797/c870d651-cadd-4e57-b823-39a317163ac1)


### Serviço Renovação
![image](https://github.com/ccfei652/MotoRent/assets/143043797/348de02d-a998-4640-826b-893988eb5870)


### Serviço Cliente
![image](https://github.com/ccfei652/MotoRent/assets/143043797/581b081c-3506-405f-862c-c6ea6e0928ff)


### Serviço Locação
![image](https://github.com/ccfei652/MotoRent/assets/143043797/d375183f-cb77-4dad-8415-911149d4109c)



## Camada de Abstração
![image](https://github.com/ccfei652/MotoRent/assets/143043797/706924e4-de5f-449f-9b13-3d2bf49a1998)


## Tabela de Reuso
| Serviço Candidato | Operação Candidata              | Cenário de Reuso               | Gaps                        |
|-------------------|--------------------------------|--------------------------------|-----------------------------|
| Pagamento         | Obter Forma de pagamento       | Operação não existente        | Deve ser desenvolvida      |
|                   | Inserir Pagamento              | Reuso possível                |                             |
|                   | Inserir Dados de Pagamento     | Reuso possível                |                             |
| Renovação         | Enviar Notificação de Renovação| Operação não existente        | Deve ser desenvolvida      |
|                   | Obter Plano de Locação         | Operação não existente        | Deve ser desenvolvida      |
|                   | Inserir Intenção de Renovação  | Operação não existente        | Deve ser desenvolvida      |
|                   | Obter Intenção de renovação    | Operação não existente        | Deve ser desenvolvida      |
|                   | Enviar Renovação para Seguradora | Operação não existente      | Deve ser desenvolvida      |
|                   | Inserir Renovação              | Operação não existente        | Deve ser desenvolvida      |
| Locação           | Consultar Modelos de Motocicletas | Operação não existente     | Deve ser desenvolvida      |
|                   | Consultar Planos de Locação    | Operação não existente        | Deve ser desenvolvida      |
|                   | Inserir Modelo de Motocicleta  | Operação não existente        | Deve ser desenvolvida      |
|                   | Inserir Plano de Locação       | Operação não existente        | Deve ser desenvolvida      |
|                   | Buscar Protocolo de Aluguel    | Operação não existente        | Deve ser desenvolvida      |
|                   | Inserir Protocolo de Aluguel   | Operação não existente        | Deve ser desenvolvida      |
|                   | Aplicar Seguro                 | Operação não existente        | Deve ser desenvolvida      |
|                   | Registrar entrega de motocicleta | Operação não existente       | Deve ser desenvolvida      |
|                   | Inserir Locação                | Operação não existente        | Deve ser desenvolvida      |
| Cliente           | Inserir Cliente                | Operação não existente        | Deve ser desenvolvida      |
|                   | Obter Dados Cliente            | Operação não existente        | Deve ser desenvolvida      |
|                   | Validar Dados Cliente          | Operação não existente        | Deve ser desenvolvida      |
