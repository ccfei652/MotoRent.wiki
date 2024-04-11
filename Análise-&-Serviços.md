### Serviço Pagamento
![image](https://github.com/ccfei652/MotoRent/assets/143043797/c870d651-cadd-4e57-b823-39a317163ac1)


### Serviço Renovação
![image](https://github.com/ccfei652/MotoRent/assets/143043797/0eaf6655-2b4e-4ef9-82c0-563ff4493e6c)


### Serviço Cliente
![image](https://github.com/ccfei652/MotoRent/assets/143043797/581b081c-3506-405f-862c-c6ea6e0928ff)

### Serviço Locação
![image](https://github.com/ccfei652/MotoRent/assets/143043797/d375183f-cb77-4dad-8415-911149d4109c)



## Camada de Abstração
![image](https://github.com/ccfei652/MotoRent/assets/143043797/706924e4-de5f-449f-9b13-3d2bf49a1998)


## Tabela de Reuso
| Serviço Candidato | Operação Candidata              | Cenário de Reuso                                      |
|-------------------|--------------------------------|-------------------------------------------------------|
| Pagamento         | Obter Forma de pagamento       | Operação não existente                                |
|                   | Inserir Pagamento              | Operação realizada por um serviço                     |
|                   | Inserir Dados de Pagamento     | Operação realizada por um serviço                     |
| Renovação         | Enviar Notificação de Renovação| Operação não existente                                |
|                   | Obter Plano de Locação         | Operação não existente                                |
|                   | Inserir Intenção de Renovação  | Operação não existente                                |
|                   | Obter Intenção de renovação    | Operação não existente                                |
|                   | Enviar Renovação para Seguradora | Operação não existente                              |
|                   | Inserir Renovação              | Operação não existente                                |
| Locação           | Consultar Modelos de Motocicletas | Operação não existente                             |
|                   | Consultar Planos de Locação    | Operação não existente                                |
|                   | Inserir Modelo de Motocicleta  | Operação não existente                                |
|                   | Inserir Plano de Locação       | Operação não existente                                |
|                   | Buscar Protocolo de Aluguel    | Operação não existente                                |
|                   | Inserir Protocolo de Aluguel   | Operação não existente                                |
|                   | Aplicar Seguro                 | Operação não existente                                |
|                   | Registrar entrega de motocicleta | Operação não existente                               |
|                   | Inserir Locação                | Operação não existente                                |
| Cliente           | Inserir Cliente                | Operação não existente                                |
|                   | Obter Dados Cliente            | Operação não existente                                |
|                   | Validar Dados Cliente          | Operação não existente                                |

