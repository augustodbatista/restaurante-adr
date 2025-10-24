# 3. Banco de Dados: PostgreSQL

## Status
Aceito

## Contexto
Pedidos e pagamentos requerem consistência transacional, integridade referencial e consultas relacionais (ex.: itens do pedido, cliente, mesa/entrega).
Equipe tem familiaridade com ORMs e SQL padrão.

## Decisão
Usar **PostgreSQL** como banco de dados relacional principal.

## Consequências
- **Positivas:** robustez transacional (ACID), integridade, rica modelagem relacional, suporte amplo em cloud e ORMs (SQLAlchemy/TypeORM/etc.).
- **Negativas:** demanda modelagem relacional e tuning; escala horizontal requer estratégias adicionais (sharding/replicação).
