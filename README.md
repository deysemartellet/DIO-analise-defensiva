# Laboratório de Investigação Blue Team — Segurança Linux

## 1. Sobre o projeto

Este laboratório é uma extensão do projeto DIO Agent, desenvolvido com o objetivo de explorar a análise de segurança defensiva em ambientes Linux.

A proposta é avaliar a capacidade do agente de identificar configurações potencialmente inseguras em um servidor Linux fictício, compreender os riscos envolvidos e recomendar medidas de correção.

O laboratório utiliza arquivos de configuração para simular situações que podem ocorrer em ambientes reais, sem realizar testes em servidores de terceiros ou ambientes de produção.

## 2. Objetivos

- Testar a especialização `vulnerability-analysis` em um cenário diferente de SQL Injection.
- Investigar configurações potencialmente inseguras em servidores Linux.
- Avaliar os riscos identificados considerando impacto, probabilidade e severidade.
- Obter recomendações de correção e formas de validar as alterações.
- Verificar se o agente busca informações sobre o ambiente antes de sugerir ações.

## 3. Cenário do laboratório

Análise de vulnerabilidades Este repositório usa um cenário fictício chamado Nexora Tecnologia, criado apenas para demonstração. Arquivos disponíveis hoje:

- sshd_config
- firewall_rules.txt

O relatório do Hermes deve ser mantido como evidência, sem alterar o texto original.

Os arquivos serão utilizados exclusivamente como material de análise pelo agente.

## 4. Metodologia de análise

Durante a investigação, espera-se que o agente:

1. Compreenda o cenário e solicite informações adicionais quando necessário.
2. Analise os arquivos de configuração fornecidos.
3. Identifique possíveis problemas de segurança e apresente as evidências.
4. Avalie os riscos considerando o contexto informado.
5. Recomende medidas de correção.
6. Sugira procedimentos para validar as correções propostas.

## 5. Formato esperado do relatório

Para padronizar os resultados e facilitar a comparação entre diferentes análises, será utilizado o seguinte formato:

| Campo | Descrição |
|---|---|
| Achado | Problema de segurança identificado |
| Evidência | Trecho do arquivo ou informação que sustenta o achado |
| Impacto | Possíveis consequências do problema |
| Probabilidade | Possibilidade de exploração no contexto analisado |
| Severidade | Classificação geral do risco |
| Recomendação | Medida sugerida para corrigir ou reduzir o risco |
| Validação | Forma de verificar se a correção foi efetiva |

## 6. Escopo e segurança

Este laboratório possui finalidade exclusivamente educacional e defensiva.

- Os cenários e dados utilizados são fictícios.
- Nenhum servidor real ou de terceiros será testado.
- As recomendações devem considerar o contexto operacional informado.
- Nenhuma alteração será aplicada automaticamente em sistemas reais.

## 7. Resultado

O agente analisou o material fictício da Nexora Tecnologia, identificou achados condicionais, fez perguntas de contexto e gerou um relatório padronizado, sem executar comandos nem alterar arquivos. Relatório original mantido como evidência.

## Obs:

Além do teste com o agente Hermes e as evidências mostradas com prints e arquivo .txt com a resposta final, há também uma pasta `prints-app.py`, onde foram colocados os screenshots do exercício feito em aula sobre o arquivo `app.py`, demonstrando como ele respondeu e alterou proativamente o código. Vale ressaltar a proatividade do Hermes no teste; ele prontamente alterou o código sem qualquer confirmação minha.