<div align='justify'

## Modelo de Predição de Patogenicidade de Variantes Genéticas
A proposta contempla o desenvolvimento de um modelo de Inteligência Artificial capaz de analisar variantes genéticas extraídas de bases públicas, como o ClinVar e o dbSNP, a partir de coordenadas genômicas, anotações clínicas e dados funcionais derivados de BRCA1 e BRCA2. Mesmo diante de lacunas informacionais — como a ausência de alelos de referência ou de variantes alternativas —, o sistema será projetado para integrar e enriquecer os dados por meio de consultas a genomas de referência (GRCh38) e mapeamento a domínios funcionais críticos, utilizando recursos providos por APIs do Ensembl e anotações estruturais do UniProt.

O modelo, treinado com variantes rotuladas em categorias como patogênica, benigna e de significado incerto (VUS), empregará algoritmos de aprendizado supervisionado e calibrará suas previsões para oferecer não apenas uma classificação, mas também uma estimativa probabilística do potencial patogênico de cada mutação. Abordagens híbridas, combinando atributos tabulares com representações vetoriais derivadas de sequência, permitirão capturar padrões sutis entre posição, tipo de variante e função proteica.

A camada de apresentação incluirá um painel interativo - Potencialmente implementado em Streamlit - que representará graficamente os cromossomos e destacará as mutações identificadas, categorizadas por risco e acompanhadas de sua probabilidade associada.

## Exemplo de Abordagem Híbrida para Predição de Patogenicidade

O modelo proposto utiliza dois tipos complementares de informação: **atributos tabulares** e **representações vetoriais derivadas de sequência**.  
Esses dois fluxos são processados separadamente e combinados antes da predição final, permitindo capturar tanto padrões clínicos/posicionais quanto contextuais/biológicos.

---

### 1. Dados Tabulares (Exemplo do ClinVar)

| GeneSymbol | Chromosome | Position   | Type | ClinicalSignificance | ReviewStatus                               |
|------------|------------|------------|------|----------------------|--------------------------------------------|
| BRCA1      | 17         | 43071077   | SNV  | VUS                  | Criteria provided, single submitter        |

Essas variáveis são convertidas em valores numéricos ou categóricos e alimentam o **ramo tabular** do modelo.

---

### 2. Dados de Sequência (Contexto Biológico)

**Sequência de DNA (janela ±5 bases ao redor da mutação):**

**...ATGCG[A]CTTGA...**

- `[A]` representa a base de referência (RefAllele).
- No paciente, foi observada a troca para `G` (AltAllele).

Essa sequência é processada por modelos pré-treinados como **DNABERT** (para DNA) ou **ProtBERT/ESM** (para proteína).  
O resultado é um vetor numérico de alta dimensão, por exemplo:

[0.12, -0.85, 0.33, ...]

A partir disso o fluxo seria:

1. **Fluxo Tabular** → processa atributos clínicos e posicionais.  
2. **Fluxo Sequência** → processa vetores de embeddings derivados de modelos de linguagem biomolecular.  
3. **Fusão** → concatenação dos dois vetores de saída.  
4. **Camada Final** → previsão da classe e probabilidade.

O que resultaria em uma saída do modelo similar a essa:

- Classe prevista: Potencialmente Patogênica
- Risco patogenico dessa mutação: 0.78 (probabilidade) -> Calculado a partir 


### Explicação de modelos como o DNABERT:

Recebe a sequencia em formato FASTA (A, C, G, T) processa a mesma  e retorna um vetor numérico que “captura” informações sobre forma, função e contexto biológico.

#### Anotações:

- Transformar `ReviewStatus` em valor númerico que representa confiança ? Pode ser interessante, se decidirt que sim vou utilizar uma escala de 0-100. Preciso ver como calcular essa confiança a partir do texto fornecido.
- Como eu poderia calcular a distância de onde a mutação ocorreu para domínios críticos do DNA

#### Observações importantes:

- A AlphaFold fornece acesso aberto a base de dados com mais de 200 milhões de estruturas de proteínas (https://alphafold.ebi.ac.uk/)
- A validação pode ser feita por docking molecular ?
- Link para ncbi com pesquisa BRCA1 (https://www.ncbi.nlm.nih.gov/nuccore/?term=%22brca1%22+and+complete+sequence+and+homo+sapiens)
- https://blast.ncbi.nlm.nih.gov/Blast.cgi?CMD=Get&RID=2CR6ARCC016
- Gene completo (https://www.ncbi.nlm.nih.gov/nuccore/L78833.1)
- Ensenbly api (https://rest.ensembl.org/)

</div>
