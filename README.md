# MVP_Analise_de_Dados_PUCRIO_Igor_Araujo
MVP de conclusão da sprint de Análise de Dados e Boas Práticas que compõe a pós-graduação em Ciência de Dados e Analytics. 

# Análise Exploratória da Demanda de Reservas por Tipo de Quarto e Diária Média: Resort Hotel vs. City Hotel

[![Open In Colab](https://google.com](https://colab.research.google.com/drive/172ESrEgm4l49PE_qW4a8mo0Gs_ZYEVi5))

Projeto desenvolvido como **MVP (Minimum Viable Product)** da disciplina de **Análise de Dados e Boas Práticas** da Pós-Graduação em Ciência de Dados e Analytics da **PUC-Rio**.

---

## 📌 Objetivo do Projeto

Realizar uma análise exploratória e descritiva do histórico de reservas hoteleiras comparando dois perfis distintos de operação: um **hotel de cidade (`City Hotel`)** e um **hotel de resort (`Resort Hotel`)**. O estudo investiga o comportamento do volume de reservas e da diária média (*Average Daily Rate* — `adr`) ao longo dos meses e anos, segmentando os resultados por categoria de quarto reservado.

### Hipóteses Investigadas
* **H1 (Sazonalidade e Precificação):** A demanda de reservas apresenta um padrão sazonal bem definido ao longo dos meses e anos, com picos de procura que impulsionam o aumento da diária média (`adr`) em ambos os hotéis, porém com comportamentos distintos entre o *City Hotel* e o *Resort Hotel*.
* **H2 (Preferência e Tarifa por Tipo de Quarto):** A distribuição da demanda e o valor da diária média (`adr`) variam significativamente conforme o tipo de quarto reservado, havendo categorias de acomodação predominantes em cada perfil de hotel que respondem pela maior parte do volume de reservas.

---

## 📂 Estrutura do Repositório

* **`MVP_Análise_de_Dados_e_Boas_Práticas_Igor_Araujo.ipynb`**: Notebook principal contendo todo o código, análises estatísticas, visualizações e documentação das decisões.
* **`hotel_bookings.csv`**: Base de dados original carregada automaticamente via `URL_RAW`.
* **`README.md`**: Documentação de apresentação do projeto.

---

## 📊 Fonte de Dados e Variáveis Analisadas

Os dados são provenientes do conjunto público *Hotel Booking Demand Datasets* (Antonio, de Almeida & Nunes, 2019), contendo registros de reservas realizadas entre **2015 e 2017** para dois hotéis localizados em Portugal.

Para atender ao escopo analítico, foram selecionadas 5 variáveis principais:
* **`hotel`**: Tipo de estabelecimento (`City Hotel` ou `Resort Hotel`).
* **`arrival_date_year`**: Ano previsto de chegada do hóspede (2015 a 2017).
* **`arrival_date_month`**: Mês previsto de chegada do hóspede (*January* a *December*).
* **`reserved_room_type`**: Código anonimizado da categoria de quarto reservada (`A` a `L`).
* **`adr`**: *Average Daily Rate* — Diária média da reserva em unidades monetárias (€).

---

## 🔍 Principais Resultados

* **Sazonalidade e Elasticidade de Preços (H1):** O *City Hotel* concentra cerca de 66% do volume de reservas e mantém tarifas mais estáveis ao longo do ano. Já o *Resort Hotel* apresenta forte dependência da alta temporada de verão (julho e agosto), período em que sua diária média (`adr`) salta de ~50 € (janeiro) para mais de 185 € (agosto).
* **Concentração por Tipo de Quarto (H2):** O quarto padrão **A** responde por mais de 70% da procura total em ambas as unidades. Categorias superiores (como **F**, **G** e **H**) possuem volume menor, mas elevam expressivamente o ticket médio, atingindo medianas entre 160 € e 180 €.

---

## 🚀 Como Executar o Projeto

O notebook foi construído para ser **100% reprodutível** em um ambiente limpo, sem necessidade de downloads manuais:

1. Clique no botão **Open in Colab** no topo desta página.
2. No menu superior do Colab, clique em **Ambiente de execução > Reiniciar sessão e executar tudo**.
3. O código carregará os dados diretamente deste repositório via `URL_RAW`, aplicará as etapas de diagnóstico, saneamento (`D1`–`D3`) e exibirá todas as tabelas e visualizações na ordem correta.

### Principais Dependências
* `Python 3.x`
* `pandas`
* `numpy`
* `matplotlib`
* `seaborn`

---

## 👤 Autor

**Igor Araujo**  
*Pós-Graduação em Ciência de Dados e Analytics — PUC-Rio*
