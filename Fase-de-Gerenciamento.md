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


---
### Métricas de Negócio

**Taxa de Utilização das Motocicletas:** Esta métrica avalia a proporção de tempo em que as motocicletas estão sendo utilizadas em relação ao tempo total disponível. Uma alta taxa de utilização não apenas indica uma demanda saudável pelo serviço, mas também contribui para a melhoria da mobilidade urbana ao reduzir o tráfego nas vias. Quanto mais motocicletas estiverem em uso, menos veículos estarão circulando nas estradas, ajudando a diminuir congestionamentos e melhorar o fluxo de tráfego.

**Taxa de Conversão de Locações Online:** Essa métrica calcula a proporção de visitantes do site ou usuários do aplicativo que realizam uma locação online em relação ao total de visitantes ou usuários. Ao permitir que os usuários reservem e aluguem motocicletas facilmente pela internet, essa métrica contribui para a flexibilidade na locação de veículos e para a conveniência dos usuários que precisam se locomover. Uma alta taxa de conversão reflete a eficácia da plataforma online em oferecer uma experiência intuitiva e conveniente para os usuários.

**Tempo Médio de Processamento de Locações:** Este indicador avalia o tempo médio que leva desde o início do processo de locação até a sua conclusão. Um processo rápido e ágil não só proporciona conveniência para os usuários ao acessarem rapidamente as motocicletas quando necessário, mas também contribui para a redução da superlotação no transporte público. Ao oferecer uma alternativa de locomoção eficiente e acessível, o serviço de locação de motocicletas pode ajudar a aliviar a sobrecarga nos sistemas de transporte público.

**Índice de Satisfação do Cliente:** Esta métrica é obtida por meio de pesquisas de satisfação do cliente ou avaliações pós-locação. Ela mede o nível de satisfação dos clientes com o serviço prestado, incluindo aspectos como a qualidade das motocicletas, a facilidade de uso da plataforma de locação e a conveniência do processo. Um alto índice de satisfação não só contribui para a fidelização dos clientes, mas também pode levar à criação de uma nova fonte de renda extra para a empresa, através da recomendação e da reputação positiva do serviço.