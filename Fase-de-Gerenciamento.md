### Métricas, Alertas e Ações Corretivas para o Serviço de Locação

**1 - Métrica:**
- Tempo médio de operações: Medir o tempo de resposta para todas as operações do serviço de locação, assegurando que o tempo de resposta esteja dentro do SLA de 900ms.

**Alerta:**
- Enviar um e-mail alertando a performance para a equipe de suporte, caso o tempo médio para obter dados de locação ultrapassar exceder 900ms.

**Possível Incidência:**
- Gerar TimeOut nas aplicações, gerando um efeito cascata.

**Ação Corretiva:**
- Analisar e otimizar o código do serviço, verificar a infraestrutura de rede e, se necessário, escalar os recursos de hardware.

---



**2 - Métrica:**
- Taxa de erros: Monitorar códigos HTTP 400 e 500 para todas as operações, garantindo que a taxa de erro seja mínima.

**Alerta:**
- Exibir um alerta crítico no dashboard de gerenciamento e enviar um e-mail de alerta para a equipe de suporte caso a taxa de erros superar 5% em um período de 5 minutos.

**Possível Incidência:**
- Cliente receber erro em tela no momento da contratação do serviço, prejudicando a experiência do usuário.

**Ação Corretiva:**
- Realizar uma análise detalhada dos logs do IIS e EventViewer, e implementar tratativa de exceções.

---

**3 - Métrica:**
- Disponibilidade do serviço: Monitorar a disponibilidade do serviço locação, garantindo um uptime próximo a 100%.

**Alerta:**
- Exibir um alerta crítico no dashboard de gerenciamento e enviar um e-mail de alerta para a equipe de suporte caso a disponibilidade cair abaixo de 99,9%.

**Possível Incidência:**
- Queda na disponibilidade da API, tornando o serviço indisponível para os usuários gerando assim uma desistência na locação por parte do cliente.

**Ação Corretiva:**
- Realizar análise de desempenho do sistema, ajustar a configuração do servidor, otimizar código ou implementar caching de dados.
