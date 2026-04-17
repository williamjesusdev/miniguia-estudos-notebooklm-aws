# ☁️ Miniguia de Estudos: AWS Certified Cloud Practitioner usando NotebookLM

## 🎯 Contexto e Objetivos
Este repositório contém um Caderno Temático desenvolvido como parte de um desafio da DIO, explorando o uso de Inteligência Artificial (NotebookLM) como ferramenta de aprendizagem ativa. 

O tema escolhido para este estudo é a preparação para a certificação **AWS Certified Cloud Practitioner (CLF-C02)**. 
**Objetivos principais:**
* Acelerar a compreensão dos principais serviços da AWS (EC2, S3, RDS, VPC).
* Entender o modelo de responsabilidade compartilhada e os pilares do AWS Well-Architected Framework.
* Utilizar IA para extrair resumos eficientes e criar um glossário de termos técnicos fundamentais.

## 📚 Curadoria de Fontes
Para alimentar o NotebookLM com informações precisas e evitar alucinações da IA, os seguintes materiais oficiais da AWS foram utilizados como fonte de dados (em formato PDF):
1. [Overview of Amazon Web Services (Whitepaper)](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/aws-overview.pdf)
2. [AWS Well-Architected Framework (Whitepaper)](https://docs.aws.amazon.com/pt_br/wellarchitected/latest/framework/wellarchitected-framework.pdf)
3. [Guia Oficial do Exame AWS Certified Cloud Practitioner (Whitepaper)](https://docs.aws.amazon.com/pt_br/aws-certification/latest/cloud-practitioner-02/cloud-practitioner-02.pdf)
4. [AWS Pricing Overview (Whitepaper)](https://docs.aws.amazon.com/whitepapers/latest/how-aws-pricing-works/how-aws-pricing-works.pdf)

## 🛠️ Engenharia de Prompts e "Cicatrizes" (Troubleshooting)
Durante o uso do NotebookLM, testei diferentes abordagens para extrair o melhor conteúdo.

**Tentativa 1 (Muito genérica):**
> *Prompt:* "Resuma os serviços da AWS."\
> *Resultado:* A IA trouxe uma lista gigante e desorganizada, misturando serviços de nível básico com ferramentas avançadas de Machine Learning que não caem na prova Practitioner.\
> *Cicatriz:* Aprendi que preciso delimitar o escopo da certificação no prompt.

**Tentativa 2 (Ajustada e Bem-sucedida):**
> *Prompt:* "Com base nos documentos fornecidos, crie uma tabela comparativa focada estritamente nos serviços de computação (EC2, Lambda) e armazenamento (S3, EBS, EFS), explicando o caso de uso principal de cada um para um iniciante em nuvem."\
> *Resultado:* Resposta excelente, focada nos tópicos reais do exame CLF-C02, com distinção clara entre armazenamento de bloco e objeto.

## 📖 Miniguia de Estudo

### Resumo Estruturado: Modelo de Responsabilidade Compartilhada
* **AWS (Segurança DA Nuvem):** Responsável por proteger a infraestrutura que executa todos os serviços oferecidos na AWS Cloud (hardware, software, redes e instalações).
* **Cliente (Segurança NA Nuvem):** A responsabilidade varia conforme o serviço usado. Em IaaS (como EC2), o cliente gerencia o sistema operacional, firewall e criptografia de dados.

### Glossário de Conceitos
* **Região (Region):** Um local físico no mundo onde a AWS tem clusters de data centers.
* **Zona de Disponibilidade (AZ):** Um ou mais data centers discretos com energia, rede e conectividade redundantes dentro de uma Região.
* **Amazon EC2:** Servidores virtuais na nuvem (capacidade de computação redimensionável).
* **Amazon S3:** Serviço de armazenamento de objetos altamente escalável e seguro.
* **VPC (Virtual Private Cloud):** Uma rede virtual isolada logicamente na nuvem da AWS.

### 🤖 Prompts Reutilizáveis para Revisão
Para futuras sessões de estudo no NotebookLM, você pode utilizar os seguintes prompts:
1. *"Gere 5 perguntas de múltipla escolha no estilo do exame AWS Cloud Practitioner focadas em Billing e Pricing, com base no documento 'AWS Pricing Overview'."*
2. *"Explique o AWS Well-Architected Framework usando uma analogia simples de construção civil."*
3. *"Crie um flashcard destacando as diferenças de custos e casos de uso entre o Amazon S3 Standard e o S3 Glacier."*
