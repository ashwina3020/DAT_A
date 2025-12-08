# TryCUA vs Agent S3: Comprehensive Comparison

**Document Version:** 1.0  
**Last Updated:** December 8, 2025

---

## Executive Summary

This document provides a detailed technical comparison between **TryCUA** (Cua.ai) and **Agent S3** (Simular AI), two leading Computer-Use Agent platforms. While both aim to automate computer interactions through visual understanding, they differ significantly in architecture, deployment strategies, feature sets, and use cases.

### Quick Comparison Matrix

| Aspect | TryCUA | Agent S3 |
|--------|--------|----------|
| **Architecture** | Composed agents (flexible) | Unified agent framework |
| **Deployment** | Cloud-native, local VMs | Local execution only |
| **Model Flexibility** | 100+ models via providers | OpenAI, Anthropic, Gemini, vLLM |
| **Grounding** | Specialized models (GTA1, UI-TARS) | Integrated in framework |
| **Performance** | Varies by model combo | 69.9% (BoN), 62.6% (single) |
| **Sandboxing** | Built-in (Cloud, Docker, VMs) | Manual setup required |
| **Video Recording** | Yes (built-in) | External tooling needed |
| **Learning Curve** | Higher (model selection) | Lower (plug-and-play) |
| **Cost Model** | Pay-per-run | Local execution (free) |
| **Production Ready** | Yes | Yes |

---

## 1. How Each Platform Works

### 1.1 TryCUA (Cua.ai) Architecture

TryCUA operates on a **composed agent model** that separates concerns into two distinct phases:

#### Planning Phase
- A large language model (LLM) analyzes the task and decides high-level actions
- Plans sequences like `click("find button")`, `type("username")`, `scroll()`
- Supports any vision-enabled LiteLLM-compatible model

#### Grounding Phase
- A specialized **grounding model** converts abstract descriptions to precise screen coordinates
- Predicts exact click locations for UI elements
- Runs in parallel with planning for efficiency

#### Agent Loop
```
1. Take Screenshot → 2. LLM Plans Actions → 3. Grounding Predicts Coordinates
→ 4. Execute Actions → 5. Feedback Loop Until Complete
```

**Key Concept: Flexibility Through Composition**
- Choose any LLM for planning (Claude, GPT-4, Gemini, local models)
- Choose any grounding model (GTA1, UI-TARS, Moondream3, OmniParser)
- Combine them as `"grounding_model+planning_model"`

---

### 1.2 Agent S3 (Simular AI) Architecture

Agent S3 employs a **unified, hierarchical-free design** that integrates planning and grounding into a single framework:

#### Single Agent Design
- Removed hierarchical manager–worker structure from S2
- Native coding agent can execute Python/Bash code directly
- Integrated visual understanding and action planning in one model

#### Core Components

**Worker Agent**
- Generates actions based on visual input and task description
- Can interact via GUI or code execution
- Maintains trajectory memory (max 8 image turns by default)

**Reflection Agent** (optional)
- Reviews agent decisions and provides feedback
- Helps correct course when off-track
- Can be disabled for speed optimization

**Grounding System**
- Uses UI-TARS-1.5-7B or similar models to map descriptions to coordinates
- Built into the framework rather than as external component

#### Behavior Best-of-N (bBoN) - Scaling Strategy
- Runs multiple agent instances in parallel
- Generates "behavior narratives" from each run
- A judge model selects the best outcome based on facts
- Dramatically improves reliability: 62.6% → 69.9% on OSWorld

---

## 2. Why We Chose TryCUA Over Agent S3

### 2.1 Architectural Advantages

#### 1. **Maximum Flexibility**
- **TryCUA**: Compose any grounding model with any LLM
  - Use GTA1-7B for precise clicks + Claude 3.5 Sonnet for reasoning
  - Swap models without re-implementing agent logic
  
- **Agent S3**: Fixed architecture
  - Must choose from predefined model combinations
  - Less freedom in optimizing for specific use cases

#### 2. **Model Provider Ecosystem**
- **TryCUA**: 100+ models via LiteLLM
  - OpenAI, Anthropic, Google, Open Router, Hugging Face, Ollama, MLX
  - Local inference support for privacy-critical applications
  
- **Agent S3**: Limited to major providers
  - OpenAI (GPT-5, GPT-4o)
  - Anthropic (Claude family)
  - Gemini, Open Router, vLLM
  - Less flexibility for specialized or proprietary models

#### 3. **Production Deployment Options**
- **TryCUA**:
  - Cloud Sandbox (easiest, fully managed)
  - Docker (Linux on any OS)
  - Windows Sandbox (native Windows)
  - macOS Sandbox (via Lume)
  - Host desktop (full system access)
  
- **Agent S3**:
  - Local execution only
  - Requires manual environment setup
  - Grounding model hosting (UI-TARS on HuggingFace endpoints)
  - More operational overhead

#### 4. **Built-in Safety & Monitoring**
- **TryCUA**:
  - Sandboxed execution environments by default
  - Video recording and trajectory saving
  - Budget tracking and cost limits
  - Callback hooks for custom monitoring
  
- **Agent S3**:
  - Local code execution (requires careful security consideration)
  - No built-in recording or tracing
  - Must implement monitoring separately

---

### 2.2 Feature-Specific Advantages

#### Video Recording & Session Playback
- **TryCUA**: Native video recording in all environments
  - Automatic trajectory saving
  - Perfect for auditing, debugging, and user demonstration
  
- **Agent S3**: No built-in recording
  - Must implement custom screenshot capture
  - No official playback mechanism

#### Sandboxing
- **TryCUA**: Enterprise-grade sandboxing
  - Ephemeral or persistent VMs
  - Automatic cleanup
  - Isolated network access
  - Perfect for handling untrusted code
  
- **Agent S3**: Runs code directly on host machine
  - Full system permissions
  - Security risk with untrusted inputs
  - Better for personal/trusted use only

#### Cost Optimization
- **TryCUA**: 
  - Prompt caching support (Anthropic)
  - Budget management (`max_trajectory_budget`)
  - Usage tracking and telemetry
  - Helps control per-task costs
  
- **Agent S3**:
  - Runs locally (free infrastructure)
  - Still incurs API costs for model calls
  - No built-in cost controls

---

### 2.3 Development Experience

#### Learning Curve
- **TryCUA**: Steeper initially
  - Must understand agent loop, grounding models, composition
  - More configuration options
  
- **Agent S3**: Simpler setup
  - Installation: `pip install gui-agents`
  - More opinionated defaults
  - Fewer configuration choices

#### Debugging & Observability
- **TryCUA**: 
  - Detailed trajectory saving
  - Callback system for introspection
  - Streaming response handling
  - Structured logging
  
- **Agent S3**:
  - Max trajectory length = 8 images
  - Less visibility into internal decision-making
  - Reflection agent helps but adds complexity

#### Extensibility
- **TryCUA**: Custom tools, custom loops, custom computers
  - Plugin architecture
  - MCP Server support
  
- **Agent S3**: Limited extensibility
  - Focused on core agent functionality
  - Less room for customization

---

## 3. Inbuilt Features Comparison

### 3.1 Video Recording

#### TryCUA
```python
# Automatic video recording for all computers
agent = ComputerAgent(
    model="anthropic/claude-sonnet-4-5-20250929",
    tools=[Computer(os_type="linux", provider_type="cloud")],
    trajectory_dir="trajectories"  # Auto-saves videos + screenshots
)

# Features:
# - Frame-by-frame capture
# - Indexed by timestamp
# - Perfect for audit trails
# - Works with all deployment types
```

**Benefits:**
- Compliance and auditability
- Debugging failed runs
- Demonstrating automation to stakeholders
- Training data for model improvements

#### Agent S3
- No built-in video recording
- Screenshots capture requires manual implementation
- Limited to trajectory memory (8 images max)

**Workaround:**
```python
# Manual screenshot saving required
screenshot = page.screenshot()
screenshot.save(f"step_{i}.png")
```

---

### 3.2 Sandboxing & Isolation

#### TryCUA Sandbox Types

**Cloud Sandbox (Recommended for Production)**
```python
computer = Computer(
    os_type="linux",
    provider_type="cloud",
    name="your-sandbox-name",
    api_key="your-api-key"
)
# ✅ Fully isolated
# ✅ Auto-cleanup
# ✅ Managed infrastructure
# ✅ Video recording included
```

**Docker Sandbox (Local Development)**
```python
computer = Computer(
    os_type="linux",
    provider_type="docker",
    image="trycua/cua-xfce:latest"
)
# ✅ Lightweight XFCE or full Kasm
# ✅ Ephemeral by default
# ✅ Network isolation
```

**Windows Sandbox (Windows Only)**
```python
computer = Computer(
    os_type="windows",
    provider_type="winsandbox",
    ephemeral=True
)
# ✅ Always ephemeral
# ✅ Built-in Windows feature
# ✅ Strong isolation
```

**macOS Sandbox (Lume CLI)**
```python
computer = Computer(
    os_type="macos",
    provider_type="lume",
    name="macos-sequoia-cua:latest"
)
# ✅ VM-level isolation
# ✅ Reproducible environments
```

#### Agent S3 Sandboxing

**Local Code Execution (Optional)**
```python
from gui_agents.s3.utils.local_env import LocalEnv

local_env = LocalEnv()
grounding_agent = OSWorldACI(
    env=local_env,  # Enables code execution
    enable_local_env=True
)
# ⚠️ WARNING: Executes arbitrary Python/Bash
# ⚠️ No sandboxing - runs with user permissions
# ⚠️ 30-second timeout on Bash scripts
```

**Key Limitation**: Agent S3's local execution runs on the host machine with the user's permissions. There's no built-in isolation mechanism.

---

### 3.3 Prompt Caching

#### TryCUA

**Automatic for Anthropic Models**
```python
agent = ComputerAgent(
    model="anthropic/claude-sonnet-4-5-20250929",
    use_prompt_caching=True  # Enables ephemeral cache
)
# Saves tokens on repeated prompts
# Reduces latency for similar tasks
# 25-50% cost reduction on cached content
```

**OpenAI Support**
- Automatic for prompts >1000 tokens
- No configuration needed
- Works transparently

**Benefits:**
- Reduced API costs (20-50% savings)
- Faster response times
- Ideal for iterative tasks

#### Agent S3
- No built-in prompt caching support
- Must implement token-level optimization manually
- Higher cumulative costs for repeated patterns

---

### 3.4 Budget Management & Cost Tracking

#### TryCUA
```python
agent = ComputerAgent(
    model="anthropic/claude-sonnet-4-5-20250929",
    max_trajectory_budget=5.0,  # $5.00 max cost
    # OR with advanced options
    max_trajectory_budget={
        "max_budget": 5.0,
        "raise_error": True,  # Stop on budget exceed
        "warn_at": 4.5
    }
)

# Automatic tracking of:
# - Token usage
# - Cost per operation
# - Cumulative spend
# - Budget alerts
```

#### Agent S3
- No built-in cost tracking
- Difficult to estimate per-task costs
- Manual budget management required

---

## 4. Performance Benchmarks

### 4.1 Agent S3 Performance Metrics

**OSWorld Benchmark** (100-step tasks)
```
Single Agent Run:        62.6%
+ Behavior Best-of-N:    69.9% ✨ State-of-the-art
vs Human Performance:     72%
```

**Generalization Tests**
```
WindowsAgentArena:
  Single Agent:          50.2%
  + Best-of-N (3 runs):  56.6%

AndroidWorld:
  Single Agent:          68.1%
  + Best-of-N (3 runs):  71.6%
```

**Human Alignment**
- Judge model accuracy: 92.8% (vs human evaluation)
- Can effectively select best runs across variants

### 4.2 TryCUA Performance

Performance depends on model composition:

**Strong Configurations**
| Grounding | Planning | OSWorld | Strengths |
|-----------|----------|---------|-----------|
| UI-TARS 1.5 | GPT-5 | ~65-70% | Highest accuracy |
| GTA1-7B | Claude 3.5 | ~60-65% | Best reasoning |
| GTA1-72B | GPT-4o | ~62-68% | Good balance |
| Moondream3 | GPT-4o | ~55-60% | Lightweight |

**Cost-Performance Trade-offs**
- Local grounding (GTA1-7B): Lower cost, good accuracy
- Cloud planning (GPT-5): Higher cost, better reasoning
- Lightweight combos: Lower cost, acceptable accuracy

---

## 5. Detailed Feature Matrix

### Agent & Model Support

| Feature | TryCUA | Agent S3 |
|---------|--------|----------|
| All-in-one CUA models | ✅ | ✅ |
| Composed agents | ✅ | ❌ |
| Grounding models | ✅ 20+ models | ✅ UI-TARS only |
| Planning LLMs | ✅ 100+ via LiteLLM | ✅ Limited providers |
| Custom loops | ✅ | ❌ |
| Human-in-the-loop | ✅ | ❌ |

### Deployment & Infrastructure

| Feature | TryCUA | Agent S3 |
|---------|--------|----------|
| Cloud sandbox | ✅ | ❌ |
| Docker support | ✅ | ❌ |
| Windows sandbox | ✅ | ❌ |
| macOS VM | ✅ | ❌ |
| Host desktop | ✅ | ✅ |
| Ephemeral cleanup | ✅ | ❌ |

### Monitoring & Debugging

| Feature | TryCUA | Agent S3 |
|---------|--------|----------|
| Video recording | ✅ | ❌ |
| Trajectory saving | ✅ | ❌ |
| Callback hooks | ✅ | ❌ |
| Structured logging | ✅ | ❌ |
| Cost tracking | ✅ | ❌ |
| Budget limits | ✅ | ❌ |
| Prompt caching | ✅ | ❌ |
| Usage telemetry | ✅ | ❌ |

### Code Execution

| Feature | TryCUA | Agent S3 |
|---------|--------|----------|
| Sandboxed Python | ✅ | ❌ |
| Bash execution | ✅ | ✅ (local) |
| Code agent | ✅ | ✅ |
| Isolation level | High | None |

---

## 6. Use Case Alignment

### Choose TryCUA If:

✅ **Production Deployment**
- Enterprise requirements for audit trails
- Compliance/regulatory needs
- Need video recording for evidence

✅ **Multi-Model Flexibility**
- Want to test different LLM/grounding combinations
- Using proprietary or local models
- Optimizing for cost vs. accuracy

✅ **Complex Workflows**
- Long-running automation (1+ hour)
- Budget constraints matter
- Need detailed debugging information

✅ **Security-Critical Tasks**
- Handling sensitive data
- Need network isolation
- Untrusted input handling

✅ **Development & Research**
- Building custom agents
- Experimenting with model combinations
- Extending functionality

### Choose Agent S3 If:

✅ **Quick Prototyping**
- Simple proof-of-concept
- Limited time to implement
- Minimal configuration needed

✅ **High-Accuracy Tasks**
- Willing to pay for best performance
- Can handle best-of-N strategies
- Need near-human accuracy (69.9%)

✅ **Cost-Sensitive (Local)**
- Running locally only
- Want to minimize API costs
- Can manage infrastructure yourself

✅ **Research/Academic**
- Benchmarking on OSWorld
- Publishing results
- Academic AI development

✅ **Simple GUI Automation**
- Standard web/desktop apps
- Clear, straightforward tasks
- <10 step workflows

---

## 7. Technical Deep Dive

### 7.1 TryCUA Agent Loop Implementation

```python
from agent import ComputerAgent
from computer import Computer

async def example_workflow():
    computer = Computer(
        os_type="linux",
        provider_type="cloud",
        name="production-sandbox",
        api_key="api_key"
    )
    
    agent = ComputerAgent(
        model="huggingface-local/HelloKKMe/GTA1-7B+anthropic/claude-sonnet-4-5-20250929",
        tools=[computer],
        use_prompt_caching=True,
        max_trajectory_budget=10.0,
        trajectory_dir="./runs"
    )
    
    messages = [{
        "role": "user",
        "content": "Fill out the contact form and submit"
    }]
    
    async for result in agent.run(messages, stream=True):
        # Process streaming chunks
        for item in result["output"]:
            if item["type"] == "message":
                print(item["content"][0]["text"])
            elif item["type"] == "computer_call":
                print(f"Action: {item['action']['type']}")
```

**Key Advantages:**
- Flexible model composition
- Streaming responses
- Automatic cost tracking
- Video recording on all backends

### 7.2 Agent S3 Implementation

```python
from gui_agents.s3.agents.agent_s import AgentS3
from gui_agents.s3.agents.grounding import OSWorldACI
import pyautogui

engine_params = {
    "engine_type": "openai",
    "model": "gpt-5-2025-08-07",
    "temperature": 1.0
}

engine_params_for_grounding = {
    "engine_type": "huggingface",
    "model": "ui-tars-1.5-7b",
    "base_url": "http://localhost:8080",
    "grounding_width": 1920,
    "grounding_height": 1080
}

grounding_agent = OSWorldACI(
    platform="linux",
    engine_params_for_generation=engine_params,
    engine_params_for_grounding=engine_params_for_grounding,
    width=1920,
    height=1080
)

agent = AgentS3(
    engine_params,
    grounding_agent,
    platform="linux",
    enable_reflection=True
)

# Execute task
screenshot = pyautogui.screenshot()
info, action = agent.predict(
    instruction="Fill out form",
    observation={"screenshot": screenshot}
)
exec(action[0])
```

**Key Characteristics:**
- Unified agent design
- Built-in reflection
- Direct Python code execution
- Manual screenshot management

---

## 8. Migration Guide: Agent S3 → TryCUA

If you're currently using Agent S3 and want to migrate:

### Step 1: Model Selection
```python
# Agent S3
from gui_agents.s3.agents.agent_s import AgentS3

# TryCUA (equivalent)
from agent import ComputerAgent

# Instead of:
# UI-TARS + GPT-5

# Use:
agent = ComputerAgent(
    model="huggingface-local/ByteDance-Seed/UI-TARS-1.5-7B+openai/gpt-5"
)
```

### Step 2: Computer Setup
```python
# Agent S3 (manual)
import pyautogui
screenshot = pyautogui.screenshot()

# TryCUA (integrated)
from computer import Computer

computer = Computer(
    os_type="linux",
    provider_type="cloud",
    name="sandbox"
)
# Integrated video recording, cleanup, monitoring
```

### Step 3: Execution Loop
```python
# Agent S3 (manual loop)
screenshot_bytes = screenshot_to_bytes()
info, action = agent.predict(instruction, observation)

# TryCUA (automatic)
async for result in agent.run(messages):
    # Processing handled automatically
    pass
```

### Migration Checklist
- [ ] Select appropriate model combination
- [ ] Choose computer provider (cloud, docker, etc.)
- [ ] Update API keys (environment variables)
- [ ] Test on simple task first
- [ ] Verify video recording works
- [ ] Set up budget tracking
- [ ] Configure callbacks for monitoring

---

## 9. Conclusion & Recommendation

### Summary Decision Tree

```
Do you need production-grade features?
├─ YES → Use TryCUA
│   ├─ Video recording required?
│   │   └─ YES → Cloud sandbox
│   ├─ Multi-model flexibility?
│   │   └─ YES → Composed agents
│   └─ Cost optimization?
│       └─ YES → Prompt caching + budget tracking
│
└─ NO → Consider Agent S3
    ├─ Quick prototype?
    │   └─ YES → Simple setup
    └─ Highest accuracy needed?
        └─ YES → Behavior Best-of-N strategy
```

### Recommendation by Scenario

| Scenario | Recommendation | Rationale |
|----------|---|---|
| Enterprise production | TryCUA | Audit trails, compliance, sandboxing |
| Quick POC | Agent S3 | Faster setup, simpler API |
| Research benchmark | Agent S3 | State-of-the-art results, OSWorld focus |
| Cost-optimized SaaS | TryCUA | Budget controls, prompt caching |
| Security-critical | TryCUA | Sandboxing, isolation |
| ML experimentation | TryCUA | Model composition, flexibility |
| Simple automation | Either | Agent S3 if local only, TryCUA for cloud |

---

## 10. Additional Resources

### TryCUA
- **Documentation**: https://cua.ai/docs
- **GitHub**: https://github.com/trycua/cua
- **Discord**: https://discord.com/invite/mVnXXpdE85
- **Pricing**: https://cua.ai/pricing

### Agent S3
- **Blog**: https://www.simular.ai/articles/agent-s3
- **GitHub**: https://github.com/simular-ai/Agent-S
- **Paper**: https://arxiv.org/abs/2510.02250
- **Cloud IDE**: https://cloud.simular.ai/

---

**For questions or clarifications on this comparison, please refer to the official documentation of each platform.**
