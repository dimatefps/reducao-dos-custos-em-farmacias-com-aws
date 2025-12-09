# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data:** 09/12/2025  
**Empresa:** Abstergo Industries  
**Responsável:** Matheus Rabelo  

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries, realizado por Matheus Rabelo. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar diminuição de custos imediatos.

## Descrição do Projeto
O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:

Etapa 1: 
- **Amazon RDS**
- **Foco da ferramenta:** Gerenciamento de Banco de Dados Relacional com redução de tarefas administrativas.
-  **Descrição de caso de uso:** Utilização do Amazon RDS para armazenar dados críticos da farmácia, como o cadastro de pacientes, histórico de receitas e, principalmente, o controle de estoque de medicamentos.
    - *Impacto no Custo:* Elimina a necessidade de comprar e manter servidores físicos dedicados apenas para o banco de dados. O uso de "Reserved Instances" (Instancias Reservadas) para o banco de dados de produção garantirá um desconto significativo em comparação ao modelo on-premise.

Etapa 2: 
- **Amazon EC2**
- **Foco da ferramentas:** Hospedagem de aplicação com Escalabilidade Automática (Auto Scaling).
- **Descrição de caso de uso:** Hospedagem da plataforma virtual de e-commerce e do sistema interno de gestão (ERP) da farmácia.
    - *Impacto no Custo:* Implementação do Auto Scaling Group. Isso permite que a farmácia tenha mais servidores ligados apenas durante picos de acesso (como em promoções ou horários comerciais) e reduza a capacidade automaticamente durante a madrugada, pagando apenas pelo que for efetivamente consumido (modelo Pay-as-you-go)

Etapa 3: 
- **Amazon S3 (Simple Storage Service)**
- **Foco da ferramentas:** Armazenamento escalável, durável e de baixo custo
- **Descrição de caso de uso:** Armazenamento de arquivos estáticos do site (imagens dos produtos/medicamentos) e arquivamento seguro de receitas digitalizadas e notas fiscais antigas (Backups).
    - *Impacto no Custo:* Configuração de Lifecycle Policies (Políticas de Ciclo de Vida) para mover automaticamente arquivos antigos (ex: receitas de 5 atrás) para classes de armazenamento mais baratas, como o S3 Glacier, reduzindo drasticamente o custo de arquivamento de longo prazo.


## Conclusão
A implementação de ferramentas na empresa *Abstergo Industries tem como **esperado a redução de custos operacionais (OpEx) em detrimento de gastos de capital (CapEx), além de garantir alta disponibilidade do sistema de vendas.*** Isso aumentará a eficiência e a produtividade da empresa, permitindo foco no atendimento ao cliente em vez manutenção de hardware. Recomenda-se a contiuidade da utilização das ferramentas implementadas e a busca por novas tecnologias, como AWS Lambda para automações futuras sem servidor.

## Anexos

1. Matriz de Custos: On-Premise vs. AWS (Estimativa TCO).
2. Diagrama de Arquitetura da Solução.
3. Manual de Boas Práticas de Segurança (focado em dados de saúde/LGPD)

**Assinatura do Responsável pelo Projeto:**

Matheus Rabelo