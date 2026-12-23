# 📊 Análise de Dados de RH — Power BI



![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)

![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)

![Power Query](https://img.shields.io/badge/Power%20Query-M-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)



Dashboard corporativo desenvolvido em **Power BI** para acompanhamento de indicadores de Recursos Humanos — incluindo headcount, distribuição por gênero, faixa salarial média, tempo de experiência, cargos, envolvimento no trabalho e disponibilidade para horas extras.



---



## 🖼️ Preview do Dashboard



![Dashboard de Análise de RH](assets/screenshots/screenshot_rh.jpg)



---



## 🎯 Principais Indicadores (KPIs)



- **Headcount Total:** 1.400 colaboradores ativos

- **Distribuição por Gênero:** 838 masculino (59,86%) | 562 feminino (40,14%)

- **Salário Médio:** R$ 6.927,51

- **Experiência Média:** 11 anos

- **Distribuição por Função:** Cientista de Dados (638), Analista de Dados (246), Engenheiro de IA (176), Arquiteto de Dados (139), Engenheiro de Dados (125) e Engenheiro Analítico (76)

- **Envolvimento no Trabalho:** Classificação qualitativa em *Ruim*, *Baixo*, *Médio* e *Alto*

- **Disponibilidade para Hora Extra:** 28,43% disponíveis (*Sim*) | 71,57% indisponíveis (*Não*)



---



## 🛠️ ETL, Modelagem e Regras de Negócio



### Power Query (`scripts/m/etl_rh_data.m`)

- Criação da coluna condicional **`status_promocao`**: converte critérios numéricos em `"Considerar Promoção"` e `"Não Considerar Promoção"`.

- Criação da coluna condicional **`envolvimento_trabalho`**: converte os códigos numéricos de envolvimento para `"Ruim"`, `"Baixo"`, `"Médio"` e `"Alto"`.



### Medidas DAX (`scripts/dax/rh_medidas.dax`)

Todas as medidas foram centralizadas na tabela dedicada **`Medidas`**:

- **Headcount e Demografia:** `total_funcionario`, `total_masculino`, `total_feminino`, `%_masculino`, `%_feminino`

- **Remuneração e Experiência:** `salario_medio`, `media_experiencia`

- **Elegibilidade para Promoção:** `total_promover`, `total_nao_promover`, `%_promover`, `%_nao_promover`



---



## 🎨 Design e UI/UX



- Tela de fundo personalizada (`assets/backgrounds/background_01.jpeg`) projetada com base na **regra 60-30-10**, priorizando leitura limpa, sobriedade corporativa e alto contraste entre rótulos, KPIs e gráficos.

- Todos os visuais configurados sem plano de fundo e sem bordas artificiais para integração direta aos contêineres da página.



---



## 📁 Estrutura do Repositório



```text

bi_analise_rh/

├── assets/

│   ├── backgrounds/

│   │   └── background_01.jpeg    # Tela de fundo corporativa (60-30-10)

│   └── screenshots/

│       └── screenshot_rh.jpg     # Captura final do dashboard

├── reports/

│   └── bi_analise_rh.pbix        # Arquivo principal do Power BI

├── scripts/

│   ├── dax/

│   │   └── rh_medidas.dax        # Medidas DAX centralizadas

│   └── m/

│       └── etl_rh_data.m         # Script M de ETL no Power Query

└── README.md                     # Documentação do projeto

