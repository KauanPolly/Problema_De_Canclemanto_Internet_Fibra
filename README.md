# 📊 Dashboard de Análise de Churn - Setor de Telecomunicações
> **Status do Projeto:** Concluído ✅

## 📋 Descrição do Projeto
Este projeto foi desenvolvido para enfrentar o desafio de **retenção de clientes** em uma operadora de telecomunicações. Utilizando o dataset público da IBM, a análise foca em identificar padrões de comportamento que levam ao cancelamento (*churn*) para permitir que a empresa crie programas de fidelização direcionados.

> *"Predict behavior to retain customers. You can analyze all relevant customer data and develop focused customer retention programs."* — **IBM Sample Data Sets**

---

## 🛠️ Tecnologias e Ferramentas
Para este projeto, utilizei o ecossistema do **Microsoft Power BI**, aplicando as seguintes camadas técnicas:

* **Power Query (ETL):** * Limpeza e normalização de dados brutos.
    * Tratamento de valores nulos na coluna `TotalCharges`.
    * Criação de **Colunas Condicionais** para segmentação de clientes por tempo de casa (Fidelidade).
* **DAX (Data Analysis Expressions):**
    * Cálculo de métricas dinâmicas como `Taxa de Churn (%)`.
    * Contagem distinta de base de clientes e faturamento mensal médio.
* **Data Visualization:** * Design de dashboard focado em **UX (User Experience)**.
    * Uso de segmentadores de dados dinâmicos para análise por tipo de contrato.

---

## 📈 Insights Extraídos (Business Intelligence)
Após a modelagem e análise dos dados, os seguintes pontos foram identificados como críticos para o negócio:

1.  **🔴 Risco Contratual:** Clientes com contrato **mês a mês (Month-to-month)** apresentam a maior probabilidade de cancelamento.
2.  **⚡ Alerta na Infraestrutura:** O serviço de **Fibra Óptica** apresenta uma taxa de churn significativamente acima da média, sugerindo a necessidade de uma auditoria técnica na qualidade do sinal ou precificação.
3.  **⏳ Onboarding Crítico:** Clientes classificados como **"Novos Clientes"** (até 12 meses) são os mais voláteis, exigindo ações de retenção imediata após a instalação.

---

## 🖼️ Visualização do Dashboard
![Screenshot do Dashboard](Imagens/Image.png)

---

## 📂 Como visualizar o projeto
1.  Baixe o arquivo `.pbix` presente neste repositório.
2.  Abra o arquivo no **Power BI Desktop**.
3.  (Opcional) O dataset original em CSV também está disponível na pasta `/data`.

---

**Desenvolvido por [Seu Nome/Kauan]** *Conectando dados a decisões estratégicas.*
