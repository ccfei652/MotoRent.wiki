### Operações Candidata
![image](https://github.com/ccfei652/MotoRent/assets/143043797/9af88a19-1993-41c0-be6d-b07c77e0b60a)




### Serviço Pagamento
![image](https://github.com/ccfei652/MotoRent/assets/143043797/9bedbeb4-fa82-4495-be0c-c6d91cb81cd8)


### Serviço Renovação
![image](https://github.com/ccfei652/MotoRent/assets/143043797/aedf3af9-aaaa-44bc-a306-7751deea281f)


### Serviço Cliente
![image](https://github.com/ccfei652/MotoRent/assets/143043797/d6ac7717-4cea-4374-bf8d-ab5c835c13d0)


### Serviço Motocicleta
![image](https://github.com/ccfei652/MotoRent/assets/143043797/ee022b6b-40c1-4dd6-8d13-9ad453e450fa)


### Serviço Locação
![image](https://github.com/ccfei652/MotoRent/assets/143043797/81dce68a-3d51-4907-8307-3e34a96554c1)



## Camada de Abstração
![image](https://github.com/ccfei652/MotoRent/assets/143043797/bf6a1b80-cd04-49fe-acf6-e12cc0446a29)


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
