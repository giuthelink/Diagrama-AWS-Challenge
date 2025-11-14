# Desafio Arquitetura de Streaming

Neste desafio, desenvolvi um diagrama que representa uma arquitetura completa de streaming construída sobre serviços da AWS. O fluxo cobre desde o momento em que um usuário acessa a aplicação até a entrega final do conteúdo de vídeo em Web, Televisão ou IPTV.

### Visão Geral

A plataforma recebe conteúdo ao vivo ou sob demanda, processa, armazena e distribui utilizando serviços como EC2, S3, RDS, CloudFront e Wowza. O sistema é escalável, seguro e preparado para lidar com grandes volumes de tráfego.

### Fluxo de Funcionamento

Clientes Web iniciam requisições quando acessam a aplicação ou pressionam o botão Play.

Essas requisições passam pelo Amazon Route 53, que faz o roteamento DNS para o endpoint mais apropriado, levando em conta critérios como proximidade e eficiência.

O tráfego chega ao Elastic Load Balancer (ELB), responsável por distribuir as conexões entre múltiplas instâncias EC2.

As instâncias do Auto Scaling Group processam as requisições da aplicação, consultando o Amazon RDS para dados de usuários, acesso e metadados, e o Amazon S3 para arquivos de mídia e conteúdos estáticos.

O Microsoft ADS Access Control é utilizado para autenticação e controle de permissões.

Para transmissões ao vivo, um Live Streaming Source envia o fluxo para o Wowza Streaming Server, que converte o vídeo em formatos compatíveis, como HLS ou DASH.

Tanto vídeos ao vivo quanto sob demanda são entregues por meio do Amazon CloudFront, que atua como CDN, reduzindo latência e melhorando desempenho.

Os usuários — seja via Web, Televisão ou IPTV — recebem os segmentos de vídeo diretamente do CloudFront, garantindo transmissão fluida e adaptativa.

### Benefícios da Arquitetura

- Escalabilidade automática

- Alta disponibilidade

- Distribuição global eficiente

- Baixa latência

- Suporte para vídeos ao vivo e sob demanda

- Autenticação integrada e segura

### Conecte-se comigo 🤝🌐

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/giuliano-ferreira-563823210/)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/giuthelink)
[![E-mail](https://img.shields.io/badge/-Email-000?style=for-the-badge&logo=microsoft-outlook&logoColor=007BFF)](mailto:giuliano.br.work@outlook.com)

# Architecture of Streaming Challenge

In this challenge, I made a complete streaming architecture built on AWS services. It illustrates the flow from the moment a user accesses the application until video content is delivered to Web, TV, or IPTV clients.

### Overview

The platform handles ingestion of live or on-demand content, processes it, stores it, and distributes it using services such as EC2, S3, RDS, CloudFront, and Wowza. The system is scalable, secure, and designed for high traffic demand.

### How the Architecture Works

Web Clients initiate requests when they access the application or press the Play button.

These requests pass through Amazon Route 53, which performs DNS routing to the most appropriate endpoint.

Traffic reaches the Elastic Load Balancer (ELB), which distributes connections among multiple EC2 instances.

The Auto Scaling Group EC2 instances process application logic, querying Amazon RDS for user data, access control, and metadata, and accessing Amazon S3 for media files and static assets.

Microsoft ADS Access Control provides authentication and authorization.

For live streaming, a Live Streaming Source sends the feed to the Wowza Streaming Server, which transcodes and packages the video into formats such as HLS or DASH.

Both live and on-demand video flows are delivered through Amazon CloudFront, which acts as a CDN, lowering latency and improving global performance.

End users — via Web, Television, or IPTV — receive video segments directly from CloudFront, ensuring smooth and adaptive playback.

### Architecture Benefits

- Automatic scalability

- High availability

- Efficient global distribution

- Low latency

- Support for live and on-demand video

- Integrated, secure authentication

### Connect with me 🤝🌐
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/giuliano-ferreira-563823210/)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/giuthelink)
[![E-mail](https://img.shields.io/badge/-Email-000?style=for-the-badge&logo=microsoft-outlook&logoColor=007BFF)](mailto:giuliano.br.work@outlook.com)