# 4. Integração/Entrega Contínua: GitHub Actions

## Status
Aceito

## Contexto
Necessidade de automatizar testes, lint e build a cada PR, além de permitir deploy automatizado para staging/produção.
O repositório já ficará hospedado no GitHub público.

## Decisão
Usar **GitHub Actions** com workflows YAML para CI/CD, executando:
- lint + testes a cada push/PR;
- build e deploy em branches específicas (ex.: `main` → produção).

## Consequências
- **Positivas:** integração nativa ao GitHub, execução paralela, marketplace de actions pronto, baixo custo inicial.
- **Negativas:** pipelines complexas exigem manutenção de YAML e segredos (secrets) bem gerenciados.
