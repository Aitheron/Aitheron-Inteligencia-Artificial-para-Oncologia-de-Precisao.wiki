<div align="justify">

O objetivo central deste trabalho é desenvolver e avaliar dois modelos de Inteligência Artificial aplicados às variantes dos genes BRCA1/BRCA2. O primeiro modelo realiza a classificação supervisionada de variantes, atribuindo rótulos como patogênica, benigna ou de significado incerto. O segundo modelo estima a probabilidade de potencial patogênico, produzindo um escore que expressa o risco associado a cada mutação analisada.

Para viabilizar esses modelos, os dados serão consolidados a partir de fontes públicas (ClinVar e dbSNP), normalizados em GRCh38 e enriquecidos por anotações obtidas via APIs do Ensembl e por informações estruturais do UniProt, com uso de recursos como AlphaFold quando pertinente. A abordagem proposta integra atributos tabulares (coordenadas, tipo e consequência da variante, metadados de curadoria) com representações derivadas de sequência, de modo a capturar simultaneamente padrões clínicos, posicionais e contextuais.

No segundo modelo, a ênfase recai sobre a predição do potencial patogênico com base no contexto biológico e estrutural da mutação: a posição genômica e o transcrito afetado, a alteração de aminoácido resultante, o tipo de evento (por exemplo, missense, nonsense, frameshift ou alterações de splicing) e o impacto esperado na proteína e em suas funções. As saídas são calibradas para que os escores reflitam probabilidades interpretáveis, permitindo afirmar, por exemplo, que uma variante apresenta determinado percentual de risco em razão de suas características.

</div>