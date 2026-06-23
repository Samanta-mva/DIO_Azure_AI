# Análise de Sentimentos com Language Studio no Azure AI

## Descrição do desafio
Este repositório documenta a prática realizada com **Azure AI Language** e **Azure AI Speech**, com foco no uso dos ambientes de teste do Azure AI Foundry para análise de linguagem natural e recursos de fala. O desafio proposto pela DIO tem como objetivo reforçar a aplicação prática dos conceitos vistos em aula e incentivar a documentação técnica em um repositório público no GitHub.

## Objetivo
Durante a atividade, a proposta foi explorar recursos de IA voltados para texto e voz, registrando o processo de configuração, execução dos testes e principais aprendizados. O entregável esperado é uma documentação clara, organizada e útil como material de consulta para estudos futuros.

## Etapas realizadas

### 1. Criação do projeto no Azure AI Foundry
O primeiro passo foi acessar o portal [Azure AI Foundry](https://ai.azure.com) e entrar com uma conta Microsoft vinculada à assinatura Azure. Em seguida, foi criado um novo projeto com definição de assinatura, grupo de recursos e região compatível entre as opções disponibilizadas pela plataforma.

### 2. Exploração do Language Playground
Após a criação do projeto, foi acessada a área **Playgrounds** e selecionado o **Language playground**, ambiente usado para testar funcionalidades de processamento de linguagem natural. Nesse laboratório, a Microsoft demonstra o uso do Azure AI Language com textos de avaliações de hotéis, permitindo explorar diferentes tipos de análise.

### 3. Testes feitos no Language Studio / Language Playground
Foram observadas as seguintes capacidades:

- **Reconhecimento de entidades nomeadas**: identifica nomes de pessoas, locais, datas e objetos importantes no texto, retornando também categorias e níveis de confiança.
- **Extração de frases-chave**: destaca os trechos mais relevantes de um conteúdo textual, ajudando a resumir o contexto principal do texto analisado.
- **Sumarização**: gera uma forma resumida do conteúdo com base nas sentenças mais relevantes do texto original.
- **Análise de sentimento**: permite classificar o conteúdo como positivo, negativo, neutro ou misto, o que é muito útil para cenários como avaliação de produtos, feedbacks de clientes e monitoramento de experiência do usuário.

### 4. Análise de sentimentos na prática
Na parte de análise de sentimentos, o processo consistiu em inserir um texto de opinião no ambiente de linguagem, selecionar o idioma e executar a análise. O serviço retorna a interpretação do sentimento geral do documento e também pode apresentar detalhes por sentença, o que ajuda a entender quais partes do texto influenciaram mais o resultado.

### 5. Exploração do Speech Playground
Além da parte textual, o laboratório também envolveu o uso do **Speech Playground** no Azure AI Foundry. Nesse ambiente, foi possível testar a funcionalidade de **speech-to-text**, enviando um arquivo de áudio para que o serviço realizasse a transcrição em tempo real.

### 6. Teste de transcrição de fala
O laboratório orienta baixar um arquivo de exemplo (`speech.zip`) e utilizar o áudio `WhatAICanDo.m4a` para validar a transcrição. A experiência mostra o texto sendo reconhecido em tempo real, demonstrando como o Azure AI Speech pode ser usado em aplicações como transcrição de reuniões, entrevistas e atendimentos.

## Insights obtidos
- O Azure AI oferece uma forma prática de testar recursos de IA sem precisar começar programando do zero, o que facilita muito o aprendizado inicial.
- A análise de sentimentos é especialmente útil para projetos que envolvem avaliações, comentários de clientes, suporte e monitoramento de redes sociais.
- A visualização dos resultados por sentença melhora a interpretação da análise e ajuda a identificar com mais precisão opiniões positivas e negativas dentro do mesmo texto.
- O recurso de transcrição de fala amplia bastante as possibilidades de solução, integrando voz e linguagem em um mesmo ecossistema de IA.
- Documentar cada etapa no GitHub transforma o laboratório em portfólio, o que é valioso para demonstrar aprendizado prático em processos seletivos.

## Exemplo de aplicação real
Um cenário real de uso seria uma empresa analisar automaticamente avaliações de clientes sobre um produto. Com o Azure AI Language, seria possível identificar se os comentários são positivos ou negativos, extrair os principais assuntos citados e gerar relatórios sobre a percepção dos usuários.

Outro exemplo seria usar o Azure AI Speech para transformar áudios de reuniões em texto, facilitando o registro de decisões e a busca posterior por informações importantes.

## Conclusão
A realização deste laboratório permitiu compreender, de forma prática, como os serviços de linguagem e fala da Azure podem ser usados para resolver problemas reais com inteligência artificial. A experiência mostrou que o Azure AI Foundry centraliza recursos poderosos para análise textual e transcrição de áudio, tornando o processo de experimentação mais acessível para estudantes e desenvolvedores.

Além disso, a documentação da prática em um repositório GitHub fortalece o aprendizado e contribui para a construção de portfólio técnico, algo essencial para quem está em processo de formação ou transição de carreira.

## Referências úteis
- [Analyze text in Azure AI Foundry portal](https://microsoftlearning.github.io/mslearn-ai-fundamentals/Instructions/Labs/06-text-analysis.html)
- [Explore Speech in Azure AI Foundry portal](https://microsoftlearning.github.io/mslearn-ai-fundamentals/Instructions/Labs/09-speech.html)
- [Language Studio](https://language.cognitive.azure.com)
- [Speech Studio](https://speech.microsoft.com)
