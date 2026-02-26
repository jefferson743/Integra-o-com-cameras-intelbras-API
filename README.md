# Intelbras Cameras (Go + Frontend simples)

Projeto para:
- Cadastro de câmeras Intelbras (`VIP 5460 LPR IA`, `VIP 5203 T FT`, `VIP 3230 SC IA`)
- Exibição de stream RTSP no navegador via HLS (`ffmpeg`)
- Eventos em tempo real (movimento e eventos de tráfego/placa) via `eventManager.cgi?action=attach`
- Acionamento de saída de alarme 1 e 2 via `AlarmOut[i].Mode`
- Leitura de estado IVS e alternância ON/OFF (modelos compatíveis)
- Tabela de leituras de placa (LPR) no card da câmera

## Requisitos
- Go 1.26+
- `ffmpeg` no PATH (opcional)

Observação:
- Se `ffmpeg` não estiver no PATH, o backend usa automaticamente `tools/ffmpeg/bin/ffmpeg.exe` quando disponível.

## Rodar
```bash
go mod tidy
go run .
```

Acesse: `http://localhost:8080`

## Endpoints principais
- `GET /api/models`
- `GET /api/cameras`
- `POST /api/cameras`
- `PUT /api/cameras/{id}`
- `DELETE /api/cameras/{id}`
- `POST /api/cameras/{id}/probe`
- `POST /api/cameras/{id}/stream/start`
- `POST /api/cameras/{id}/stream/stop`
- `POST /api/cameras/{id}/alarm/{slot}` body `{ "state": "on|off|auto" }`
- `POST /api/cameras/{id}/alarm/disarm`
- `GET /api/cameras/{id}/ivs`
- `POST /api/cameras/{id}/ivs/toggle`
- `GET /api/events/stream` (SSE)

## Comportamento por modelo
- `VIP 5460 LPR IA`:
  - Sem controle IVS no painel.
  - Com controle de alarme (saídas).
  - Exibe tabela de leituras de placa abaixo do stream.
- `VIP 5203 T FT` e `VIP 3230 SC IA`:
  - Com estado IVS (`ch1/ch2`) e botão único de alternância IVS.
  - Com controle de alarme.

## Observações da API (PDF)
- `eventManager.cgi?action=attach` para assinatura de eventos (movimento e tráfego)
- `alarm.cgi?action=getOutSlots` e `alarm.cgi?action=getOutState`
- `configManager.cgi?action=setConfig&AlarmOut[i].Mode={0|1|2}`

## Limitações práticas
- Alguns modelos podem variar em eventos retornados por firmware.
- Se o stream estiver em H.265, o backend faz transcodificação para H.264 no `ffmpeg`.
- Credenciais são armazenadas em `data/cameras.json` (texto puro).
- Alguns firmwares podem recusar alterações em regras IVS específicas; o backend aplica as regras aceitas.
- Em caso de bloqueio de credencial na câmera (lock temporário), a API retorna mensagem amigável com `RmLock`.
