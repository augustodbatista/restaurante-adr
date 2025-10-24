# 5. Mudança de banco para MongoDB (Proposta)

## Status
Proposto

## Contexto
Avalia-se flexibilidade de esquema para novas funcionalidades (ex.: personalizações por restaurante, cardápios sazonais com campos variáveis).
Houve aumento de dados semiestruturados e alto volume de leitura.

## Decisão
Propor migração para **MongoDB** como armazenamento primário de pedidos e cardápio, mantendo PostgreSQL para relatórios financeiros.

## Relações
**Supersedes:** ADR 3 (Banco de Dados: PostgreSQL) *parcialmente*, para entidades operacionais (pedidos/cardápio).  
**Amends:** mantém PostgreSQL para relatórios/financeiro.

## Consequências
- **Positivas:** flexibilidade de esquema, velocidade em leituras, fácil evolução de formatos de documentos.
- **Negativas:** menor rigidez relacional, consistência eventual em cenários distribuídos, necessidade de estratégia de transações multi-documento.
