# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS  

**Data:** 26/02/2026  
**Empresa:** Abstergo Industries  
**Responsável:** Arthur Correa  

---

## Introdução  

Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries, realizado por Arthur Correa. O objetivo do projeto foi elencar três serviços da AWS com foco em **redução imediata de custos operacionais**, otimização de recursos computacionais e melhoria da governança financeira em nuvem.

---

## Descrição do Projeto  

O projeto de implementação foi dividido em 3 etapas estratégicas, cada uma voltada para redução direta de desperdícios e melhor aproveitamento da infraestrutura existente.

---

## Etapa 1: Otimização de Recursos Computacionais  

- **Nome da ferramenta:** AWS Compute Optimizer  
- **Foco da ferramenta:** Análise e recomendação de dimensionamento ideal de instâncias EC2, volumes EBS e funções Lambda.  
- **Descrição de caso de uso:**  
  A Abstergo Industries possui instâncias EC2 superdimensionadas (overprovisioning), resultando em pagamento por capacidade não utilizada. O AWS Compute Optimizer utiliza machine learning para analisar métricas históricas de uso (CPU, memória, I/O) e recomendar tipos de instância mais adequados.  

  **Impacto financeiro esperado:**  
  - Redução imediata de até 10–40% nos custos de EC2  
  - Eliminação de desperdício de recursos  
  - Ajuste baseado em padrões reais de consumo  

---

## Etapa 2: Monitoramento e Controle de Custos  

- **Nome da ferramenta:** AWS Cost Explorer  
- **Foco da ferramenta:** Análise detalhada de gastos e identificação de picos e anomalias financeiras.  
- **Descrição de caso de uso:**  
  A empresa não possui visibilidade detalhada por serviço, projeto ou centro de custo. O AWS Cost Explorer permitirá:  

  - Identificação dos serviços mais onerosos  
  - Criação de relatórios por tag (ex: setor, projeto, ambiente)  
  - Análise de tendências de crescimento  
  - Identificação de recursos ociosos  

  **Impacto financeiro esperado:**  
  - Redução imediata de desperdícios invisíveis  
  - Melhor previsibilidade orçamentária  
  - Tomada de decisão baseada em dados financeiros reais  

---

## Etapa 3: Armazenamento Inteligente e Redução de Custos com Storage  

- **Nome da ferramenta:** Amazon S3 Intelligent-Tiering  
- **Foco da ferramenta:** Redução automática de custos com armazenamento de dados.  
- **Descrição de caso de uso:**  
  A Abstergo Industries mantém grande volume de arquivos armazenados em classes padrão do S3, mesmo quando não são acessados com frequência.  

  O S3 Intelligent-Tiering move automaticamente os objetos entre camadas de armazenamento (frequente, infrequente e arquivamento) conforme o padrão de acesso, sem necessidade de intervenção manual.  

  **Impacto financeiro esperado:**  
  - Redução automática de custos de storage  
  - Eliminação de gestão manual de ciclo de vida  
  - Economia contínua e escalável  

---

## Conclusão  

A implementação das ferramentas AWS Compute Optimizer, AWS Cost Explorer e Amazon S3 Intelligent-Tiering proporcionará redução imediata de custos operacionais, maior controle financeiro e melhor eficiência no uso de recursos em nuvem.  

Os principais benefícios esperados são:  

- Redução de desperdício de infraestrutura  
- Melhor governança financeira  
- Otimização automática de armazenamento  
- Maior previsibilidade orçamentária  
- Aumento da eficiência operacional  

Recomenda-se a continuidade da utilização das ferramentas implementadas, bem como a avaliação futura de estratégias complementares, como Reserved Instances e Savings Plans, para ampliação das economias obtidas.

---

## Anexos  

- Relatório de análise de utilização de instâncias EC2  
- Relatório de custos por serviço (últimos 6 meses)  
- Planilha comparativa de custos antes e após otimização  
- Política de tagging implementada  
- Manual interno de governança em nuvem  

---

**Assinatura do Responsável pelo Projeto:**  

Arthur Correa Rodrigues  
