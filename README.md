☁️ Semana do Desenvolvedor AWS
📖 Sobre o Projeto

Durante a Semana do Desenvolvedor AWS foi desenvolvida uma solução completa baseada em arquitetura orientada a eventos utilizando serviços gerenciados da AWS.

Ao longo de 4 dias foram implementados fluxos de validação de arquivos, recebimento de pedidos, processamento assíncrono, alteração e cancelamento de pedidos, aplicando conceitos de Serverless, Event-Driven Architecture, Observabilidade e Resiliência.

🏗️ Arquitetura Geral

A solução foi construída utilizando serviços gerenciados da AWS para garantir escalabilidade, desacoplamento, observabilidade e alta disponibilidade.

🚀 Tecnologias Utilizadas
Amazon S3
Amazon SNS
Amazon SQS
Amazon EventBridge
AWS Lambda
Amazon DynamoDB
Amazon API Gateway
Amazon CloudWatch
AWS IAM
AWS Elastic Beanstalk

📅 Dia 1 – Validação de Arquivos JSON
Arquitetura

Objetivo

Receber arquivos JSON enviados ao Amazon S3 e validar automaticamente sua estrutura.

Fluxo
Upload do arquivo no S3
Evento enviado para SQS
Lambda executa validação
Resultado salvo no DynamoDB
SNS envia notificações
Logs enviados ao CloudWatch
Serviços Utilizados

Amazon S3
Amazon SQS
AWS Lambda
Amazon SNS
Amazon DynamoDB
CloudWatch
Aprendizados
Integração entre serviços AWS
Processamento orientado a eventos
Validação automática de arquivos
Notificações assíncronas

📅 Dia 2 – Recebimento de Pedidos
Arquitetura

Objetivo
Criar uma API para recebimento de pedidos e publicação de eventos.

Fluxo
Cliente envia requisição
API Gateway recebe o pedido
Evento é publicado no EventBridge
Pedido é enviado para fila FIFO
CloudWatch registra toda a operação

Serviços Utilizados
API Gateway
EventBridge
Amazon SQS FIFO
CloudWatch
Aprendizados
APIs Serverless
EventBridge
Mensageria com filas FIFO
Arquiteturas desacopladas

📅 Dia 3 – Processamento de Pedidos
Arquitetura

Objetivo
Consumir mensagens da fila e persistir os pedidos.

Fluxo
SQS recebe pedidos
Lambda processa mensagens
Dados são persistidos no DynamoDB
Logs são enviados para CloudWatch

Serviços Utilizados
Amazon SQS
AWS Lambda
Amazon DynamoDB
CloudWatch
Aprendizados
Processamento assíncrono
DynamoDB
Boas práticas de Lambda
Observabilidade

📅 Dia 4 – Alteração e Cancelamento de Pedidos
Arquitetura

Objetivo
Implementar alterações e cancelamentos de pedidos através de eventos.

Fluxo
Evento enviado para EventBridge
Regra direciona para fila correta
Lambda executa a operação
DynamoDB é atualizado
Falhas são enviadas para DLQ
CloudWatch monitora todo o fluxo

Serviços Utilizados
EventBridge
Amazon SQS
AWS Lambda
Amazon DynamoDB
DLQ
CloudWatch
Aprendizados
Resiliência
Dead Letter Queue
Atualizações assíncronas
Tratamento de falhas

📊 Monitoramento e Observabilidade
Durante toda a implementação foram utilizados recursos de observabilidade para monitorar a aplicação:
CloudWatch Logs
CloudWatch Metrics
Alarmes
Dashboards
Monitoramento das Lambdas
Monitoramento das filas SQS
Rastreamento de erros

🎯 Conceitos Aplicados
Serverless Computing
Event-Driven Architecture
Cloud Native Applications
Mensageria
Escalabilidade
Resiliência
Observabilidade
Processamento Assíncrono
NoSQL
Integração de Serviços AWS

👨‍💻 Autor
Vitor Teixeira
📧 Backend Developer & Cloud Enthusiast

GitHub: https://github.com/TeixeiraDevz
LinkedIn: https://linkedin.com/in/teixeiradev

🏆 Resultado Final

Ao final da Semana do Desenvolvedor AWS foi construída uma aplicação distribuída baseada em eventos, simulando cenários reais encontrados em ambientes corporativos modernos, utilizando os principais serviços serverless da AWS e aplicando boas práticas de arquitetura em nuvem.
