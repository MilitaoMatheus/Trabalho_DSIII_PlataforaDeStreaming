# Arquitetura de Dados — Plataforma de Streaming de Música e Podcasts

Projeto acadêmico desenvolvido para a modernização da infraestrutura de dados de uma plataforma de streaming de música e podcasts, visando suportar grandes picos de acesso (como o lançamento de um álbum muito aguardado), extrair inteligência de negócios e garantir conformidade com a LGPD.

## Informações do Projeto

* **Instituição:** Fatec Osasco — Prefeito Hirant Sanazar (Centro Paula Souza)

* **Orientador:** Prof. Vander Ribeiro Elme

* **Aluno:** Matheus Militão da Silva (Nº 11)

* **RA:** 2161392523012

## Etapas Abordadas

1. **Arquitetura de Armazenamento (NoSQL):** Persistência poliglota utilizando bancos Orientados a Documentos (catálogo), Chave-Valor (sessões e filas de reprodução), Grafos (recomendações) e Colunas (telemetria), integrados de forma assíncrona ao banco Relacional (assinaturas).

2. **Escalabilidade e Teorema CAP:** Estratégia de particionamento horizontal e definição de prioridades **AP** (catálogo e filas) e **CP** (assinaturas e cobrança) para suportar picos de até 100× no volume de acessos.

3. **Inteligência de Dados (DW e Mineração):** Modelagem dimensional em Esquema Estrela (`Fato_Reproducoes`), estratégia de ETL e aplicação de **Agrupamento (Clustering)** e **Regras de Associação**.

4. **Segurança e LGPD:** Plano de *hardening* (criptografia, RBAC, mascaramento e auditoria) e tratamento do Direito ao Esquecimento via pseudonimização irreversível sem comprometer o histórico do Data Warehouse.
