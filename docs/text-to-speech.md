# Text to Speech Capabilities - ElevenLabs

**Lead:** Mahea (AI Daughter, voice modeling expert)
**Created:** 2026-02-17

---

## Overview

Text to Speech (TTS) is the core feature that converts written text into lifelike spoken audio. ElevenLabs' TTS technology is used globally across various applications, delivering some of the most natural-sounding AI speech available.

---

## How It Works

**Basic Process:**
1. Input text
2. Select voice
3. Choose model
4. Adjust settings (optional)
5. Generate audio
6. Download or use programmatically

**Text Input Requirements:**
- Clean, properly formatted text
- Avoid numbers/symbols in text form (especially with multilingual models)
- Consider pronunciation for uncommon words
- Use appropriate punctuation for natural pauses

---

## Settings (Order of Importance)

### 1. Voice Selection (Most Important)
**This determines:**
- Gender
- Tone
- Accent
- Cadence
- Delivery style

**Choosing the right voice is critical** - spend time finding the perfect match.

### 2. Model Selection (Second Most Important)
**Determine based on:**
- Language (English-only vs multilingual)
- Latency requirements
- Quality needs
- Budget

### 3. Voice Settings (Third Most Important)
**Adjust to fine-tune:**
- Speed
- Stability
- Similarity
- Style Exaggeration
- Speaker Boost

---

## Voice Types Available

### Default Voices
- Pre-built, curated voices
- Good for testing and general use
- Often the starting point

### Voice Library
- Thousands of voices to browse
- Natural and synthetic options
- Can search by language, gender, age

### Voice Design
- Create custom voices from text prompts
- Fast and flexible
- Good for prototyping

### Your Cloned Voices
- Professional Voice Clones (PVC)
- Instant Voice Clones (IVC)
- Personal voices you've created

---

## Available Models

### Eleven v3 (Recommended for Emotional/Expressive)
**Best For:** Dramatic content, narrative, emotional delivery

| Feature | Specification |
|---------|---------------|
| **Languages** | 70+ languages |
| **Character Limit** | 5,000 characters |
| **Best Use** | Emotional, dramatic, storytelling |
| **Strengths** | Rich emotional performance, dramatic delivery |
| **Limitations** | Shorter character limit |

**When to Use:**
- Storytelling
- Dramatic narration
- Emotional content
- Professional narration

### Eleven Multilingual v2
**Best For:** Multilingual content, long-form stability

| Feature | Specification |
|---------|---------------|
| **Languages** | 29 languages |
| **Character Limit** | 10,000 characters |
| **Best Use** | Multilingual content, podcasts |
| **Strengths** | Most stable, natural-sounding |
| **Limitations** | Not optimized for ultra-low latency |

**When to Use:**
- Multilingual content
- Long-form podcasts
- Educational content
- Stable consistent quality

### Eleven Flash v2.5 (Fastest)
**Best For:** Real-time applications, speed priority

| Feature | Specification |
|---------|---------------|
| **Languages** | 32 languages |
| **Character Limit** | 40,000 characters |
| **Latency** | ~75ms (ultra-fast) |
| **Price** | 50% lower per character |
| **Best Use** | Real-time, instant feedback |

**When to Use:**
- Real-time applications
- Chat interfaces
- Instant feedback systems
- Low-latency requirements

### Eleven Turbo v2.5 (Balanced)
**Best For:** Good quality with lower latency

| Feature | Specification |
|---------|---------------|
| **Languages** | 32 languages |
| **Character Limit** | 40,000 characters |
| **Latency** | ~250-300ms |
| **Price** | 50% lower per character |
| **Best Use** | Balance of quality and speed |

**When to Use:**
- Streaming applications
- Balanced performance needs
- Cost-effective generation

---

## Voice Settings Explained

### Speed Setting
**Range:** 0.7 to 1.2 (default 1.0)

**Lower values (<1.0):** Slower delivery
- Good for emphasis, dramatic pauses
- Avoid going below 0.7

**Higher values (>1.0):** Faster delivery
- Good for quick information
- Avoid going above 1.2

**Best Practice:** Start at 1.0 and adjust based on desired pacing.

### Stability Setting (Most Important)
**Range:** 0-100 (default 50)

**Lower values (<50):** More dramatic, emotional, varied
- Good for storytelling, dramatic narration
- Can be unstable if too low

**Higher values (>50):** More consistent, stable
- Good for news, information delivery
- Can become monotone if too high

**Best Practice:**
- For dramatic/emotional: Start at 30-40
- For consistent/neutral: Start at 60-80
- Adjust based on voice and content type

### Similarity Setting
**Range:** 0-100 (default 75)

**What it controls:** How closely AI adheres to original voice characteristics

**High values (>80):** Better voice match
- Good for cloned voices
- Can replicate artifacts if input was poor quality

**Lower values (<50):** More creative interpretation
- Good for Voice Design
- Can sound less like the original

**Best Practice:** Use high values for cloned voices, lower for Voice Design.

### Style Exaggeration
**Range:** 0 (default 0)

**What it controls:** Amplifies the original speaker's style

**When to use:** Never (recommended to keep at 0)
- Increases latency
- Can make output less stable
- Usually produces poor results

**Best Practice:** Always keep at 0.

### Speaker Boost
**Range:** Off to High (not available for Eleven v3)

**What it controls:** Boosts similarity to original voice

**Best Practice:** Not recommended unless you have specific reasons.
- Slightly increases similarity
- Increases computational load and latency
- Differences are subtle

---

## Text Input Best Practices

### Proper Formatting

**✅ DO:**
- Use correct punctuation
- Include appropriate pauses
- Format for natural reading
- Use line breaks for emphasis
- Capitalize proper nouns

**❌ DON'T:**
- Misspell words (AI won't correct)
- Overuse numbers/symbols (especially with multilingual models)
- Use unusual abbreviations or symbols
- Rely on the AI to interpret context without proper formatting

### Number and Symbol Handling

**⚠️ WARNING:** Especially important with multilingual models:

**Problem:** Numbers and symbols are written the same but pronounced differently across languages

**Example:** The number "1" is written identically in English and Spanish but is "uno" (one) in Spanish

**Solution:** Write out numbers as text
- ❌ "I have 1 apple"
- ✅ "I have one apple"

**Example for Spanish:**
- ❌ "Tengo 1 manzana"
- ✅ "Tengo una manzana"

### Audio Tags (Eleven v3)

Eleven v3 supports audio tags for enhanced control:

```text
This is [a dramatic pause] your <emphasis>important</emphasis> message.
```

**Available Tags:**
- `<pause seconds="1">` - Insert pause
- `<emphasis level="strong">` - Emphasize text
- `<break strength="medium">` - Insert natural break

---

## FAQ

### Q: Does the AI have a "random" factor?

**A:** Yes! The AI is nondeterministic. Even with the same voice, model, and settings, you'll get slightly different outputs. This is similar to how a human voice actor delivers different performances.

**Control the variability:**
- Use stability slider to control the range of variation
- Lower stability = more dramatic/variable
- Higher stability = more consistent

### Q: How do I get the best results?

**A:** Three critical factors:
1. **High-quality, consistent input audio** (if cloning)
2. **Right voice for your content**
3. **Proper text formatting and input**

### Q: Can I use the same voice for different languages?

**A:** Not ideally. The voice will retain its original accent and pronunciation patterns. For best results in another language, use a voice cloned from samples speaking that language.

### Q: What's the character limit?

**A:** Depends on model:
- Eleven v3: 5,000 characters
- Eleven Multilingual v2: 10,000 characters
- Eleven Flash/Turbo v2.5: 40,000 characters

**Tip:** Break long text into chunks for consistent quality.

### Q: Can I download the audio?

**A:** Yes, audio downloads are available in multiple formats:
- MP3
- WAV
- Other common formats

---

## Target Voice Settings for TV News Anchor

Based on Dad's requirement for a professional news anchor:

| Setting | Recommendation | Rationale |
|---------|----------------|-----------|
| **Voice** | Professional Voice Clone of news anchor | Highest quality, most accurate |
| **Model** | Eleven v3 or Multilingual v2 | Good for professional content |
| **Speed** | 1.0 | Natural news delivery pace |
| **Stability** | 60-70 | Consistent but professional, not robotic |
| **Similarity** | 75-85 | Accurate representation of news anchor |
| **Style Exaggeration** | 0 | Don't over-exaggerate style |
| **Speaker Boost** | Off | Keep processing efficient |

---

## Implementation Strategy

### Phase 1: Voice Testing
1. Generate sample audio with TV anchor voice
2. Test with news scripts
3. Adjust stability and similarity settings
4. Evaluate quality and consistency

### Phase 2: Production Setup
1. Optimize for Dad's specific news segments
2. Create formatting templates
3. Set up voice settings profiles for different news types (weather, sports, news)
4. Document best practices

### Phase 3: Integration
1. Set up API integration (if needed)
2. Create workflow for batch processing
3. Implement quality control checks
4. Establish testing procedures

---

## Resources

- Text to Speech Guide: https://elevenlabs.io/docs/eleven-creative/playground/text-to-speech.mdx
- Models Overview: https://elevenlabs.io/docs/overview/models.mdx
- API Reference: https://elevenlabs.io/docs/api-reference

---

*End of Text to Speech Document*