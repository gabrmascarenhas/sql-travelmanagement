# Cenário 2 — Sistema de Viagens

Para instalar o projeto em um banco novo, abra uma conexão com MySQL 8.0.16 ou superior no Workbench e execute os arquivos inteiros, nesta ordem:

1. [creation.sql](creation.sql) — cria o esquema `sistema_viagens` e as 16 tabelas.
2. [foreign_keys.sql](foreign_keys.sql) — cria as 15 chaves estrangeiras.
3. [population.sql](population.sql) — carrega os 3.409 registros de exemplo.
4. [demonstration.sql](demonstration.sql) — verifica as contagens e mostra a estrutura do banco.
5. [query.sql](../02.%20Relat%C3%B3rios%20e%20consultas/query.sql) — executa os seis relatórios do enunciado.

Se o banco já estiver criado e populado, abra diretamente o script de consulta desejado.
