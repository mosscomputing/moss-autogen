# moss-autogen

Cryptographic signing for Microsoft AutoGen multi-agent conversations using ML-DSA-44 post-quantum signatures.

[![PyPI](https://img.shields.io/pypi/v/moss-autogen)](https://pypi.org/project/moss-autogen/)
[![License](https://img.shields.io/badge/license-BSL--1.1-blue)](LICENSE)

## Overview

moss-autogen integrates MOSS cryptographic signing into your AutoGen workflows. Every message, function result, and conversation gets a tamper-evident signature using ML-DSA-44 (NIST FIPS 204), the post-quantum cryptographic standard. This creates an immutable audit trail for compliance, debugging, and multi-agent accountability.

## Installation

```bash
pip install moss-autogen
```

## Quick Start

```python
from autogen import AssistantAgent
from moss_autogen import sign_message, sign_function_result

# Create your agent
agent = AssistantAgent(name="analyst", llm_config={"model": "gpt-4"})

# Get a reply and sign it
reply = agent.generate_reply(messages=[{"content": "Analyze this"}])
result = sign_message(reply, agent_id="analyst")
print(f"Signed: {result.signature[:20]}...")

# Sign function/tool results
func_result = execute_tool(args)
result = sign_function_result(func_result, agent_id="analyst", function="execute_tool")
```

## Features

- **ML-DSA-44 signatures** - Post-quantum cryptographic standard (NIST FIPS 204)
- **Message signing** - Sign every agent message
- **Function result signing** - Sign tool/function execution results
- **Conversation signing** - Sign entire conversation histories
- **Policy enforcement** - Block high-risk actions with enterprise policies
- **Multi-agent tracing** - Track conversations across agent teams
- **Offline verification** - Verify signatures without network access

## Usage Examples

### Basic Usage

```python
from moss_autogen import sign_message, sign_conversation, verify_envelope

# Sign a message
result = sign_message(
    {"role": "assistant", "content": "Analysis complete"},
    agent_id="analyst"
)

# Sign entire conversation
result = sign_conversation(chat_history, agent_id="chat-session")

# Verify any envelope
verify_result = verify_envelope(result.envelope)
print(f"Valid: {verify_result.valid}, Subject: {verify_result.subject}")
```

### With Policy Enforcement

```python
import os
os.environ["MOSS_API_KEY"] = "your-api-key"

from moss_autogen import sign_message

result = sign_message(
    {"role": "assistant", "content": "Transfer approved"},
    agent_id="finance-agent",
    context={"user_id": "u123", "action": "transfer"}
)

if result.blocked:
    print(f"Blocked by policy: {result.policy.reason}")
```

## API Reference

| Function | Description |
|----------|-------------|
| `sign_message()` | Sign a message |
| `sign_message_async()` | Async version |
| `sign_function_result()` | Sign tool/function result |
| `sign_function_result_async()` | Async version |
| `sign_conversation()` | Sign full conversation |
| `sign_conversation_async()` | Async version |
| `sign_reply()` | Sign generate_reply output |
| `sign_reply_async()` | Async version |
| `verify_envelope()` | Verify a signed envelope |
| `enterprise_enabled()` | Check if enterprise mode is active |

## Configuration

| Environment Variable | Description |
|---------------------|-------------|
| `MOSS_API_KEY` | API key for enterprise features (policy enforcement, SIEM) |
| `MOSS_API_URL` | Custom API endpoint (default: api.mosscomputing.com) |

## Links

- [Documentation](https://docs.mosscomputing.com/sdks/autogen)
- [Dashboard](https://app.mosscomputing.com)
- [PyPI](https://pypi.org/project/moss-autogen/)

## License

Business Source License 1.1 - Production use requires a [MOSS subscription](https://mosscomputing.com/pricing).
