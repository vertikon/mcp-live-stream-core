# NATS Subjects Documentation

Este documento descreve todos os subjects NATS utilizados no MCP-HULK para comunicação entre serviços.

## Visão Geral

O MCP-HULK utiliza NATS JetStream para comunicação assíncrona entre componentes. Os subjects seguem o padrão hierárquico do NATS.

## Convenções de Nomenclatura

- **Formato:** `mcp-live-stream-core.<componente>.<ação>.<recurso>`
- **Exemplo:** `mcp-live-stream-core.state.update.mcp`
- **Wildcards:** `*` para qualquer palavra, `>` para qualquer sufixo

## Subjects por Componente

### State Management (B3)

#### Estado de MCPs
- `mcp-live-stream-core.state.mcp.create` - Criação de novo MCP
- `mcp-live-stream-core.state.mcp.update` - Atualização de MCP existente
- `mcp-live-stream-core.state.mcp.delete` - Exclusão de MCP
- `mcp-live-stream-core.state.mcp.snapshot` - Criação de snapshot de estado

#### Eventos de Estado
- `mcp-live-stream-core.state.events.>` - Todos os eventos de estado
- `mcp-live-stream-core.state.events.mcp` - Eventos relacionados a MCPs
- `mcp-live-stream-core.state.events.template` - Eventos relacionados a templates
- `mcp-live-stream-core.state.events.deployment` - Eventos relacionados a deployments

#### Cache
- `mcp-live-stream-core.state.cache.invalidate` - Invalidação de cache
- `mcp-live-stream-core.state.cache.update` - Atualização de cache

### MCP Protocol (B2)

#### Operações MCP
- `mcp-live-stream-core.mcp.generate` - Geração de projeto MCP
- `mcp-live-stream-core.mcp.validate` - Validação de projeto MCP
- `mcp-live-stream-core.mcp.deploy` - Deploy de projeto MCP
- `mcp-live-stream-core.mcp.status` - Status de operações MCP

#### Handlers
- `mcp-live-stream-core.mcp.handlers.>` - Todos os handlers MCP
- `mcp-live-stream-core.mcp.handlers.tools` - Handlers de tools
- `mcp-live-stream-core.mcp.handlers.resources` - Handlers de resources

### AI Layer (B6)

#### Operações de IA
- `mcp-live-stream-core.ai.chat` - Requisições de chat
- `mcp-live-stream-core.ai.rag` - Operações de RAG
- `mcp-live-stream-core.ai.memory` - Operações de memória
- `mcp-live-stream-core.ai.finetune` - Operações de fine-tuning

#### Modelos
- `mcp-live-stream-core.ai.models.>` - Operações com modelos
- `mcp-live-stream-core.ai.models.load` - Carregamento de modelo
- `mcp-live-stream-core.ai.models.unload` - Descarregamento de modelo

### Infrastructure (B7)

#### Mensageria
- `mcp-live-stream-core.infrastructure.messaging.>` - Mensagens de infraestrutura
- `mcp-live-stream-core.infrastructure.storage.>` - Operações de storage
- `mcp-live-stream-core.infrastructure.compute.>` - Operações de compute

### Services Layer (B15)

#### Orquestração
- `mcp-live-stream-core.services.orchestration.>` - Operações de orquestração
- `mcp-live-stream-core.services.workflows.>` - Workflows de serviços

### Monitoring (B14)

#### Métricas
- `mcp-live-stream-core.monitoring.metrics.>` - Publicação de métricas
- `mcp-live-stream-core.monitoring.alerts` - Alertas do sistema

#### Health Checks
- `mcp-live-stream-core.monitoring.health.>` - Health checks de componentes

## Padrões de Uso

### Request/Response
Para operações síncronas, use o padrão request/reply do NATS:
- **Request:** `mcp-live-stream-core.<componente>.<ação>`
- **Reply:** `_INBOX.<unique-id>`

### Pub/Sub
Para eventos assíncronos:
- **Publisher:** Publica em `mcp-live-stream-core.<componente>.<evento>`
- **Subscriber:** Subscreve em `mcp-live-stream-core.<componente>.<evento>` ou `mcp-live-stream-core.<componente>.>` para múltiplos eventos

### JetStream
Para garantia de entrega e persistência:
- **Stream:** `MCP_HULK_STREAM`
- **Consumer:** `mcp-live-stream-core-consumer-<componente>`

## Exemplos de Uso

### Publicar Evento de Criação de MCP
```go
nc.Publish("mcp-live-stream-core.state.mcp.create", data)
```

### Subscrever a Todos os Eventos de Estado
```go
nc.Subscribe("mcp-live-stream-core.state.events.>", handler)
```

### Request/Response para Validação
```go
msg, err := nc.Request("mcp-live-stream-core.mcp.validate", data, timeout)
```

## Segurança

- Todos os subjects são prefixados com `mcp-live-stream-core.` para evitar conflitos
- Use autenticação NATS para proteger os subjects
- Considere usar JetStream para operações críticas que requerem garantia de entrega

## Manutenção

Este documento deve ser atualizado sempre que novos subjects forem adicionados ao sistema.

**Última atualização:** 2025-11-18

