# Semana do Desenvolvedor AWS

## Sobre o Projeto

Durante a Semana do Desenvolvedor AWS foi desenvolvida uma solução completa baseada em arquitetura orientada a eventos utilizando serviços gerenciados da AWS.

Ao longo de 4 dias foram implementados fluxos de ingestão, validação, processamento, persistência, alteração e cancelamento de pedidos, aplicando conceitos de Serverless, Event-Driven Architecture, Observabilidade e Resiliência.

## Arquitetura Geral

A solução foi construída utilizando serviços gerenciados da AWS para garantir escalabilidade, desacoplamento, observabilidade e alta disponibilidade.

![Arquitetura geral da solução AWS](assets/images/arquitetura-geral.png)

## Documentos do Projeto

| Dia | Tema | Documento |
| --- | --- | --- |
| 1 | Ingestão de Pedidos via API e EventBridge | [PDF do Dia 1](docs/dia-1-ingestao-pedidos-api-eventbridge.pdf) |
| 2 | Ingestão de Arquivos via S3, Rastreamento e Integração com o Fluxo Principal de Pedidos | [PDF do Dia 2](docs/dia-2-ingestao-arquivos-s3-rastreamento.pdf) |
| 3 | Processamento Central de Pedidos e Persistência | [PDF do Dia 3](docs/dia-3-processamento-central-persistencia.pdf) |
| 4 | Persistência, Fluxos Adicionais de Pedidos, DLQs e Lambda Layers | [PDF do Dia 4](docs/dia-4-persistencia-fluxos-dlq-lambda-layers.pdf) |

## Tecnologias Utilizadas

- Amazon S3
- Amazon SNS
- Amazon SQS
- Amazon EventBridge
- AWS Lambda
- Amazon DynamoDB
- Amazon API Gateway
- Amazon CloudWatch
- AWS IAM
- AWS Lambda Layers
- Dead Letter Queues (DLQs)

## Dia 1 - Ingestão de Pedidos via API e EventBridge

![Arquitetura do Dia 1](assets/images/dia-1-arquitetura.png)

### Objetivo

Criar um endpoint de API REST para receber dados de pedidos, executar pré-validação, enfileirar mensagens em uma fila SQS FIFO e publicar eventos em um barramento customizado no Amazon EventBridge.

### Fluxo

1. Cliente envia uma requisição para o API Gateway.
2. Uma Lambda realiza a pré-validação do pedido.
3. O pedido é enviado para uma fila Amazon SQS FIFO.
4. Uma Lambda de validação processa a mensagem.
5. Eventos de pedidos validados são publicados no EventBridge.
6. Logs e rastreabilidade são enviados ao CloudWatch.

### Serviços Utilizados

- Amazon API Gateway
- AWS Lambda
- Amazon SQS FIFO
- Amazon SQS DLQ FIFO
- Amazon EventBridge
- Amazon CloudWatch

### Aprendizados

- Criação de APIs serverless.
- Uso de filas FIFO para preservar ordem de processamento.
- Publicação de eventos em barramento customizado.
- Desacoplamento entre entrada, validação e processamento.

## Dia 2 - Ingestão de Arquivos via S3 e Rastreamento

![Arquitetura do Dia 2](assets/images/dia-2-arquitetura.png)

### Objetivo

Configurar um fluxo para receber arquivos JSON em um bucket S3, validar automaticamente o conteúdo, rastrear o histórico da validação no DynamoDB e integrar pedidos válidos ao fluxo principal.

### Fluxo

1. Arquivo JSON é carregado em um bucket Amazon S3.
2. O S3 envia uma notificação para uma fila Amazon SQS Standard.
3. Uma Lambda valida o arquivo e extrai os pedidos.
4. O histórico de validação é persistido no DynamoDB.
5. Erros são enviados para SNS e mensagens com falha seguem para DLQ.
6. Pedidos válidos são integrados ao pipeline principal de pedidos.

### Serviços Utilizados

- Amazon S3
- Amazon SQS
- Amazon SQS DLQ
- AWS Lambda
- Amazon DynamoDB
- Amazon SNS
- Amazon CloudWatch

### Aprendizados

- Processamento orientado a eventos a partir do S3.
- Validação automática de arquivos JSON.
- Rastreamento de arquivos processados.
- Integração de múltiplas fontes no mesmo fluxo de pedidos.

## Dia 3 - Processamento Central de Pedidos e Persistência

![Arquitetura do Dia 3](assets/images/dia-3-arquitetura.png)

### Objetivo

Consumir eventos de pedidos validados, processar as mensagens de forma assíncrona e persistir o estado principal dos pedidos em uma tabela DynamoDB.

### Fluxo

1. O EventBridge roteia eventos de novos pedidos validados.
2. Os eventos são enviados para uma fila Amazon SQS Standard.
3. Uma Lambda consome e processa as mensagens.
4. Os dados dos pedidos são persistidos no DynamoDB.
5. Falhas são direcionadas para DLQ.
6. Logs e métricas são acompanhados no CloudWatch.

### Serviços Utilizados

- Amazon EventBridge
- Amazon SQS
- Amazon SQS DLQ
- AWS Lambda
- Amazon DynamoDB
- Amazon CloudWatch

### Aprendizados

- Processamento assíncrono com filas.
- Persistência NoSQL com DynamoDB.
- Boas práticas de desacoplamento.
- Observabilidade em Lambdas e filas.

## Dia 4 - Alteração, Cancelamento, DLQs e Lambda Layers

![Arquitetura do Dia 4](assets/images/dia-4-arquitetura.png)

### Objetivo

Expandir a solução para lidar com eventos de alteração e cancelamento de pedidos, atualizando o estado no DynamoDB, revisando DLQs e utilizando Lambda Layers para organizar dependências compartilhadas.

### Fluxo

1. Eventos de alteração e cancelamento são enviados para o EventBridge.
2. Regras direcionam cada tipo de evento para sua fila SQS.
3. Lambdas específicas executam a operação correspondente.
4. O DynamoDB é atualizado com o novo estado do pedido.
5. Mensagens com falha são enviadas para DLQs.
6. CloudWatch monitora logs, métricas e falhas do fluxo.

### Serviços Utilizados

- Amazon EventBridge
- Amazon SQS
- Amazon SQS DLQ
- AWS Lambda
- AWS Lambda Layers
- Amazon DynamoDB
- Amazon CloudWatch

### Aprendizados

- Implementação de fluxos de alteração e cancelamento.
- Resiliência com Dead Letter Queues.
- Reuso de dependências com Lambda Layers.
- Tratamento de falhas em arquiteturas orientadas a eventos.

## Monitoramento e Observabilidade

Durante toda a implementação foram utilizados recursos de observabilidade para monitorar a aplicação:

- CloudWatch Logs
- CloudWatch Metrics
- Alarmes
- Dashboards
- Monitoramento das Lambdas
- Monitoramento das filas SQS
- Rastreamento de erros

## Conceitos Aplicados

- Serverless Computing
- Event-Driven Architecture
- Cloud Native Applications
- Mensageria
- Escalabilidade
- Resiliência
- Observabilidade
- Processamento assíncrono
- NoSQL
- Integração de serviços AWS

## Resultado Final

Ao final da Semana do Desenvolvedor AWS foi construída uma aplicação distribuída baseada em eventos, simulando cenários reais encontrados em ambientes corporativos modernos, utilizando os principais serviços serverless da AWS e aplicando boas práticas de arquitetura em nuvem.

## Autor

**Vitor Teixeira**  
Backend Developer & Cloud Enthusiast

- GitHub: [TeixeiraDevz](https://github.com/TeixeiraDevz)
- LinkedIn: [teixeiradev](https://linkedin.com/in/teixeiradev)
