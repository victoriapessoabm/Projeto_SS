Projeto — Sinais e Sistemas Lineares
Processamento e Análise de Sinais GPS
👥 Integrantes

Luiz Felipe Silva Lustosa
Victória Pessoa
Sanches

🛰️ Descrição Geral

Este projeto implementa, na prática, conceitos estudados na disciplina Sinais e Sistemas Lineares, aplicados ao processamento de sinais GPS.
O notebook realiza:

Geração de códigos PRN;

Processamento e análise de sinais digitais;

Cálculo de correlação para identificação e sincronização;

Extração de características;

Implementação de um analisador multi-canal;

Classificação usando um modelo SVM.

Todas as etapas estão contidas no arquivo Projeto_SS.ipynb.

🎯 Objetivos

Aplicar técnicas de Sinais e Sistemas em um caso real.

Entender e gerar códigos PRN utilizados em sistemas de navegação.

Implementar correlação cruzada para detecção e alinhamento de sinais.

Extrair características relevantes para análise.

Criar um pipeline completo de processamento.

Classificar sinais usando SVM.

🧩 Estrutura do Projeto
1. Inicialização e Configuração

Importação de bibliotecas

Configuração do ambiente

Organização de funções auxiliares

2. Gerenciamento dos Dados

Carregamento do dataset

Tratamento e estruturação das amostras

Normalização/ajustes necessários

3. Geração dos Códigos PRN

Implementação da lógica PRN

Geração das sequências de chips

Visualização do padrão gerado

4. Processamento de Correlação

Correlação cruzada entre sinal e PRN

Identificação do atraso do código

Detecção de picos (sincronização)

5. Extração de Características

Construção de features relevantes

Seleção e preparação dos dados

Organização para classificação

6. Analisador Multi-Canal

Detecção simultânea de diferentes sinais

Arquitetura escalável para múltiplos PRNs

7. Pipeline Completo

Fluxo implementado no projeto:

Leitura do sinal

Geração do PRN

Correlação

Extração de características

Classificação

8. Classificação com SVM

Treinamento do modelo

Validação

Testes

Interpretação dos resultados

🧪 Resultados Obtidos

Correlações com picos bem definidos, indicando a presença dos códigos PRN.

Extração eficiente de características relevantes para classificação.

Modelo SVM funcionando corretamente no pipeline integrado.

Caso queira, posso gerar uma seção de resultados com gráficos e tabelas.
