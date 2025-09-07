# 🌐 Arquitetura de Aplicação Web na AWS

![Arquitetura do Projeto](./docs/arquitetura.png)

## ✨ Sobre o Projeto

Esse projeto foi uma jornada incrível de aprendizado sobre como construir uma aplicação web escalável, segura e eficiente utilizando os serviços da AWS. A ideia era entender como os componentes se conectam, desde o momento em que o usuário acessa a aplicação até o processamento dos dados no backend.

Eu criei essa arquitetura pensando em boas práticas de performance, segurança e monitoramento. Cada serviço foi escolhido com um propósito específico, e abaixo explico como tudo se encaixa.

---

## 🧩 Componentes da Arquitetura

### 👥 Usuário Final
O ponto de partida. Representa os usuários acessando a aplicação via navegador ou aplicativo móvel.

### 📍 Route 53 (DNS)
Responsável por resolver os nomes de domínio e direcionar o tráfego para os recursos corretos. Aprendi como configurar zonas hospedadas e registros para garantir alta disponibilidade.

### 🚀 CDN (Content Delivery Network)
Utilizei o Amazon CloudFront para distribuir conteúdo estático (como imagens e arquivos JS/CSS) com baixa latência. Isso melhorou muito a experiência do usuário final.

### 🔐 Amazon Cognito
Gerencia autenticação e autorização dos usuários. Aprendi como integrar login social (Google, Facebook) e como proteger rotas da API com tokens JWT.

### 🔄 Amazon API Gateway
Porta de entrada para a lógica da aplicação. Ele recebe as requisições dos usuários e as encaminha para o backend. Aprendi sobre throttling, caching e segurança com API Keys.

### 🧠 Amazon EC2
Hospeda a aplicação backend. Escolhi EC2 para ter mais controle sobre o ambiente e testar configurações de escalabilidade vertical e horizontal.

### 📦 Amazon S3
Armazena arquivos estáticos e também pode servir como host para o front-end da aplicação. Aprendi sobre versionamento, políticas de acesso e integração com CloudFront.

### 🗃️ Amazon DynamoDB
Banco de dados NoSQL usado para armazenar dados da aplicação com alta performance. Aprendi sobre particionamento, índices secundários e leitura consistente.

### 🔐 Amazon IAM
Gerencia permissões entre os serviços. Aprendi a criar políticas customizadas e a aplicar o princípio do menor privilégio.

### 📈 Amazon CloudWatch
Ferramenta de monitoramento. Configurei alarmes, dashboards e coletei logs para entender o comportamento da aplicação em tempo real.

---

## 📚 O que eu aprendi

Esse projeto me ensinou muito sobre:

- Arquitetura escalável e distribuída
- Segurança e controle de acesso com IAM e Cognito
- Monitoramento e observabilidade com CloudWatch
- Boas práticas de performance com CDN e S3
- Como integrar diversos serviços da AWS de forma coesa

Foi uma experiência transformadora que me deu mais confiança para trabalhar com infraestrutura em nuvem e pensar como arquiteta de soluções.

---

## 🛠️ Tecnologias Utilizadas

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white)
![EC2](https://img.shields.io/badge/Amazon%20EC2-FF9900?style=for-the-badge&logo=amazon-aws&logoColor=white)
![S3](https://img.shields.io/badge/Amazon%20S3-569A31?style=for-the-badge&logo=amazon-aws&logoColor=white)
![DynamoDB](https://img.shields.io/badge/DynamoDB-4053D6?style=for-the-badge&logo=amazon-aws&logoColor=white)
![API Gateway](https://img.shields.io/badge/API%20Gateway-FF4F00?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Cognito](https://img.shields.io/badge/Cognito-7B4F9D?style=for-the-badge&logo=amazon-aws&logoColor=white)
![IAM](https://img.shields.io/badge/IAM-1A1A1A?style=for-the-badge&logo=amazon-aws&logoColor=white)
![CloudWatch](https://img.shields.io/badge/CloudWatch-FF9900?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Route 53](https://img.shields.io/badge/Route%2053-0073BB?style=for-the-badge&logo=amazon-aws&logoColor=white)

---

## 📂 Estrutura de Pastas
docs/ └── arquitetura.png # Diagrama da arquitetura
