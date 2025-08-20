# 📊 SQL Queries – Harvard CS50 SQL Exercises

Este repositório contém as soluções desenvolvidas em **SQL** para os bancos de dados disponibilizados no curso da **Harvard (CS50’s Introduction to Databases with SQL)**.  
O objetivo é praticar consultas SQL reais em bases já estruturadas, respondendo perguntas de negócio e científicas a partir dos dados.

---

## 📂 Estrutura do Projeto

- **cyberchase/**  
  Consultas sobre episódios da série *Cyberchase* (`cyberchase.db`).
  
- **views/**  
  Consultas sobre obras de arte japonesas de Hokusai e Hiroshige (`views.db`).
  
- **normals/**  
  Consultas sobre temperaturas oceânicas em diferentes profundidades (`normals.db`).

Cada pasta contém arquivos `.sql` numerados (`1.sql`, `2.sql`, …) correspondendo a cada questão proposta no curso.

---

## 🚀 Exemplos de Consultas

### 🔹 Cyberchase
- Listar todos os episódios da temporada 1:
```sql
SELECT title
FROM episodes
WHERE season = 1;

---


