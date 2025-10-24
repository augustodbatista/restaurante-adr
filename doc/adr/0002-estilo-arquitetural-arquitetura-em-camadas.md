# 2. Estilo Arquitetural: Arquitetura em Camadas

## Status
Aceito

## Contexto
O sistema de restaurante precisa de organização clara de responsabilidades, facilidade de manutenção, testes e evolução progressiva.
As funcionalidades incluem cadastro de cardápio, criação de pedidos, pagamento e acompanhamento de status.

## Decisão
Adotar **Arquitetura em Camadas**:  
- **Apresentação** (frontend web/app)  
- **Negócios** (API/serviços com regras de negócio)  
- **Dados** (repositórios/ORM e SGBD)

## Consequências
- **Positivas:** separação de responsabilidades, acoplamento reduzido, testes mais simples, evolução modular.
- **Negativas:** mais artefatos/camadas para coordenar, possível sobrecarga inicial no desenho da solução.
