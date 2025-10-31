#  Desafio: Infraestrutura Automatizada com AWS CloudFormation

> **Bootcamp:** Santander Code Girls - 2025  
> **Plataforma:** Digital Innovation One (DIO)  
> **Data de Conclusão:** 01 de novembro de 2025

Este repositório documenta a implementação de uma infraestrutura em nuvem automatizada utilizando **AWS CloudFormation**, como parte do desafio proposto pela DIO. O objetivo é aplicar os conceitos aprendidos em aulas práticas, demonstrando compreensão sobre IaC (Infrastructure as Code), boas práticas de segurança, escalabilidade e automação na AWS.

---

## Objetivos do Desafio

- Aplicar os conceitos de **Infrastructure as Code (IaC)** com AWS CloudFormation.
- Criar uma infraestrutura replicável e versionável.
- Documentar todo o processo de forma clara e técnica.
- Utilizar o GitHub como repositório de conhecimento e portfólio.

---

##  Tecnologias Utilizadas

- **AWS CloudFormation** – para provisionamento de recursos
- **AWS EC2** – instâncias de computação
- **AWS VPC** – rede virtual privada
- **AWS S3** (opcional) – armazenamento de templates ou artefatos
- **AWS IAM** – políticas e roles de segurança
- **YAML/JSON** – linguagem de definição do template do CloudFormation
- **GitHub** – versionamento e documentação

---

##  Como Executar

1. **Acesse o Console da AWS** e navegue até o serviço **CloudFormation**.
2. Clique em **"Create stack" > "With new resources (standard)"**.
3. Faça upload do arquivo `cloudformation-template.yaml`.
4. Preencha os parâmetros solicitados (se houver).
5. Revise as configurações e clique em **"Create stack"**.
6. Aguarde a conclusão do provisionamento (status: **CREATE_COMPLETE**).

---

##  Aprendizados e Insights

Durante a realização deste desafio, pude consolidar os seguintes conceitos:

- **IaC não é apenas conveniência, é necessidade**: Automatizar infraestrutura reduz erros humanos e permite entrega contínua.
- **Idempotência**: CloudFormation garante que, ao reexecutar o mesmo template, o estado desejado seja mantido.
- **Segurança desde o início**: Definir políticas mínimas de IAM e redes privadas (subnets privadas) é essencial.
- **Boas práticas**: Separar parâmetros, usar mapeamentos e condições torna os templates mais reutilizáveis.
- **Custo**: Recursos não deletados podem gerar cobranças — sempre limpar stacks após testes!

---

##  Referências

- [Documentação oficial do AWS CloudFormation](https://docs.aws.amazon.com/cloudformation/)
- [AWS CloudFormation Best Practices](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/best-practices.html)
- Vídeo-aulas do Bootcamp na DIO – Módulo: *Automação com CloudFormation*

---

##  Conclusão

Este desafio foi fundamental para entender como a infraestrutura moderna é gerenciada de forma programática, segura e escalável. Ao documentar cada etapa, reforço meu aprendizado e crio um ativo valioso para consultas futuras e demonstração de habilidades técnicas.

---

##  Autor

**Alice Torres**  

---
