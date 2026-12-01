# FalaAI::DiagnosticParticipant

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **interlocutor** | **String** | Exact speaker label from the dialog (e.g. &#39;Speaker 1&#39;) |  |
| **name** | **String** | Participant name (optional) | [optional] |
| **role** | **String** | Role (always EN-US token): agent | client | bot | agent_requester | agent_custodian (optional — omit/empty when unknown) | [optional] |

## Example

```ruby
require 'falaai-api'

instance = FalaAI::DiagnosticParticipant.new(
  interlocutor: null,
  name: null,
  role: null
)
```

