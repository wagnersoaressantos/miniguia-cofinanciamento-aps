# 📚 Miniguia de Estudo: Nova Metodologia de Cofinanciamento Federal da APS

## 📝 Descrição do Projeto
O desafio propõe a criação de um caderno temático no NotebookLM [Acesse clicando aqui](https://notebooklm.google.com/notebook/12bbcc9e-d2fa-4e38-a97a-d06d47846da7), reunindo fontes governamentais abertas que regulamentam a **nova metodologia de cofinanciamento federal para o Piso de Atenção Primária à Saúde (APS)** no âmbito do SUS. 

A partir das Notas Metodológicas e Técnicas do Ministério da Saúde, são definidos objetivos de estudo, elaboradas perguntas estratégicas e testadas variações de prompts, registrando as respostas e suas referências. O resultado esperado é um miniguia de estudo com resumos estruturados sobre o *Componente Vínculo e Acompanhamento Territorial*, um glossário de conceitos técnicos (como "pessoa acompanhada" e "cadastro atualizado"), e um conjunto de prompts reutilizáveis que apoiem gestores e estudantes na revisão desse modelo de financiamento. 

A atividade enfatiza o uso da IA como ferramenta de aprendizagem ativa, aliando pensamento crítico, curadoria de fontes oficiais e organização do conhecimento em Gestão de Saúde Pública.

## 🎯 Objetivos de Estudo
*   **Compreender o Componente Vínculo e Acompanhamento Territorial:** Entender como o financiamento é estruturado nas dimensões de "Cadastro" (30% do escore) e "Acompanhamento" (70% do escore).
*   **Analisar os Pesos de Vulnerabilidade:** Estudar como fatores socioeconômicos (beneficiários do PBF ou BPC) e demográficos (crianças menores de 5 anos e idosos acima de 60 anos) multiplicam os resultados de acompanhamento para o cálculo de repasse de recursos.
*   **Dominar os Indicadores de Qualidade (C1 a C7):** Mapear as boas práticas exigidas pelo Ministério da Saúde para o cuidado em diferentes ciclos de vida e condições crônicas, que afetam a avaliação do serviço.

## 📂 Fontes Utilizadas
A base de conhecimento deste caderno foi construída utilizando documentos oficiais da Secretaria de Atenção Primária à Saúde (SAPS/MS):
1. `nota-tecnica-no-30-2025-cgesco-desco-saps-ms.pdf` *(Documento base do Cofinanciamento)*
2. `Nota Metodológica C1 - Mais acesso.pdf`
3. `Nota Metodológica C2 - Cuidado no desenvolvimento infantil.pdf`
4. `Nota Metodológica C3 - Cuidado na gestação e puerpério.pdf`
5. `Nota Metodológica C4 - Cuidado da pessoa com diabetes.pdf`
6. `Nota Metodológica C5 - Cuidado da pessoa com hipertensão.pdf`
7. `Nota Metodológica C6 - Cuidado da pessoa idosa.pdf`
8. `Nota Metodológica C7 - Cuidado da mulher na prevenção do câncer.pdf`

## 🤖 Engenharia de Prompts (Variações Testadas no NotebookLM)
Para decodificar as regras de financiamento e gerar os resumos estruturados, foram utilizados os seguintes prompts estratégicos:

*   **Prompt de Visão Geral (Financiamento):** *"Com base na Nota Técnica 30/2025, explique de forma resumida o que é o 'Componente Vínculo e Acompanhamento Territorial' e qual é o seu principal objetivo na nova metodologia de cofinanciamento da APS."*
*   **Prompt de Regras de Validação:** *"Quais são os critérios exatos para que um usuário seja considerado uma 'pessoa com cadastro atualizado' e uma 'pessoa acompanhada' para fins de recebimento de recursos?"*
*   **Prompt de Fórmulas e Pesos (Matemática do SUS):** *"Explique o Passo 2 da Dimensão Acompanhamento. Como são calculados os fatores de multiplicação (1.2, 1.3 e 2.5) para pessoas idosas, crianças e beneficiários do Bolsa Família (PBF) ou BPC?"*
*   **Prompt de Bonificação (Satisfação):** *"Como funciona a pontuação extra gerada pela avaliação do usuário no aplicativo 'Meu SUS Digital' e qual é o limite desse acréscimo?"*
*   **Prompt de Indicadores (C1 a C7):** *"Faça uma tabela cruzando as 'boas práticas' de aferição de pressão arterial e avaliação antropométrica exigidas para os indicadores de Hipertensão (C5), Diabetes (C4) e Gestantes (C3)."*

## 🛠️ Estrutura do Miniguia
Este repositório está organizado para facilitar o entendimento do repasse federal, contendo:
- [ ] Resumo do cálculo do Índice Ponderado de Cadastro e de Acompanhamento.
- [ ] Tabela de vulnerabilidades e fatores de multiplicação.
- [ ] Glossário de conceitos metodológicos do e-SUS APS (MICI, MICDT, MIAI).
- [ ] Banco de prompts reutilizáveis para consultas rápidas sobre as regras do Ministério da Saúde.

---
*Projeto construído explorando a Inteligência Artificial como uma extensão para a organização do conhecimento, análise de políticas públicas e aprendizagem ativa.*
```
