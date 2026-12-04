# Análise de Dados de SRAG no Brasil (SIVEP-Gripe)

**Tecnologias usadas:** Python, PySpark (Google Colab)

**Objetivo do projeto:** Entender melhor o perfil dos pacientes com Síndrome Respiratória Aguda Grave (SRAG) no Brasil — olhando idade, sintomas, comorbidades, épocas do ano com mais casos e o que mais pesa nos casos graves que acabam em óbito.

---

## 1. Coleta de Dados

### Por que esse tema?
A SRAG (Síndrome Respiratória Aguda Grave) reúne casos respiratórios mais sérios que geralmente precisam de internação e, muitas vezes, de UTI. Analisar esses registros ajuda a enxergar em quais meses os hospitais ficam mais cheios e quais grupos de pacientes correm mais risco.

### De onde vieram os dados?
Usei apenas bases públicas e anônimas (sem dados pessoais dos pacientes):

* **Base principal — SIVEP-Gripe / SRAG (OpenDataSUS / Ministério da Saúde):**
  * Tem as fichas de notificação de SRAG no Brasil, com dados de idade, sexo, estado, sintomas, comorbidades, datas (início dos sintomas, notificação, internação e encerramento), passagem por UTI e evolução do caso (cura ou óbito).
  * A maior parte das colunas é estruturada (códigos numéricos, datas e categorias), mas também existem alguns campos de texto livre para observações.
  * **Como coletei:** Fiz o download direto dos arquivos abertos no portal OpenDataSUS.


### O que tinha no arquivo que eu carreguei?
Carreguei a base no **PySpark** dentro do Google Colab e encontrei **560.577 registros** e mais de **160 colunas**. Quando agrupei os dados pelo ano da notificação (`ANO_NOTIFIC`), percebi que quase tudo está concentrado em 2022:

| Ano da Notificação | Quantidade de Casos | Porcentagem |
| :--- | :---: | :---: |
| **2022** | 553.231 | 98,69% |
| **2023** | 7.281 | 1,30% |
| **2024** | 57 | 0,01% |
| **2025** | 8 | 0,0014% |
| **Total** | **560.577** | **100%** |

---

## 2. Modelagem (Limpeza e Preparação dos Dados)

Antes de tirar conclusões, precisei limpar e organizar a base no **PySpark**, porque dados reais de saúde têm bastante campo vazio e alguns erros de preenchimento.

### O que eu fiz na limpeza:
1. **Removi duplicadas:** Usei `dropDuplicates` para garantir que não havia linhas repetidas contando o mesmo caso duas vezes.
2. **Arrumei as datas:** Converti as colunas de data (`DT_NOTIFIC`, `DT_SIN_PRI`, `DT_INTERNA`, `DT_ENCERRA`) para o formato padrão de data (`DateType`) para conseguir calcular prazos e agrupar por mês.
3. **Ajustei tipos numéricos:** Algumas colunas categóricas vieram com várias casas decimais desnecessárias (como `RAIOX_RES`) e foram convertidas para inteiro (`int`).
4. **Padronizei textos:** Nos campos digitados à mão (`MORB_DESC`, `OUTRO_DES`, `DS_PCR_OUT`), deixei tudo em maiúsculo (`UPPER`) e tirei espaços sobrando (`TRIM`).
5. **Separei códigos de "Ignorado" e nulos:** No SIVEP-Gripe, `1` é Sim, `2` é Não e `9` é Ignorado. Nas análises de sintomas e comorbidades, calculei os percentuais olhando apenas para quem realmente respondeu `1` ou `2`, para não distorcer os números por causa dos campos vazios.

### Problemas de qualidade que encontrei no caminho:
* **Muitas colunas vazias:** 7 colunas estavam 100% nulas (como dados de viagem e tabagismo) e outras 13 tinham mais de 99,97% de nulos. Nas comorbidades, entre 57% e 66% das linhas estavam em branco. Por isso, foquei nas colunas mais bem preenchidas.
* **Datas invertidas e valores estranhos:** Encontrei **5.400 registros (0,96%)** em que a data de internação (`DT_INTERNA`) estava antes da data dos primeiros sintomas (`DT_SIN_PRI`), além de um registro com idade de `136` anos. Para não deixar esses extremos puxarem a média para cima, usei bastante a **mediana** nas análises de tempo e idade.

### Colunas novas que criei para analisar:
* **Prazos em dias:** Calculei a diferença entre início dos sintomas e notificação (`DIAS_SIN_ATE_NOTIFIC`), sintomas e internação (`DIAS_SIN_ATE_INTERNA`) e notificação até o encerramento (`DIAS_NOTIFIC_ATE_ENCERRA`).
* **Faixa etária (`FAIXA_ETARIA`):** Dividi os pacientes com idade em anos (`TP_IDADE == '3'`) em quatro grupos: Criança (`0-11`), Adolescente (`12-17`), Adulto (`18-59`) e Idoso (`60+`).
* **Indicador de óbito (`IS_OBITO`):** Criei uma flag (`1` ou `0`) filtrando os casos com desfecho conhecido (`EVOLUCAO` 1, 2 ou 3) para medir especificamente a taxa de óbito por SRAG (`EVOLUCAO == '2'`).

---

## 3. Conclusões

### Principais descobertas da análise:
* **Quem mais foi afetado:** Entre os `500.009` registros com idade em anos, a **mediana de idade foi de 63 anos** (média de 53,4). A divisão entre homens (`50,57%`) e mulheres (`49,41%`) foi bem equilibrada. Em volume total, **10 estados concentraram 83,5% dos casos**, com destaque para **SP (28,82%)**, **MG (12,32%)** e **PR (9,91%)**.
* **Meses com mais casos e tempo de atendimento:** O maior pico disparado aconteceu em **janeiro de 2022 (`137.079` casos)**, seguido por uma segunda alta entre **maio e julho (`152.656` casos somados)**. Na mediana, o paciente levou **3 dias** dos primeiros sintomas até internar, **4 dias** até ser notificado e **11 dias** até o caso ser encerrado.
* **Sintomas e comorbidades mais comuns:** Entre os casos respondidos, os sintomas que mais apareceram foram **tosse (78,6%)**, **falta de ar / dispneia (72,5%)**, **queda de saturação (66,3%)**, **desconforto respiratório (63,9%)** e **febre (61,4%)**. Nas comorbidades, **cardiopatia (58,9%)** e **diabetes (40,4%)** lideraram.
* **O que mais esteve ligado aos óbitos:**
  * **Idade:** Os **idosos (`60+`) tiveram taxa de óbito de 30,03%** (`74.245` óbitos) — o dobro dos adultos (`15,00%`) e bem acima das crianças (`1,27%`, mesmo com muitas crianças internadas).
  * **UTI:** Quem precisou ir para a UTI teve **33,49% de óbitos**, quase 3 vezes mais que quem não foi para a UTI (**11,22%**).
  * **Comorbidades:** Ter alguma condição crônica aumentou bastante a proporção de óbitos, principalmente **doença renal (`34,38%` vs. `23,21%`)**, **imunodeficiência (`30,44%` vs. `23,47%`)**, **doenças neurológicas (`30,11%` vs. `23,18%`)**, **diabetes (`28,70%` vs. `22,50%`)** e **cardiopatia (`28,46%` vs. `20,73%`)**.

### Próximos passos e melhorias que eu faria:
1. **Criar um modelo de previsão de risco:** Usar essas variáveis mais completas (faixa etária, passagem por UTI, falta de ar/saturação e comorbidades principais) para treinar um modelo simples de classificação que ajude a identificar pacientes com maior chance de agravamento.
2. **Automatizar validações na entrada dos dados:** Deixar regras prontas no PySpark para sinalizar datas invertidas e separar códigos ignorados logo na carga inicial.
3. **Cruzar com população e leitos:** Juntar os dados de casos por estado com a população do **IBGE** e leitos do **CNES** para ver onde a rede hospitalar ficou mais sobrecarregada proporcionalmente.
4. **Completar a série histórica:** Baixar e incorporar os arquivos completos de 2023 a 2026 para comparar como o cenário mudou depois de 2022.


> 🔗 **Link do Dashboard (Looker Studio):** `https://datastudio.google.com/reporting/94f207ab-47d4-47ac-a8fe-d8ee0eec36c3`
