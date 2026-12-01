# FalaAI::Participant

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **interlocutor** | **String** | Exact identifier as used in dialog (e.g. &#39;Interlocutor 1&#39;, &#39;Antonio&#39;) |  |
| **name** | **String** | Participant name (humanizes report, does not affect logic) | [optional] |
| **role** | **String** | Role (always EN-US token): agent (human operator), client (customer), bot (IVR/AI), agent_requester (B2B agent who requests the data), agent_custodian (B2B agent who holds/provides the data). Required for risk audit. |  |

## Example

```ruby
require 'falaai-api'

instance = FalaAI::Participant.new(
  interlocutor: null,
  name: null,
  role: null
)
```

