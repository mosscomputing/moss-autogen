# moss-autogen

MOSS signing integration for AutoGen agents. **Unsigned output is broken output.**

[![PyPI](https://img.shields.io/pypi/v/moss-autogen)](https://pypi.org/project/moss-autogen/)

## Installation

```bash
pip install moss-autogen
```

## Usage

```python
from autogen import AssistantAgent
from moss_autogen import signed_agent

# Create your AutoGen agent
agent = AssistantAgent(
    name="analyst",
    llm_config={"model": "gpt-4"}
)

# Wrap with MOSS signing
agent = signed_agent(agent, "moss:lab:analyst")

# After agent replies, signature is available
reply = agent.generate_reply(messages=[{"content": "Analyze this data"}])
envelope = agent.moss_envelope  # MOSS Envelope with signature

# envelope.signature: ML-DSA-44 post-quantum signature
# envelope.timestamp: Signed timestamp
# envelope.verify(): Returns VerifyResult
```

## Verification

```python
from moss import verify

# Verify the agent's output - no network required
result = verify(agent.moss_envelope)

if result.valid:
    print(f"Signed by: {result.subject}")
    print(f"At: {agent.moss_envelope.timestamp}")
else:
    print(f"Invalid: {result.reason}")

# Or use envelope.verify() directly
result = agent.moss_envelope.verify()
assert result.valid
```

## Execution Record

Each signed output produces a verifiable execution record:

```
agent_id:      moss:lab:analyst
timestamp:     2026-01-18T12:34:56Z
sequence:      1
payload_hash:  SHA-256:abc123...
signature:     ML-DSA-44:xyz789...
status:        VERIFIED
```

## Multi-Agent Scenarios

```python
from autogen import AssistantAgent, UserProxyAgent
from moss_autogen import signed_agent

assistant = signed_agent(
    AssistantAgent(name="assistant", ...),
    "moss:team:assistant"
)

analyst = signed_agent(
    AssistantAgent(name="analyst", ...),
    "moss:team:analyst"
)

# Each agent's replies are independently signed
# Check assistant.moss_envelope or analyst.moss_envelope after interactions
```

## Evidence Retention

Free tier provides runtime enforcement only. Production environments require retained, verifiable execution records.

See [mosscomputing.com](https://mosscomputing.com) for evidence continuity options.

## Links

- [moss-sdk](https://pypi.org/project/moss-sdk/) - Core MOSS SDK
- [mosscomputing.com](https://mosscomputing.com) - Project site
- [app.mosscomputing.com](https://app.mosscomputing.com) - Dashboard

## License

MIT
