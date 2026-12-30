# Plug Hardware

O Plug Hardware é uma camada de abstração para que ERPs consigam facilmente integrar seu software a aparelhos fisicos como: Balanças, Catracas, Impressoras e etc. Por meio de uma simples api padronizada.

Funcionalidades:
- Agente Local
  - Offline First (Até 1 dia)
  - Monitoramento
- Sandbox

## Esboço da API:

### Dispositivos

```
GET /v1/devices
POST /v1/devices
PUT /v1/devices/:id
GET /v1/devices/:id
DELETE /v1/devices/:id
```

### Balanças

```
GET /v1/scales/:deviceId/weight
```

### Impressoras

```
GET /v1/printers/:deviceId/queue
POST /v1/printers/:deviceId/print
```

### Catracas

```
POST /v1/turnstiles/:deviceId/release
```
