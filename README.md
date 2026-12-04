# Atividade-Diagrama

Sistema: gerenciamento de pedidos de uma lanchonete.

Usuários: clientes, atendentes, cozinheiros e entregadores.

Importância da modelagem: ajuda a organizar o sistema e evitar erros antes de programar.

 Diagramas UML utilizados
 
Estruturais	Comportamentais
Classes	Casos de uso
Pacotes	Sequência
Componentes	Atividades

# Sistema de Lanchonete

## Fluxograma do pedido

```mermaid
flowchart TD
 i((Início)) --> a[Cliente faz o pedido]
 a --> b[Registrar pedido]
 b --> d{Pagamento aprovado?}
 d -->|sim| c[Preparar lanche]
 c --> e[Embalar pedido]
 e --> g[Entregar pedido]
 g --> f(((Fim)))
 d -->|não| x[Avisar o cliente]
 x --> f
```


Estados<img width="1800" height="4744" alt="Pedido de Lanche Flow-2026-12-04-233601" src="https://github.com/user-attachments/assets/db946f55-423b-4e5b-878c-b6a2ce27b3d3" />
