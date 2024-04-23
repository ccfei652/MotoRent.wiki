## Lista de Riscos

**Risco - Pessoas (Cliente, Equipe, Mercado):**
* Cliente não sentir segurança em anexar sua CNH no sistema de cadastro, assim gerando baixa demanda. **(Cliente)**
* Não conseguir fechar uma parceria com alguma Seguradora, devido alto custo ou análise de mercado notando algum tipo de desvantagem. **(Mercado)**
* Concessionária não aceitar o contrato para fornecer as motos para locação. **(Mercado)**
* Algum membro da equipe não estar comprometido com o projeto. **(Equipe)**

**Risco - Projeto (requisitos, processo, orçamento, cronograma):**
* Indisponibilidade dos 3 tipos de motocicleta. **(Requisitos)**
* Alto custo na utilização dos serviços terceiros, tais como o planos da Seguradora e Concessionária para o fornecimento de motocicletas. **(Orçamento)**
* Escopo mal definido ou em constante mudança pode levar a atrasos no cronograma e aumento dos custos do projeto. **(Cronograma)**

**Risco - Tecnologia (experiência com a tecnologia, hardware e software):**
* Vulnerabilidades de segurança, como ataques de hackers ou vazamento de dados de clientes. **(Experiência com a tecnologia)**
* Indisponibilidade do sistema por falta de escalabilidade de recurso. **(Hardware)**
* Bugs ou falhas no pagamento, por oscilações com o gateway da Pagar.me levando à problemas da funcionalidade, segurança ou desempenho. **(Software)**


## Tabela de Riscos Priorizados
| ID    | Risco                                                                                                          | Probabilidade | Impacto | Importância |
|-------|----------------------------------------------------------------------------------------------------------------|---------------|---------|-------------|
| RISK1 | Cliente não sentir segurança em anexar sua CNH no sistema de cadastro, assim gerando baixa demanda. (Cliente) | Média         | Alto    | Alto        |
| RISK2 | Não conseguir fechar uma parceria com alguma Seguradora, devido alto custo ou análise de mercado notando algum tipo de desvantagem. (Mercado) | Baixa | Alto | Média |
| RISK3 | Concessionária não aceitar o contrato para fornecer as motos para locação. (Mercado)                          | Baixa         | Alto    | Média       |
| RISK4 | Algum membro da equipe não estar comprometido com o projeto. (Equipe)                                           | Média         | Médio   | Média       |
| RISK5 | Indisponibilidade dos 3 tipos de motocicleta. (Requisitos)                                                     | Baixa         | Alto    | Média       |
| RISK6 | Alto custo na utilização dos serviços terceiros, tais como o planos da Seguradora e Concessionária para o fornecimento de motocicletas. (Orçamento) | Média | Alto | Alto |
| RISK7 | Escopo mal definido ou em constante mudança pode levar a atrasos no cronograma e aumento dos custos do projeto. (Cronograma) | Baixa | Alto | Média |
| RISK8 | Vulnerabilidades de segurança, como ataques de hackers ou vazamento de dados de clientes. (Experiência com a tecnologia) | Alta | Alto | Alto |
| RISK9 | Indisponibilidade do sistema por falta de escalabilidade de recurso. (Hardware)                                | Média         | Alto    | Alto        |
| RISK10| Bugs ou falhas no pagamento, por oscilações com o gateway da Pagar.me levando à problemas da funcionalidade, segurança ou desempenho. (Software) | Alta | Alto | Alto |

## Tabela de Mitigação de probabilidade
| Risco                                                                                                           | Fonte                    | Causa do Risco                                                                    | Plano de Redução de Probabilidade                                                           |
|-----------------------------------------------------------------------------------------------------------------|--------------------------|------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|
| Cliente não sentir segurança em anexar sua CNH no sistema de cadastro, gerando baixa demanda.                 | Cliente                  | Falta de confiança na segurança do sistema de cadastro para anexar documentos sensíveis, como a CNH. | Implementar medidas de segurança robustas, como criptografia de ponta a ponta e certificados SSL. |
| Algum membro da equipe não estar comprometido com o projeto.                                                   | Equipe                   | Falta de comprometimento de um ou mais membros da equipe com os objetivos e metas do projeto. | Realizar reuniões regulares para alinhar expectativas, definir responsabilidades claras e incentivar a colaboração. |
| Alto custo na utilização dos serviços terceiros para fornecimento de motocicletas.                            | Orçamento                | Elevados custos associados aos planos da Seguradora e Concessionária para fornecimento de motocicletas. | Realizar uma análise detalhada de custo-benefício e buscar alternativas mais econômicas ou negociação de preços. |
| Vulnerabilidades de segurança, como ataques de hackers ou vazamento de dados de clientes.                     | Experiência com a tecnologia | Falhas na proteção contra ataques cibernéticos e vazamentos de dados devido a vulnerabilidades de segurança. | Implementar medidas de segurança robustas, como firewalls, sistemas de detecção de intrusão e auditorias de segurança. |
| Indisponibilidade do sistema por falta de escalabilidade de recurso.                                           | Hardware                 | Insuficiência de recursos de hardware para atender à demanda crescente, levando à indisponibilidade do sistema. | Realizar análise de capacidade e escalabilidade para dimensionar corretamente os recursos conforme a demanda prevista. |
| Bugs ou falhas no pagamento devido a oscilações no gateway da Pagar.me.                                       | Software                 | Problemas de funcionalidade, segurança ou desempenho devido a bugs ou falhas no pagamento relacionados ao gateway. | Realizar testes extensivos, incluindo testes de integração com o gateway de pagamento, e manter atualizações regulares. |

## Tabela de Mitigação de Impacto

| Risco                                                                                                                | Fonte                  | Efeito                                                                                       | Plano de Redução de Impacto                                                                                                                                                             |
|----------------------------------------------------------------------------------------------------------------------|------------------------|-----------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Cliente não sentir segurança em anexar sua CNH no sistema de cadastro, assim gerando baixa demanda.               | Cliente                | Baixa demanda devido à falta de confiança do cliente em fornecer sua CNH.                   | Implementar medidas de segurança adicionais no sistema de cadastro. Fornecer informações claras sobre como a CNH será utilizada.                                                          |
| Não conseguir fechar uma parceria com alguma Seguradora, devido alto custo ou análise de mercado notando algum tipo de desvantagem. | Mercado                | Falta de parceria com seguradoras devido a custos elevados ou desvantagens identificadas na análise de mercado. | Realizar análise detalhada do mercado para identificar potenciais parceiros, negociando com diversas seguradoras.                                                                     |
| Concessionária não aceitar o contrato para fornecer as motos para locação.                                           | Mercado                | Falha na obtenção de motos para locação devido à recusa da concessionária em aceitar o contrato. | Realizar análise detalhada do mercado para identificar potenciais parceiros, negociar com diversas concessionárias.                                                                   |
| Algum membro da equipe não estar comprometido com o projeto.                                                         | Equipe                 | Falta de comprometimento de um membro da equipe pode afetar o andamento e a qualidade do projeto. | Realizar dailys e reuniões semanais para alinhar objetivos, expectativas e desenvolvimento da equipe. Utilizar uma ferramenta de gerenciamento de projetos, como o Azure DevOps e o Jira. |
| Indisponibilidade dos 3 tipos de motocicleta.                                                                       | Requisitos             | Indisponibilidade dos tipos necessários de motocicletas para o serviço de locação.            | Diversificar fornecedores para garantir disponibilidade de diferentes tipos de motocicletas. Manter uma comunicação regular com os fornecedores para monitoramento do estoque.               |
| Alto custo na utilização dos serviços terceiros, tais como os planos da Seguradora e Concessionária para o fornecimento de motocicletas. | Orçamento              | Custos elevados associados aos serviços de seguradoras e concessionárias podem impactar a viabilidade financeira do projeto. | Realizar análise de custo-benefício das perceirias e buscar outras alternativas com custos melhores.                                                                                    |
| Escopo mal definido ou em constante mudança pode levar a atrasos no cronograma e aumento dos custos do projeto.      | Cronograma             | Mudanças frequentes ou escopo mal definido podem resultar em atrasos e aumento de custos.      | Realizar uma análise detalhada do escopo no início do projeto e documentar claramente os requisitos. Utilizar uma ferramenta de gerenciamento de projetos como o Jiraou Azure DevOps. |
| Vulnerabilidades de segurança, como ataques de hackers ou vazamento de dados de clientes.                           | Experiência com a tecnologia | Possibilidade de violação da segurança dos dados dos clientes, resultando em perda de confiança e danos à reputação. | Implementar medidas de segurança robustas, como criptografia de dados e protocolos de segurança, realizar testes de segurança e auditorias externas.                                |
| Indisponibilidade do sistema por falta de escalabilidade de recursos.                                                | Hardware               | Falta de escalabilidade dos recursos pode resultar em indisponibilidade do sistema durante picos de uso. | Realizar análise de capacidade e processamento do sistema, verificar a possibilidade de implementar serviços em nuvem. Monitorar o desempenho e realizar testes de estresse do sistema. |
| Bugs ou falhas no pagamento, por oscilações com o gateway da Pagar.me levando à problemas da funcionalidade, segurança ou desempenho. | Software               | Problemas relacionados ao processamento de pagamentos podem afetar a funcionalidade, segurança e desempenho do sistema. | Realizar testes de integração com o gateway de pagamento da Pagar.me para diversos cenários, verificar possíveis bugs e gaps na integração.                                            |


## Monitoramento do risco com serviços

|   ID    |   Risco                                                                                     |           Serviços           |
|---------|---------------------------------------------------------------------------------------------|------------------------------|
| RISK1   | Cliente não sentir segurança em anexar sua CNH no sistema de cadastro, assim gerando baixa demanda. | Serviço Cliente                      |
| RISK2   | Não conseguir fechar uma parceria com alguma Seguradora, devido alto custo ou análise de mercado notando algum tipo de desvantagem. | Serviço de locação           |
| RISK3   | Concessionária não aceitar o contrato para fornecer as motos para locação.                 | Serviço de locação           |
| RISK5   | Indisponibilidade dos 3 tipos de motocicleta.                                               | Serviço de locação           |
| RISK6   | Alto custo na utilização dos serviços terceiros, tais como o planos da Seguradora e Concessionária para o fornecimento de motocicletas. | Serviço de Locação           |
| RISK8   | Vulnerabilidades de segurança, como ataques de hackers ou vazamento de dados de clientes. | Serviço Cliente e Pagamento  |
| RISK10  | Bugs ou falhas no pagamento, por oscilações com o gateway da Pagar.me levando à problemas da funcionalidade, segurança ou desempenho. | Serviço de pagamento         |

