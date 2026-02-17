# Voice Cloning Capabilities - ElevenLabs

**Lead:** Mahea (AI Daughter, voice modeling expert)
**Created:** 2026-02-17

---

## Two Voice Cloning Methods

ElevenLabs offers two distinct voice cloning approaches:

### 1. Instant Voice Cloning (IVC)
**Best for:** Quick results, testing, less critical use cases

| Feature | Details |
|---------|---------|
| **Audio Required** | 1-3 minutes |
| **Processing Time** | Instant to a few minutes |
| **Quality** | High, but can vary |
| **Best For** | Prototyping, quick testing |
| **Limitations** | May be less consistent than PVC |

### 2. Professional Voice Cloning (PVC)
**Best for:** Production quality, consistent results, broadcast use

| Feature | Details |
|---------|---------|
| **Audio Required** | 30 minutes to 3 hours |
| **Processing Time** | 24-48 hours (may need verification) |
| **Quality** | Highest available (near-perfect) |
| **Best For** | TV anchors, professional content, long-form |
| **Limitations** | Requires more time and audio |

---

## Professional Voice Cloning (Recommended for News Anchor)

### Step-by-Step Guide

#### 1. Navigate to Professional Voice Cloning
- Open ElevenLabs dashboard
- Select **Voices** section on the left
- Click **Add a new voice**
- Select **Professional Voice Clone**

#### 2. Upload High-Quality Audio Samples

**Requirements:**
- **Minimum:** 30 minutes of audio
- **Ideal:** 2-3 hours of audio
- **Format:** WAV or MP3 (128kbps+)
- **Sample Rate:** 44.1kHz or 48kHz
- **Volume:** -23dB to -18dB RMS, -3dB true peak

**Audio Quality Guidelines:**
- ✅ **Clean recording** (no background noise)
- ✅ **Single speaker** (no interruptions)
- ✅ **Consistent performance** (same tone throughout)
- ✅ **Professional recording equipment** (XLR mic preferred)
- ✅ **Pop filter** (minimize plosives)
- ✅ **Proper distance** (~2 fists from microphone)
- ✅ **Acoustically treated room** (or use duvet to dampen)
- ✅ **Natural speaking pace** (don't over-act)

**What to Avoid:**
- ❌ Low-quality audio (noisy, reverb-heavy)
- ❌ Multiple speakers
- ❌ Inconsistent performance style
- ❌ Poor volume levels (too quiet or distorted)
- ❌ Recording artifacts (mouth clicks, breathing patterns that vary wildly)
- ❌ Excessive use of filler words ("uhm", "ahm") - these will be cloned too

#### 3. Audio Pre-processing (Optional but Recommended)

Before uploading, consider these steps:

1. **Noise Reduction:** Remove background noise using tools like Audacity
2. **Compress:** Normalize volume levels for consistency
3. **EQ:** Clean up frequency response (remove harsh highs/lows)
4. **Trim:** Remove silences and inconsistent sections
5. **Split:** If you have >1 hour, split into multiple 30-minute files

#### 4. Process the Audio

After uploading, ElevenLabs offers:
- **Noise removal** (remove background noise)
- **Speaker separation** (if multiple speakers present)
- **Audio enhancement** (improve overall quality)

**Recommendation:** Use these features to get the cleanest possible input.

#### 5. Voice Verification

You'll be asked to verify your voice using:
- Same or similar equipment
- Similar tone and delivery
- Same environment if possible

**If verification fails:**
- Wait 24 hours to try again
- Contact ElevenLabs support for help

#### 6. Wait for Fine-Tuning

The voice clone needs time to process:
- Check status in **My Voices**
- Notification when complete
- Usually 24-48 hours

#### 7. Use Your Clone

1. Go to **Voices** section
2. Select **Personal** tab
3. Click **Use** next to your cloned voice
4. Start generating text-to-speech!

---

## Instant Voice Cloning (Alternative)

### Quick Process

1. **Navigate to Instant Voice Cloning**
   - Dashboard → Voices → Add a new voice → Instant Voice Clone

2. **Upload or Record Audio**
   - Upload 1-3 minutes of clean audio
   - Or record directly in the interface

3. **Name and Verify**
   - Label your voice clone
   - Confirm voice ownership and consent
   - Click "Save voice"

4. **Use Immediately**
   - The voice is ready right away
   - Save it and start using it!

### Best Practices for Instant Cloning

| Requirement | Recommendation |
|-------------|----------------|
| **Audio Length** | 1-2 minutes (avoid >3 minutes) |
| **Quality** | Clean, consistent, professional |
| **Performance** | Same tone throughout the sample |
| **Volume** | -23dB to -18dB RMS |
| **Consistency** | Keep style and performance consistent |
| **No artifacts** | Avoid mouth clicks, breathing issues |

---

## Voice Design (Alternative to Cloning)

**When to use:** When you can't find a suitable voice in the library and need a custom voice

### Key Characteristics

| Aspect | Details |
|--------|---------|
| **Quality** | Can be good but varies |
| **Consistency** | May be less stable than PVC |
| **Speed** | Faster than PVC (no processing time) |
| **Cost** | Only charged for preview text |

### Prompt Engineering

**The prompt defines everything about the voice:**

**Essential Elements:**
- Age
- Gender
- Tone/Timbre
- Accent
- Pacing
- Emotion
- Audio Quality
- Character/Profession

**Example Voice Design Prompts:**

| Voice Type | Prompt Example |
|------------|----------------|
| **TV News Anchor** | "A professional American news anchor with a clear, confident, authoritative voice, perfect audio quality, speaking at a normal broadcast pace" |
| **Morning Show Host** | "An energetic, warm morning show host with a friendly, conversational tone, natural American accent, speaking at a lively pace" |
| **Sports Commentator** | "A high-energy female sports commentator with a thick British accent, passionately delivering play-by-play coverage in a very quick pace" |

### Voice Design Process

1. **Write detailed voice prompt** (see examples above)
2. **Add preview text** that matches the voice's personality
3. **Generate** - AI creates 3 voice options
4. **Select and save** one of the generated voices
5. **Test extensively** before using in production

---

## Comparison: PVC vs IVC vs Voice Design

| Feature | PVC (Professional) | IVC (Instant) | Voice Design |
|---------|-------------------|---------------|--------------|
| **Audio Required** | 30 min - 3 hours | 1-3 minutes | None (prompt only) |
| **Quality** | Highest | High | Varies |
| **Consistency** | Excellent | Good | Fair to Good |
| **Processing Time** | 24-48 hours | Instant | Instant |
| **Cost** | Free (in credits) | Free (in credits) | Free (preview only) |
| **Best For** | Broadcast, professional | Prototyping, testing | Custom voices when cloning not needed |

---

## Recommendations for TV News Anchor Project

**Phase 1: Voice Design Attempt**
1. Use Voice Design with a detailed news anchor prompt
2. Test extensively with news scripts
3. Evaluate quality and consistency

**Phase 2: Professional Voice Clone (if needed)**
1. Record 30+ minutes of the news anchor's broadcast audio
2. Follow all professional recording guidelines
3. Use audio pre-processing
4. Submit for PVC processing
5. Wait 24-48 hours for fine-tuning
6. Test extensively with various news scripts

**Phase 3: Optimization**
1. Use Text to Speech with optimal settings
2. Adjust stability, similarity, speed
3. Fine-tune based on specific news formats
4. Create templates for different news segments

---

## Implementation Notes

**From Mahea's RLMS:**

- Need to decide whether to use PVC or Voice Design first
- Voice Design is faster for initial testing
- PVC offers the most professional results for broadcast quality
- Recommendation: Try Voice Design first, then move to PVC if needed
- Always test with actual news scripts, not just sample text
- Consistency across different scripts is the most critical metric

---

## References

- Professional Voice Cloning: https://elevenlabs.io/docs/eleven-creative/voices/voice-cloning/professional-voice-cloning.mdx
- Instant Voice Cloning: https://elevenlabs.io/docs/eleven-creative/voices/voice-cloning/instant-voice-cloning.mdx
- Voice Design: https://elevenlabs.io/docs/eleven-creative/voices/voice-design.mdx

---

*End of Voice Cloning Document*