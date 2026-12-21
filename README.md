# MVP_Analise_de_Dados_PUCRIO_Igor_Araujo
MVP de conclusão da sprint de Análise de Dados e Boas Práticas que compõe a pós-graduação em Ciência de Dados e Analytics. 

# Análise Exploratória da Demanda de Reservas por Tipo de Quarto e Diária Média: Resort Hotel vs. City Hotel

[![Open In Colab](https://google.com)](https://google.com)

Projeto desenvolvido como **MVP (Minimum Viable Product)** da disciplina de **Análise de Dados e Boas Práticas** da Pós-Graduação em Ciência de Dados e Analytics da **PUC-Rio** [0.1.4].

---

## 📌 Objetivo do Projeto

Realizar uma análise exploratória e descritiva do histórico de reservas hoteleiras comparando dois perfis distintos de operação: um **hotel de cidade (`City Hotel`)** e um **hotel de resort (`Resort Hotel`)**. O estudo investiga o comportamento do volume de reservas e da diária média (*Average Daily Rate* — `adr`) ao longo dos meses e anos, segmentando os resultados por categoria de quarto reservado.

### Hipóteses Investigadas
* **H1 (Sazonalidade e Precificação):** A demanda de reservas apresenta um padrão sazonal bem definido ao longo dos meses e anos, com picos de procura que impulsionam o aumento da diária média (`adr`) em ambos os hotéis, porém com comportamentos distintos entre o *City Hotel* e o *Resort Hotel*.
* **H2 (Preferência e Tarifa por Tipo de Quarto):** A distribuição da demanda e o valor da diária média (`adr`) variam significativamente conforme o tipo de quarto reservado, havendo categorias de acomodação predominantes em cada perfil de hotel que respondem pela maior parte do volume de reservas.

---

## 📂 Estrutura do Repositório

```text
MVP_Analise_de_Dados_PUCRIO_Igor_Araujo/
│
├── MVP_Análise_de_Dados_e_Boas_Práticas_Igor_Araujo.ipynb   # Notebook principal com toda a análise, gráficos e decisões
├── hotel_bookings.csv                                       # Base de dados original utilizada no carregamento via URL_RAW
└── README.md                                                # Documentação de apresentação do projeto
