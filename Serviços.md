
| Tarefa                    | Serviço Pagamento                    |
|---------------------------|--------------------------------------|
| Entidade                  |  Pagamento                           | 
| Utilitários               | Obter Forma de Pagamento; Inserir Pagamento; Inserir Forma de Pagamento |


![image](https://github.com/ccfei652/MotoRent/assets/143043797/816951c9-94c2-48f4-b92a-980a2a762f72)


### Entidade:
| Pagamento | Renovação | Locação | Cliente |
|-----------|-----------|---------|---------|
| Inserir Pagamento | Inserir Renovação | Inserir Locação | Inserir Cliente |
| Inserir Dados de Pagamento | Inserir Intenção de Renovação | Inserir Plano de Locação | Obter Dados Cliente |
| Obter Forma de Pagamento | Obter Intenção de Renovação | Inserir Protocolo de Aluguel | Validar Dados Cliente |
| | Enviar Renovação para Seguradora | Inserir Modelo de Motocicleta | |
| | Enviar Notificação de Renovação | Registrar Entrega de Motocicleta | |

### Tarefa:
| Pagamento | Renovação | Locação | Cliente |
|-----------|-----------|---------|---------|
| Efetuar Pagamento | Processar Renovação | Gerenciar Locação | Gerenciar Cliente |
| Coletar Informações de Pagamento | Enviar Notificação de Renovação | Configurar Aluguel | Verificar Existência de Cliente |
| | Verificar Elegibilidade para Renovação | Entregar Veículo | Validar Dados de Cliente |
| | | Obter Informações de Locação | |

### Utilitários:
| Validação | Comunicação | Registro |
|-----------|-------------|----------|
| Validar Dados | Enviar Notificação | Registrar Transação |
| Verificar Consistência | Receber Resposta | Registrar Evento |
| Verificar Integridade | Gerar Alerta | Manter Histórico |
