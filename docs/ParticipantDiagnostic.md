# FalaAI::ParticipantDiagnostic

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **interlocutor** | **String** | Exact speaker label from the dialog (e.g. &#39;Speaker 1&#39;) |  |
| **role** | **String** | Role (always EN-US token): agent | client | bot | agent_requester | agent_custodian (null when not informed/inferred) | [optional] |
| **name** | **String** | Participant name if mentioned in the dialogue | [optional] |
| **confidence** | **String** | high | medium | low | [optional] |
| **source** | **String** | Role source (input/inferred) | [optional] |
| **evidence** | **String** | Primeira evidencia valida (compatibilidade; no timestamps) | [optional] |
| **evidences** | **Array&lt;String&gt;** | Ate 3 evidencias literais discriminantes do papel | [optional] |

## Example

```ruby
require 'falaai-api'

instance = FalaAI::ParticipantDiagnostic.new(
  interlocutor: null,
  role: null,
  name: null,
  confidence: null,
  source: null,
  evidence: null,
  evidences: null
)
```

