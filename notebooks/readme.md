# Notebooks

Esta pasta reúne os notebooks desenvolvidos para os experimentos de análise de sentimentos em português  e para a execução do benchmark EXPRESSE.

Os notebooks estão organizados em duas pastas:

- **Treinamento dos modelos:** implementação e treinamento dos diferentes modelos de análise de sentimentos utilizados nos experimentos.
   - O notebook `métodos estatísticos` contém o método de classificação lexical e o Naive Bayes. O notebook `métodos neurais` contém o treinamento dos métodos baseados em LSTM e BERTimbau.

- **EXPRESSE:** aplicação dos modelos aos dados do benchmark, organização das predições e avaliação dos resultados.

Os notebooks documentam os procedimentos experimentais e permitem acompanhar as etapas de treinamento, classificação e avaliação dos modelos. Para reproduzir os experimentos, utilize os dados e recursos disponibilizados no repositório.

**Observação:** alguns notebooks podem exigir execução em ambiente com GPU, especialmente aqueles que envolvem modelos baseados em redes neurais e Transformers.
