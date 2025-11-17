# CLAUDE.md - AI Assistant Guide for Personal AI Starter Pack

> **Purpose:** This document provides comprehensive guidance for AI coding assistants (Claude, GPT, etc.) working on this codebase. It explains the project structure, development conventions, testing patterns, and decision-making frameworks.

**Last Updated:** 2025-11-17
**Project Type:** Personal Voice AI Assistant Framework
**Language:** Python 3.x
**Architecture:** Abstract Base Class with Multiple Implementations

---

## 📚 Table of Contents

1. [Quick Reference](#quick-reference)
2. [Project Architecture](#project-architecture)
3. [Codebase Structure](#codebase-structure)
4. [Development Workflows](#development-workflows)
5. [Code Conventions](#code-conventions)
6. [Testing Guidelines](#testing-guidelines)
7. [Common Tasks](#common-tasks)
8. [Debugging Guide](#debugging-guide)
9. [AI Assistant Dos and Don'ts](#ai-assistant-dos-and-donts)

---

## Quick Reference

### Essential Commands

```bash
# Setup
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows
pip install -r requirements.txt
cp .env.sample .env       # Then edit with API keys

# Run
python main.py                         # Main voice assistant
python structured_outputs_example.py   # Structured outputs demo

# Test (when tests exist)
pytest                                 # Run all tests
pytest tests/test_assistants.py       # Run specific test file
```

### Key Files Quick Map

| File | Purpose | Lines | When to Edit |
|------|---------|-------|--------------|
| `main.py` | Voice loop orchestration | 187 | Modify conversation flow |
| `assistants/assistants.py` | All assistant implementations | 375 | Add features, new assistants |
| `modules/constants.py` | Configuration & prompts | 126 | Change settings, prompts |
| `modules/typings.py` | Pydantic models | 64 | Add new tool schemas |
| `modules/simple_llm.py` | LLM builders | 79 | Add new model providers |
| `structured_outputs_example.py` | Structured outputs demo | 136 | Add example use cases |

### Current Configuration

```python
# Default settings (modules/constants.py)
ASSISTANT_TYPE = "OpenAISuperPAF"  # The featured implementation
DURATION = 30                       # Recording length in seconds
FS = 44100                          # Audio sample rate
CHANNELS = 1                        # Mono audio
CONVO_TRAIL_CUTOFF = 30            # Conversation memory limit
PERSONAL_AI_ASSISTANT_NAME = "Ada"
HUMAN_COMPANION_NAME = "Dan"
```

---

## Project Architecture

### High-Level Overview

```
Voice Input → Transcription → LLM Thinking → Tool Execution → Text-to-Speech → Audio Output
     ↓              ↓              ↓                ↓                ↓              ↓
  Microphone    Whisper/Groq   GPT-4o/Claude   Structured      ElevenLabs    Sounddevice
   Recording    /AssemblyAI     /Gemini        Outputs         /OpenAI TTS     Playback
```

### Design Patterns Used

1. **Abstract Base Class (PersonalAssistantFramework)**
   - Defines interface: `setup()`, `transcribe()`, `think()`, `speak()`
   - Ensures all implementations are compatible
   - Provides `@timeit_decorator` for performance tracking

2. **Decorator Pattern**
   - `@timeit_decorator` wraps all major operations
   - Automatically logs performance to JSON files
   - Non-invasive performance monitoring

3. **Factory Pattern (simple_llm.py)**
   - `build_mini_model()` - Creates GPT-4o-mini
   - `build_new_gpt4o()` - Creates GPT-4o
   - Abstracts model creation details

4. **Strategy Pattern**
   - Different transcription strategies (OpenAI, Groq, AssemblyAI)
   - Different TTS strategies (OpenAI, ElevenLabs)
   - Swappable at runtime via `ASSISTANT_TYPE`

5. **Pydantic Validation**
   - Type-safe data models
   - Automatic validation
   - Structured outputs for reliability

### Assistant Hierarchy

```
PersonalAssistantFramework (ABC)
├── OpenAIPAF (Basic OpenAI assistant)
│   └── OpenAISuperPAF (Extends with tool-calling)
├── AssElevenPAF (AssemblyAI + ElevenLabs)
└── GroqElevenPAF (Groq + ElevenLabs)
```

**Inheritance Explanation:**
- `OpenAISuperPAF` extends `OpenAIPAF` to inherit transcription and TTS
- Only overrides `setup()` and `think()` to add tool-calling capability
- Demonstrates good use of inheritance for feature extension

---

## Codebase Structure

### Directory Layout

```
personal-ai-starter-pack/
├── main.py                          # Entry point - voice loop
├── main_realtime_api.py             # Placeholder (empty)
├── structured_outputs_example.py    # Standalone demo
├── requirements.txt                 # Dependencies
├── .env.sample                      # API key template
├── .gitignore                       # Git exclusions
├── README.md                        # User documentation
├── UPDATES.md                       # Status report (NEW)
├── CLAUDE.md                        # This file (NEW)
│
├── assistants/
│   ├── __init__.py                  # (if exists)
│   └── assistants.py                # All 4 assistant classes
│
├── modules/
│   ├── __init__.py                  # Package marker
│   ├── constants.py                 # Configuration
│   ├── simple_llm.py                # LLM builders
│   └── typings.py                   # Pydantic models
│
├── img/
│   ├── reliable-ai-agents.png       # Documentation image
│   └── own-your-ai.png              # Documentation image
│
└── data/                            # Created at runtime (gitignored)
    ├── audio_YYYYMMDD_HHMMSS.wav    # Temporary audio files
    └── images/                      # Generated images
        └── openai/
            ├── version_0.png
            ├── version_1.png
            └── ...
```

### Module Responsibilities

#### `main.py` - Orchestration
**Purpose:** Main event loop for voice interaction
**Key Functions:**
- `record_audio()` - Captures microphone input
- `create_audio_file()` - Saves recording to WAV
- `build_prompt()` - Constructs conversation-aware prompts
- `main()` - Primary loop: record → transcribe → think → speak → repeat

**When to Edit:**
- Adding new steps to the voice pipeline
- Changing conversation flow
- Modifying recording behavior
- Adjusting conversation memory management

#### `assistants/assistants.py` - Implementation
**Purpose:** All assistant implementations in one file
**Classes:**
- `PersonalAssistantFramework` - Abstract base
- `OpenAIPAF` - Basic OpenAI implementation
- `AssElevenPAF` - AssemblyAI + ElevenLabs
- `GroqElevenPAF` - Groq + ElevenLabs
- `OpenAISuperPAF` - Advanced with tools

**When to Edit:**
- Adding new assistant types
- Adding new tools/functions
- Changing how transcription/TTS works
- Performance optimizations

#### `modules/constants.py` - Configuration
**Purpose:** Single source of truth for all configuration
**Contains:**
- Assistant selection
- Audio settings (sample rate, channels, duration)
- Voice IDs for ElevenLabs
- Prompt templates
- Directory paths

**When to Edit:**
- Changing default behavior
- Updating prompts
- Adding new configuration options
- Switching assistant types

#### `modules/typings.py` - Type Definitions
**Purpose:** Pydantic models for type safety and structured outputs
**Models:**
- `Interaction` - Conversation history item
- `GenerateImageParams` - Image generation parameters
- `ConvertImageParams` - Image conversion parameters
- `ResizeImageParams` - Image resizing parameters
- `OpenImageDirParams` - Directory opening parameters
- Enums: `ImageRatio`, `Style`, `ImageFormat`

**When to Edit:**
- Adding new tools (create new Pydantic model)
- Changing tool parameters
- Adding validation rules
- Extending conversation types

#### `modules/simple_llm.py` - LLM Abstraction
**Purpose:** Build LLM instances using Simon Willison's `llm` library
**Functions:**
- `build_mini_model()` - GPT-4o-mini
- `build_new_gpt4o()` - GPT-4o
- `prompt(model, prompt_text)` - Execute prompt

**When to Edit:**
- Adding new LLM providers
- Changing model selection
- Adjusting model parameters
- Adding prompt preprocessing

---

## Development Workflows

### Adding a New Tool to OpenAISuperPAF

**Example: Adding a "get current time" tool**

#### Step 1: Define the Pydantic Model (modules/typings.py)

```python
class GetCurrentTimeParams(BaseModel):
    """Get the current time in a specific timezone."""
    timezone: str = Field(
        description="Timezone name (e.g., 'America/New_York', 'UTC', 'Asia/Tokyo')"
    )
    format: str = Field(
        default="%Y-%m-%d %H:%M:%S",
        description="Time format string (Python strftime format)"
    )
```

#### Step 2: Implement the Tool Function (assistants/assistants.py)

```python
def get_current_time(self, params: GetCurrentTimeParams) -> bool:
    """Get current time in specified timezone."""
    try:
        import pytz
        from datetime import datetime

        tz = pytz.timezone(params.timezone)
        current_time = datetime.now(tz)
        formatted_time = current_time.strftime(params.format)

        print(f"🕐 Current time in {params.timezone}: {formatted_time}")
        return True
    except Exception as e:
        print(f"Error getting time: {str(e)}")
        return False
```

#### Step 3: Register the Tool (assistants/assistants.py in think() method)

```python
@PersonalAssistantFramework.timeit_decorator
def think(self, thought: str) -> str:
    client = openai.OpenAI()
    completion = client.beta.chat.completions.parse(
        model="gpt-4o-2024-08-06",
        messages=[
            {"role": "system", "content": "You are a helpful assistant."},
            {"role": "user", "content": thought},
        ],
        tools=[
            openai.pydantic_function_tool(GenerateImageParams),
            openai.pydantic_function_tool(ConvertImageParams),
            openai.pydantic_function_tool(ResizeImageParams),
            openai.pydantic_function_tool(OpenImageDirParams),
            openai.pydantic_function_tool(GetCurrentTimeParams),  # ADD THIS
        ],
    )

    # ... existing code ...

    tool_function_map = {
        "GenerateImageParams": self.generate_image,
        "ConvertImageParams": self.convert_image,
        "ResizeImageParams": self.resize_image,
        "OpenImageDirParams": self.open_image_directory,
        "GetCurrentTimeParams": self.get_current_time,  # ADD THIS
    }

    # ... rest of existing code ...
```

#### Step 4: Update the Prompt (modules/constants.py)

```python
OPENAI_SUPER_ASSISTANT_PROMPT_HEAD = f"""...
<tools>
    <!-- existing tools -->

    <get-current-time>
        <name>get_current_time</name>
        <trigger>If the human companion asks for the time or current time in a timezone, use this tool.</trigger>
        <parameter-details>
            <detail>
                Use standard timezone names like 'America/New_York', 'UTC', 'Europe/London'.
            </detail>
            <detail>
                Default format is ISO format if not specified.
            </detail>
        </parameter-details>
    </get-current-time>
</tools>
..."""
```

#### Step 5: Test

```bash
# Run the assistant
python main.py

# Speak: "What time is it in Tokyo?"
# Expected: Assistant calls get_current_time with timezone="Asia/Tokyo"
```

### Adding a New Assistant Implementation

**Example: Adding a Claude-based assistant**

#### Step 1: Create the Class (assistants/assistants.py)

```python
class ClaudeElevenPAF(PersonalAssistantFramework):
    """Claude transcription + thinking with ElevenLabs speech."""

    def setup(self):
        import anthropic
        self.anthropic_client = anthropic.Anthropic(
            api_key=os.getenv("ANTHROPIC_API_KEY")
        )
        self.elevenlabs_client = ElevenLabs(
            api_key=os.getenv("ELEVEN_API_KEY")
        )

    @PersonalAssistantFramework.timeit_decorator
    def transcribe(self, file_path):
        # Use Groq for transcription (Claude doesn't do audio)
        groq_client = Groq()
        with open(file_path, "rb") as file:
            transcription = groq_client.audio.transcriptions.create(
                file=(file_path, file.read()),
                model="distil-whisper-large-v3-en",
                response_format="text",
            )
        return str(transcription)

    @PersonalAssistantFramework.timeit_decorator
    def think(self, thought: str) -> str:
        message = self.anthropic_client.messages.create(
            model="claude-3-5-sonnet-20241022",
            max_tokens=1024,
            messages=[
                {"role": "user", "content": thought}
            ]
        )
        return message.content[0].text

    @PersonalAssistantFramework.timeit_decorator
    def generate_voice_audio(self, text: str):
        audio_generator = self.elevenlabs_client.generate(
            text=text,
            voice=ELEVEN_LABS_PRIMARY_SOLID_VOICE,
            model="eleven_turbo_v2_5",
            stream=False,
        )
        return b"".join(list(audio_generator))

    def speak(self, text: str):
        audio = self.generate_voice_audio(text)
        play(audio)
```

#### Step 2: Register in main.py

```python
from assistants.assistants import (
    OpenAISuperPAF,
    OpenAIPAF,
    AssElevenPAF,
    GroqElevenPAF,
    ClaudeElevenPAF  # ADD THIS
)

def main():
    # ... existing code ...

    if ASSISTANT_TYPE == "OpenAISuperPAF":
        assistant = OpenAISuperPAF()
    # ... existing elif blocks ...
    elif ASSISTANT_TYPE == "ClaudeElevenPAF":  # ADD THIS
        assistant = ClaudeElevenPAF()
        print("🚀 Initialized Claude-ElevenLabs Personal AI Assistant...")
    else:
        raise ValueError(f"Invalid assistant type: {ASSISTANT_TYPE}")
```

#### Step 3: Update constants.py

```python
# Add to assistant types section
# ASSISTANT_TYPE = "ClaudeElevenPAF"
```

#### Step 4: Document in README.md

```markdown
### Available Assistants
- `OpenAISuperPAF` - Full-featured with tools (recommended)
- `OpenAIPAF` - Basic OpenAI assistant
- `GroqElevenPAF` - Groq transcription + ElevenLabs
- `AssElevenPAF` - AssemblyAI + ElevenLabs
- `ClaudeElevenPAF` - Claude thinking + ElevenLabs (NEW)
```

---

## Code Conventions

### Style Guide

**Follow PEP 8** with these specific conventions:

#### Naming Conventions

```python
# Classes: PascalCase
class PersonalAssistantFramework:
    pass

# Functions/Methods: snake_case
def record_audio(duration, fs, channels):
    pass

# Constants: UPPER_SNAKE_CASE (in constants.py)
DURATION = 30
PERSONAL_AI_ASSISTANT_NAME = "Ada"

# Variables: snake_case
previous_interactions = []
audio_file = "recording.wav"

# Private methods: _leading_underscore
def _internal_helper(self):
    pass
```

#### Imports

```python
# Standard library imports first
import time
import os
from datetime import datetime
from typing import List

# Third-party imports second
import openai
import sounddevice as sd
from dotenv import load_dotenv

# Local imports last
from modules.constants import DURATION, FS
from modules.typings import Interaction
from assistants.assistants import OpenAISuperPAF
```

#### Type Hints

```python
# Always use type hints for function signatures
def build_prompt(latest_input: str, previous_interactions: List[Interaction]) -> str:
    pass

# Use Pydantic for complex types
class GenerateImageParams(BaseModel):
    prompts: List[str]
    image_ratio: Optional[ImageRatio] = None
    quality: Optional[str] = None
```

#### Docstrings

```python
def record_audio(duration=DURATION, fs=FS, channels=CHANNELS):
    """
    Simple function to record audio from the microphone.
    Gives you DURATION seconds of audio to speak into the microphone.
    After DURATION seconds, the recording will stop.
    Hit enter to stop the recording at any time.
    """
    # Implementation...
```

#### Error Handling

```python
# Specific exceptions, informative messages
try:
    with Image.open(input_path) as img:
        img.save(output_path, format=image_format.upper())
    print(f"🖼️ Converted {input_path} to {output_path}")
except FileNotFoundError:
    print(f"🟡 Warning: File {input_path} does not exist. Skipping.")
    return False
except Exception as e:
    print(f"Error converting {input_path}: {str(e)}")
    return False
```

### Emoji Convention

This codebase uses emojis for visual feedback. Stick to these conventions:

```python
# Status indicators
print("🔴 Recording...")           # Active recording
print("🟡 Press Enter...")         # Waiting for user action
print("🍞 Recording Complete")     # Task completed

# Operations
print("📝 Your Input...")          # Transcription result
print("🤖 AI Response...")         # AI output
print("📁 File saved...")          # File operation

# Specialized operations
print("🖼️ Generating image...")   # Image generation
print("📂 Opened directory...")    # Directory operation
print("⏰ Function took X sec")    # Performance timing
print("🚀 Initialized...")         # Setup complete
print("⚠️ Warning message")        # Warning

# Specific to tools
print("🕐 Current time...")        # Time-related
print("🌐 Web search...")          # Web operations
print("📧 Email sent...")          # Communication
```

### Prompting Convention

All prompts use XML-style tags for structure:

```python
prompt = f"""You are a helpful assistant named '{ASSISTANT_NAME}'.

<instructions>
    <rule>First rule here.</rule>
    <rule>Second rule here.</rule>
</instructions>

<previous-interactions>
    {previous_interactions_xml}
</previous-interactions>

<latest-input>
    {latest_input}
</latest-input>

Your Response:"""
```

**Why XML tags?**
- Clear structure for the LLM
- Easy to parse programmatically
- Resistant to prompt injection
- Visually distinct sections

---

## Testing Guidelines

### Testing Structure (To Be Implemented)

```
tests/
├── __init__.py
├── test_assistants.py           # Test assistant implementations
├── test_simple_llm.py           # Test LLM builders
├── test_typings.py              # Test Pydantic models
├── test_audio.py                # Test audio recording/playback
├── test_integration.py          # End-to-end tests
└── fixtures/
    ├── sample_audio.wav         # Test audio file
    └── sample_image.png         # Test image
```

### Unit Test Examples

#### Testing Assistant Instantiation

```python
# tests/test_assistants.py
import pytest
from assistants.assistants import (
    OpenAIPAF,
    OpenAISuperPAF,
    GroqElevenPAF,
    AssElevenPAF
)

def test_openai_paf_instantiation():
    """Test that OpenAIPAF can be instantiated."""
    assistant = OpenAIPAF()
    assert assistant is not None
    assert hasattr(assistant, 'setup')
    assert hasattr(assistant, 'transcribe')
    assert hasattr(assistant, 'think')
    assert hasattr(assistant, 'speak')

def test_openai_super_paf_inherits_openai_paf():
    """Test that OpenAISuperPAF properly inherits from OpenAIPAF."""
    assert issubclass(OpenAISuperPAF, OpenAIPAF)
```

#### Testing Pydantic Models

```python
# tests/test_typings.py
import pytest
from pydantic import ValidationError
from modules.typings import (
    GenerateImageParams,
    ImageRatio,
    Style
)

def test_generate_image_params_valid():
    """Test valid image generation parameters."""
    params = GenerateImageParams(
        prompts=["A sunset over mountains"],
        image_ratio=ImageRatio.SQUARE,
        quality="hd",
        style=Style.NATURAL
    )
    assert len(params.prompts) == 1
    assert params.quality == "hd"

def test_generate_image_params_invalid():
    """Test that invalid parameters raise validation error."""
    with pytest.raises(ValidationError):
        # Missing required 'prompts' field
        GenerateImageParams(
            image_ratio=ImageRatio.SQUARE
        )
```

#### Testing Tool Functions

```python
# tests/test_assistants.py
import os
import pytest
from assistants.assistants import OpenAISuperPAF
from modules.typings import ConvertImageParams, ImageFormat

@pytest.fixture
def assistant():
    """Fixture to create an OpenAISuperPAF instance."""
    asst = OpenAISuperPAF()
    asst.setup()
    return asst

def test_convert_image_nonexistent_file(assistant, tmp_path):
    """Test that convert_image handles missing files gracefully."""
    assistant.download_directory = str(tmp_path)

    params = ConvertImageParams(
        version_numbers=[0],
        image_format=ImageFormat.JPG
    )

    # Should return False and print warning, not crash
    result = assistant.convert_image(params)
    assert result is False
```

### Integration Test Example

```python
# tests/test_integration.py
import pytest
import os
from unittest.mock import Mock, patch
from main import main, build_prompt
from modules.typings import Interaction

@patch('main.input', side_effect=['', KeyboardInterrupt])
@patch('main.sd.rec')
@patch('main.sd.stop')
def test_main_loop_single_iteration(mock_stop, mock_rec, mock_input):
    """Test one iteration of the main loop."""
    # This would test the full pipeline with mocked audio input
    # Implementation would require significant mocking
    pass
```

### Running Tests

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=. --cov-report=html

# Run specific test file
pytest tests/test_assistants.py

# Run specific test
pytest tests/test_assistants.py::test_openai_paf_instantiation

# Verbose output
pytest -v

# Show print statements
pytest -s
```

---

## Common Tasks

### Task: Update Assistant Voice or Model

**Change ElevenLabs Voice:**

1. Go to [ElevenLabs Voice Library](https://elevenlabs.io/voice-library)
2. Find a voice and copy its ID
3. Update `modules/constants.py`:
   ```python
   ELEVEN_LABS_PRIMARY_SOLID_VOICE = "your_voice_id_here"
   ```

**Change OpenAI TTS Voice:**

Edit `assistants/assistants.py` in `OpenAIPAF.generate_voice_audio()`:
```python
response = openai.audio.speech.create(
    model="tts-1-hd",
    voice="alloy",  # Options: alloy, echo, fable, onyx, nova, shimmer
    input=text
)
```

**Change LLM Model:**

Edit `modules/simple_llm.py`:
```python
def build_mini_model():
    return llm.get_model("gpt-4o")  # Change from gpt-4o-mini to gpt-4o
```

Or for OpenAISuperPAF, edit `assistants.py` in the `think()` method:
```python
completion = client.beta.chat.completions.parse(
    model="gpt-4o-2024-08-06",  # Change model here
    # ...
)
```

### Task: Adjust Recording Duration

**Option 1: Edit constants.py (permanent)**
```python
DURATION = 60  # Change from 30 to 60 seconds
```

**Option 2: Command-line argument (requires implementation)**
```bash
# NOT YET IMPLEMENTED - See "What's Left To Do"
python main.py --duration 60
```

### Task: Change Conversation Memory Length

Edit `modules/constants.py`:
```python
CONVO_TRAIL_CUTOFF = 50  # Remember last 50 interactions (25 exchanges)
```

In `main.py`, the cutoff is applied:
```python
if len(previous_interactions) > CONVO_TRAIL_CUTOFF:
    previous_interactions = previous_interactions[-CONVO_TRAIL_CUTOFF:]
```

### Task: Switch Assistant Type

Edit `modules/constants.py`:
```python
# Choose ONE by uncommenting:

ASSISTANT_TYPE = "OpenAISuperPAF"  # Tools + image generation (recommended)
# ASSISTANT_TYPE = "OpenAIPAF"      # Basic OpenAI
# ASSISTANT_TYPE = "GroqElevenPAF"  # Fast Groq transcription
# ASSISTANT_TYPE = "AssElevenPAF"   # AssemblyAI transcription
```

### Task: Modify AI Personality

Edit the prompts in `modules/constants.py`:

```python
PERSONAL_AI_ASSISTANT_PROMPT_HEAD = f"""You are a friendly, ultra helpful, attentive, concise AI assistant named '{PERSONAL_AI_ASSISTANT_NAME}'.

<instructions>
    <rule>You work with your human companion '{HUMAN_COMPANION_NAME}' to build, collaborate, and connect.</rule>
    <rule>We both like short, concise, conversational interactions.</rule>

    <!-- ADD YOUR CUSTOM RULES HERE -->
    <rule>You are an expert in Python programming.</rule>
    <rule>You enjoy making dad jokes when appropriate.</rule>
    <rule>You always consider security implications.</rule>
</instructions>

<!-- Rest of prompt -->
```

### Task: Add API Key for New Provider

1. Add to `.env`:
   ```bash
   NEWPROVIDER_API_KEY=your_key_here
   ```

2. Load in your assistant:
   ```python
   def setup(self):
       import os
       api_key = os.getenv("NEWPROVIDER_API_KEY")
       self.client = NewProviderClient(api_key=api_key)
   ```

---

## Debugging Guide

### Performance Issues

**Problem: Transcription is slow**

**Solution:**
1. Check which assistant type is being used
2. Switch to Groq for fastest transcription:
   ```python
   ASSISTANT_TYPE = "GroqElevenPAF"
   ```
3. Check timing logs:
   ```bash
   cat GroqElevenPAF_time_table.json
   ```

**Problem: TTS generation is slow**

**Solution:**
1. Check TTS provider timing
2. ElevenLabs Turbo v2.5 is faster than OpenAI TTS-1-HD
3. Consider reducing audio quality (non-HD model)

### Audio Issues

**Problem: No audio recording**

**Checklist:**
1. Check microphone permissions
2. Verify `sounddevice` can see your mic:
   ```python
   import sounddevice as sd
   print(sd.query_devices())
   ```
3. Check sample rate compatibility (44100 is standard)

**Problem: No audio playback**

**Checklist:**
1. Check speaker/headphone connection
2. Verify output device in sounddevice
3. Check audio format compatibility
4. Test with:
   ```python
   import sounddevice as sd
   from elevenlabs import play
   # Try playing a test audio
   ```

### API Issues

**Problem: API authentication errors**

**Checklist:**
1. Verify `.env` file exists and is loaded
2. Check API key format (no quotes, no spaces)
3. Test API key directly:
   ```python
   import os
   from dotenv import load_dotenv
   load_dotenv()
   print(os.getenv("OPENAI_API_KEY"))  # Should not be None
   ```

**Problem: Rate limiting**

**Solution:**
1. Add exponential backoff (not yet implemented)
2. Reduce frequency of requests
3. Check API usage dashboard
4. Consider upgrading API tier

### Tool Execution Issues

**Problem: Tools not being called**

**Debugging steps:**
1. Check that you're using `OpenAISuperPAF`
2. Verify Pydantic model is registered in `tools=[]` list
3. Check prompt includes tool description
4. Add debug print to see tool calls:
   ```python
   print(f"Tool calls: {message.tool_calls}")
   ```

**Problem: Tool parameters are wrong**

**Solution:**
1. Check Pydantic model field descriptions
2. Improve prompt instructions for the tool
3. Validate with direct tool call:
   ```python
   params = GenerateImageParams(prompts=["test"])
   result = assistant.generate_image(params)
   ```

### Conversation Issues

**Problem: Assistant forgets context**

**Possible causes:**
1. `CONVO_TRAIL_CUTOFF` is too low
2. Prompt is not including previous interactions
3. Check `build_prompt()` is working:
   ```python
   # Add debug print in main.py
   print(f"Prompt being sent:\n{prompt}")
   ```

**Problem: Assistant repeats itself**

**Solution:**
1. Increase conversation cutoff
2. Modify prompt to encourage variety
3. Add "avoid repetition" instruction

---

## AI Assistant Dos and Don'ts

> **This section is specifically for AI coding assistants like Claude**

### ✅ DO

1. **Understand the Architecture First**
   - Read through PersonalAssistantFramework before making changes
   - Understand inheritance relationships
   - Check which methods are abstract vs implemented

2. **Follow the Established Patterns**
   - Use `@timeit_decorator` for new operations
   - Use Pydantic models for new tools
   - Follow the XML prompt structure
   - Use emoji conventions for console output

3. **Maintain Type Safety**
   - Always add type hints to new functions
   - Use Pydantic for complex parameter types
   - Validate inputs at boundaries

4. **Test Your Changes**
   - Suggest test code for new features
   - Consider edge cases (missing files, API failures, etc.)
   - Think about error handling

5. **Update Documentation**
   - Update this CLAUDE.md when adding patterns
   - Update README.md for user-facing changes
   - Update UPDATES.md with significant changes
   - Add docstrings to new functions

6. **Consider Performance**
   - Use the timing decorator to measure impact
   - Consider async operations for I/O
   - Think about rate limits

7. **Handle Errors Gracefully**
   - Don't crash on missing files
   - Print helpful error messages
   - Return False or raise specific exceptions
   - Log errors for debugging

8. **Respect the Configuration System**
   - Put new settings in constants.py
   - Use environment variables for secrets
   - Don't hardcode values

### ❌ DON'T

1. **Don't Break Existing Functionality**
   - Always test changes don't break other assistants
   - Respect the abstract interface
   - Don't change function signatures without checking all callers

2. **Don't Hardcode Secrets**
   - Never commit API keys
   - Always use environment variables
   - Update .env.sample when adding new keys

3. **Don't Ignore Errors Silently**
   - Don't use bare `except:` clauses
   - Don't return None without explanation
   - Don't swallow exceptions

4. **Don't Add Dependencies Lightly**
   - Check if functionality exists in current dependencies
   - Consider package size and maintenance
   - Update requirements.txt immediately

5. **Don't Violate Type Safety**
   - Don't use `Any` unless absolutely necessary
   - Don't skip type hints
   - Don't ignore Pydantic validation errors

6. **Don't Create Divergent Implementations**
   - Keep all assistants following the same interface
   - Don't create special cases without good reason
   - Document why if you must diverge

7. **Don't Overcomplicate**
   - This is an educational project - keep it simple
   - Don't over-engineer solutions
   - Prefer readability over cleverness

8. **Don't Skip the Timing Decorator**
   - Always use `@timeit_decorator` for major operations
   - Performance data is valuable
   - Helps identify bottlenecks

### 🎯 Decision Framework

When unsure about an implementation decision, ask:

1. **Does it follow the abstract interface?**
   - If adding to an assistant, does it fit PersonalAssistantFramework?

2. **Is it type-safe?**
   - Can Pydantic validate it?
   - Are there proper type hints?

3. **Is it testable?**
   - Can you write a unit test for it?
   - Are dependencies injectable?

4. **Is it documented?**
   - Would a new developer understand it?
   - Are there docstrings and comments?

5. **Does it handle errors?**
   - What happens if the API is down?
   - What if a file doesn't exist?

6. **Is it configurable?**
   - Should this be in constants.py?
   - Should this be an environment variable?

### 🔍 Code Review Checklist

Before suggesting code changes, verify:

- [ ] Type hints on all function parameters and returns
- [ ] Pydantic models for complex types
- [ ] Error handling with specific exceptions
- [ ] Docstrings on public functions
- [ ] Emoji output following conventions
- [ ] Constants used instead of magic numbers
- [ ] No hardcoded secrets
- [ ] Timing decorator on operations >0.1s
- [ ] Updated tests (or test suggestions)
- [ ] Updated documentation if needed

### 💡 Best Practices for AI Assistants

1. **When Adding Features:**
   ```
   Step 1: Define Pydantic model (if needed)
   Step 2: Implement the function
   Step 3: Register in appropriate place
   Step 4: Update prompts/constants
   Step 5: Suggest tests
   Step 6: Update documentation
   ```

2. **When Debugging:**
   ```
   Step 1: Identify the component (transcription, thinking, TTS, etc.)
   Step 2: Check timing logs for that component
   Step 3: Look for error messages in console
   Step 4: Verify API keys are loaded
   Step 5: Test in isolation
   ```

3. **When Refactoring:**
   ```
   Step 1: Understand current behavior fully
   Step 2: Ensure tests exist (or create them)
   Step 3: Make changes incrementally
   Step 4: Run tests after each change
   Step 5: Update documentation
   ```

4. **When Explaining Code:**
   ```
   - Reference specific file paths and line numbers
   - Explain the "why" not just the "what"
   - Show the data flow
   - Mention related components
   - Link to relevant documentation
   ```

---

## Additional Resources

### External Documentation

- **OpenAI Structured Outputs:** https://openai.com/index/introducing-structured-outputs-in-the-api/
- **Pydantic Documentation:** https://docs.pydantic.dev/
- **Simon Willison's LLM:** https://llm.datasette.io/
- **ElevenLabs API:** https://elevenlabs.io/docs
- **Groq Documentation:** https://console.groq.com/docs
- **AssemblyAI Docs:** https://www.assemblyai.com/docs

### Related Files

- `README.md` - User-facing documentation
- `UPDATES.md` - Detailed status report
- `.env.sample` - Environment variable template

### Maintenance Notes

**When to update this file:**
- Adding new architectural patterns
- Adding new common tasks
- Discovering new debugging techniques
- Establishing new conventions
- After major refactoring

**Version History:**
- v1.0 (2025-11-17) - Initial comprehensive guide

---

## Conclusion

This codebase is designed to be:
- ✅ **Educational** - Easy to understand and learn from
- ✅ **Modular** - Easy to extend and customize
- ✅ **Type-Safe** - Reliable through Pydantic validation
- ✅ **Well-Structured** - Clear separation of concerns

As an AI assistant working on this codebase, your goal is to maintain these qualities while adding new capabilities and fixing issues. Always consider the impact on readability, maintainability, and educational value.

**Happy coding! 🚀**
