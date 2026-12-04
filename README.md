# Análise de SRAG (SIVEP-Gripe — Base 2022) e Dashboard no Looker Studio

Oi! Esse repositório reúne a documentação, a análise exploratória e o link do dashboard que montei para analisar os casos de **Síndrome Respiratória Aguda Grave (SRAG)** a partir da base pública do **SIVEP-Gripe** (com foco nas notificações de **2022**).

> 🔗 **Link do Dashboard (Looker Studio):** `https://datastudio.google.com/reporting/94f207ab-47d4-47ac-a8fe-d8ee0eec36c3`

---

## 1. Sobre o Problema e a Justificativa

A Síndrome Respiratória Aguda Grave (SRAG) é um problema de saúde pública relevante porque pode evoluir rápido para quadros graves, exigir internação em UTI e levar a óbito. Quando há picos de casos, a rede hospitalar sente pressão tanto na disponibilidade de leitos quanto no tempo de atendimento.

Com análise de dados, dá para organizar melhor essas informações brutas — que vêm cheias de códigos numéricos e campos em branco — e transformar isso em respostas mais claras para quem toma decisão: entender em quais períodos do ano o volume sobe, quais faixas etárias sofrem mais com internação em UTI e óbitos, e quais comorbidades aparecem com mais frequência nos casos graves.

---

## 2. Coleta de Dados

* **Fonte dos dados:** Base pública do **SIVEP-Gripe** (dados abertos de vigilância de SRAG, com foco na base de 2022).
* **Tipo de dado:** Dados tabulares estruturados (arquivos `.csv`), com variáveis demográficas, datas de notificação/sintomas, unidade federativa (`SG_UF_NOT`), internação em UTI (`UTI`), evolução do caso (`EVOLUCAO`) e comorbidades (como `CARDIOPATI`, `DIABETES`, `PNEUMOPATI`, `NEUROLOGIC`, entre outras).
* **Método de coleta:** Download direto da base pública disponível no portal de dados abertos e consulta ao dicionário de variáveis para interpretar os códigos (`1.0`, `2.0`, `9.0`, etc.).
* **Volume analisado:** **560.577** notificações na base trabalhada, concentradas principalmente em **2022** (**553.231** registros), além de registros tardios/retroativos lançados entre **2023** (**7.281**), **2024** (**57**) e **2025** (**8**).

---

## 3. Modelagem e Análise Exploratória (EDA)

### Limpeza e pré-processamento
No notebook/script em Python, fiz os passos iniciais para deixar a base mais fácil de ler e usar no painel:
* Conferência de colunas, tipos de dados e valores ausentes / códigos ignorados.
* Padronização de campos de data e criação de variáveis auxiliares como `FAIXA_ETARIA` e `ANO_MES_SIN` para facilitar a visão temporal e etária.
* Exportação do arquivo tratado (`srag_looker.csv`) para conectar no Looker Studio.

### Modelagem no Looker Studio
Como os campos do SIVEP-Gripe vêm com códigos, criei **campos calculados** usando `CASE WHEN` para trocar números por rótulos entendíveis nos gráficos e legendas:
* **Desfecho (`EVOLUCAO`):** mapeamento de códigos como `"2.0"` para **Óbito** e demais categorias/desfechos de forma legível.
* **UTI (`UTI`):** mapeamento de `"1.0"` para internação em UTI e comparação com os demais registros.
* **Métricas de gravidade e comorbidades:** cálculo de totais e proporções de internação em UTI (`146.642` registros / `26,2%` do total) e óbitos (`92.635` registros / `16,5%` do total), além de métricas separadas para acompanhar comorbidades (incluindo `NEUROLOGIC`, doença neurológica crônica) associadas aos óbitos.

---

## 4. Visualização no Looker Studio

O painel foi organizado em **4 páginas**:
1. **Capa:** Título
2. **Visão Geral:** KPIs principais, evolução mensal (`ANO_MES_SIN`), distribuição por sexo e concentração por UF (`SG_UF_NOT`).
3. **Gravidade e Desfechos:** Indicadores de UTI e letalidade, gráficos de barras 100% empilhadas por faixa etária (com legendas legíveis) e tabela/indicadores de comorbidades nos óbitos.
4. **Insights e Recomendações:** Resumo dos principais achados e recomendações práticas.

---

## 5. Conclusões e Recomendações

Na análise da base (`560.577` notificações), observou-se forte concentração das notificações em **2022** (`553.231`), sazonalidade ao longo do ano e maior peso de casos em estados com maior volume/notificação (como **SP**, **MG** e **PR**). Em relação à gravidade, foram **146.642** internações em UTI (`26,2%`) e **92.635** óbitos (`16,5%` sobre o total de notificações), com destaque para a população idosa **60+** (`272.131` notificações) e para pacientes com comorbidades (como cardiopatia, diabetes, pneumopatia e doença neurológica crônica).

Recomenda-se priorizar a população idosa (60+) e os pacientes com comorbidades nas ações de triagem rápida, acompanhamento clínico precoce e vacinação, além de planejar previamente a capacidade de leitos e insumos de UTI para os períodos de pico sazonal e nos estados com maior volume de casos. Paralelamente, é fundamental qualificar o preenchimento das fichas de notificação — reduzindo registros em branco ou ignorados em desfechos, internações em UTI e comorbidades — para tornar os indicadores de letalidade e ocupação ainda mais precisos na tomada de decisão.

---