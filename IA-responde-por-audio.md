# IA responde por áudio (voz da IA)

**Issue:** [ControleOnline/api-whisper#19](https://github.com/ControleOnline/api-whisper/issues/19) · sub-tasks [integration#127](https://github.com/ControleOnline/api-platform-integration/issues/127), [mcp#167](https://github.com/ControleOnline/api-platform-mcp/issues/167), [ui-common#192](https://github.com/ControleOnline/ui-common/issues/192), [ui-manager#58](https://github.com/ControleOnline/ui-manager/issues/58)
**Versões:** api-whisper 1.1.3 · integration 1.0.27 · mcp 1.0.66 · api-community 1.10.198 · ui-common 1.2.145 · ui-manager 1.0.35 · app-community 1.10.254

## O que faz

A IA da empresa responde o cliente do WhatsApp com **mensagem de voz**. A empresa escolhe no MANAGER, em **Integrações → Voz da IA**:

| Campo | Efeito |
| --- | --- |
| Responder por áudio | `Nunca` (padrão) · `Quando o cliente mandar áudio` · `Sempre` |
| Voz | voz do api-whisper, com botão **Ouvir prévia** |
| Velocidade | 0,5x a 2x (aplicada na síntese) |
| Pausa entre frases | sem pausa, curta, média ou longa (aplicada na síntese) |
| Cadência | texto livre: vai para o prompt da IA (como ela escreve o que vai ser falado) |
| Personalidade da fala | texto livre: vai para o prompt da IA |

A resposta continua escrita na conversa (CRM/Suporte mostram o texto e o player de áudio).

## Fluxo

```mermaid
sequenceDiagram
    participant C as Cliente (WhatsApp)
    participant API as api-community (mcp + integration)
    participant W as api-whisper (w.controleonline.com)
    C->>API: mensagem (áudio é transcrito antes, /transcrip)
    API->>API: McpChatVoice.wantsAudio(modo, mensagem do cliente)
    API->>API: LLM com prompt + personalidade e cadência
    API->>W: POST /speak {text, voice, speed, pause}
    W-->>API: audio/ogg (Opus)
    API->>API: File "ai-voice" + resposta da IA com o arquivo
    API->>C: WhatsApp oficial: mensagem de voz (voice: true), sem repetir o texto
```

## Peças

| Repositório | Peça | Papel |
| --- | --- | --- |
| api-whisper | `POST /speak`, `GET /voices` (`python/tts.py`) | Piper (open-source, CPU, local) → ffmpeg → OGG/Opus mono. Vozes em `var/voices` |
| api-platform-integration | `SpeechSynthesisService` | cliente Guzzle do api-whisper (`WHISPER_URL`, `WHISPER_TOKEN`), guarda o áudio como `File` de contexto `ai-voice` |
| api-platform-integration | `WhatsAppCloudMediaService` / `WhatsAppService` | áudio `ai-voice` vai como voz e sem o texto; se a Meta recusar o áudio, o texto é enviado |
| api-platform-mcp | `McpChatVoice` + `McpChatVoiceController` | config `ai-voice` (tabela `configs`), `GET/PUT /mcp/chat/voice`, `POST /mcp/chat/voice/preview` |
| api-platform-mcp | `McpChatService::runQueuedChat` | decide o áudio, soma o prompt de voz, sintetiza antes de salvar a resposta |
| ui-common / ui-manager | `AiVoiceConfigPage` + rota | tela no MANAGER |

## Regras

- Resposta com link ou com mais de 1.500 caracteres vai **em texto** (link precisa ser clicável; o api-whisper corta em 2.000).
- Falha na síntese ou no armazenamento: a resposta vai em texto; o motivo fica no log (`AI voice: ...`).
- WhatsApp não oficial (QR): o texto é enviado como antes.
- Prévia: funciona no web e no Android; no app iOS nativo o player não toca OGG/Opus.

## Vozes

Piper pt-BR instaladas: `pt_BR-faber-medium` (padrão), `pt_BR-cadu-medium`, `pt_BR-jeff-medium`, `pt_BR-edresson-low` — todas masculinas (o Piper não tem voz feminina pt-BR). Nova voz Piper: copiar `{id}.onnx` + `{id}.onnx.json` para `/home/whisper/api-whisper/var/voices` (ou `deploy/download-voices.sh <id>`) e reiniciar `whisper-api`.

## Operação

- Servidor: `w.controleonline.com` (serviço `whisper-api`, limite de 800 MB; a voz é carregada sob demanda e liberada após `TTS_IDLE_UNLOAD` s).
- Primeira síntese depois de ociosa: alguns segundos (carrega a voz); as seguintes, menos de 1 s por frase.
