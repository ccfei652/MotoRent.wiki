### Métricas, Alertas e Ações Corretivas para o Serviço de Locação

**Operação: Obter Dados de Locação**

**Métrica:**
- Tempo Médio para Obter Dados de Locação deve ser de 900 milisegundos.

**Alerta:**
- Enviar um alerta para o e-mail da equipe de suporte caso o tempo médio para obter dados de locação ultrapassar 900 milisegundos.

**Possível Incidência:**
- Sobrecarga no sistema de gerenciamento de dados ou problemas de conexão com o banco de dados.

**Ação Corretiva:**
- Escalar horizontalmente o sistema de banco de dados, otimizar consultas ou otimizar a infraestrutura de rede.

---

**Operação: Atualizar Status de Entrega da Motocicleta**

**Métrica:**
- Taxa de Sucesso na Atualização do Status de Entrega da Motocicleta deve ser superior a 95%.

**Alerta:**
- Enviar um alerta para o e-mail da equipe de suporte caso a taxa de sucesso na atualização do status de entrega cair abaixo de 95%.

**Possível Incidência:**
- Problemas de integração com sistemas de logística ou falhas de comunicação entre o serviço de locação e outros sistemas.

**Ação Corretiva:**
- Realizar uma análise detalhada dos logs, implementar correções de bugs ou atualizar integrações.

---

**Operação: Registrar Locação**

**Métrica:**
- Tempo Médio de Resposta para Registrar uma Locação deve ser de 900 milisegundos.

**Alerta:**
- Enviar um alerta se o tempo médio de resposta para registrar uma locação exceder 5 segundos.

**Possível Incidência:**
- Sobrecarga do servidor, problemas de desempenho no serviço de locação ou ineficiência no processamento das solicitações.

**Ação Corretiva:**
- Realizar análise de desempenho do sistema, ajustar a configuração do servidor, otimizar código ou implementar caching de dados.
