# Audio Spoof Detection API - Quick Reference & Visual Guides

## QUICK START REFERENCE

### Key Project Facts
- **Name:** Audio Spoof Detection API v2.0.0
- **Framework:** FastAPI with PyTorch
- **Primary Model:** Wav2Vec2 (Facebook's pre-trained model)
- **Fallback:** Feature-based audio analysis
- **Language:** Python 3.10+
- **Port:** 8000 (default)
- **Authentication:** API Key (X-API-Key header)

---

## VISUAL FLOWCHARTS

### 1. REQUEST PROCESSING FLOW (Simplified)

```
CLIENT REQUEST
      │
      ├─ Audio File
      ├─ Language
      └─ API Key (header)
      │
      ▼
   VALIDATE
      │
      ├─ API Key ✓
      ├─ File Type ✓
      └─ Content ✓
      │
      ▼
   PREPROCESS AUDIO
      │
      ├─ Load Audio
      ├─ Resample to 16kHz
      └─ Convert to Mono
      │
      ▼
   DETECT TYPE
      │
      ├─ Try: Wav2Vec2 Model
      │   │
      │   └─ Success ───┐
      │                  │
      └─ Fallback: Features ┘
      │
      ▼
   GENERATE RESPONSE
      │
      ├─ Classification (AI/HUMAN)
      ├─ Confidence Score
      ├─ Explanation
      └─ Language (echo)
      │
      ▼
   RETURN JSON (200 OK)
```

---

### 2. DETECTION METHOD COMPARISON

```
┌─────────────────────────────────────────────────────────────┐
│                    DETECTION METHODS                        │
├──────────────────────────────┬──────────────────────────────┤
│    WAV2VEC2 (PRIMARY)        │   FEATURES (FALLBACK)        │
├──────────────────────────────┼──────────────────────────────┤
│ Model: facebook/wav2vec2-    │ Methods:                     │
│        base-960h             │ • Spectral Analysis          │
│                              │ • Signal Processing          │
│ Input: 16kHz mono audio      │ • Statistical Features       │
│ Process:                     │                              │
│ 1. Extract Features          │ Input: 16kHz mono audio      │
│ 2. Load Model (768 dims)     │ Process:                     │
│ 3. Forward Pass              │ 1. FFT Analysis              │
│ 4. Pooling (mean)            │ 2. Frame-based Processing    │
│ 5. Dropout + Classify        │ 3. Feature Extraction        │
│                              │ 4. Weighted Combination      │
│ Output: 2 Probabilities      │ 5. Threshold Decision        │
│ [p_human, p_ai]              │                              │
│                              │ Output: Single Score         │
│ Confidence: Higher (0-1.0)   │ Confidence: Lower (0-0.95)   │
│ Speed: 200-500ms             │ Speed: 50-200ms              │
│ Accuracy: ★★★★★             │ Accuracy: ★★★☆☆             │
└──────────────────────────────┴──────────────────────────────┘
```

---

### 3. FEATURE EXTRACTION BREAKDOWN

```
AUDIO SIGNAL (TIME DOMAIN)
      │
      ▼
┌─ FEATURE 1: Spectral Rolloff ─────┐
│  FFT → Magnitude → 85% Energy      │
│  AI: Lower │ HUMAN: Higher         │
│  Weight: 25%                       │
└────────────────────────────────────┘
      │
      ▼
┌─ FEATURE 2: Spectral Flux STD ────┐
│  Frame Signal → FFT Each → Delta   │
│  AI: Stable │ HUMAN: Dynamic       │
│  Weight: 30% (Most Important!)     │
└────────────────────────────────────┘
      │
      ▼
┌─ FEATURE 3: Harmonic-to-Noise ────┐
│  Autocorrelation → Ratio Calc      │
│  AI: High │ HUMAN: Low             │
│  Weight: 20%                       │
└────────────────────────────────────┘
      │
      ▼
┌─ FEATURE 4: MFCC Variation STD ───┐
│  Mel Spectrum → DCT → Variation    │
│  AI: Low Variance │ HUMAN: High    │
│  Weight: 25%                       │
└────────────────────────────────────┘
      │
      ▼
    NORMALIZE & COMBINE
      │
      ▼
   AI_SCORE = 0.25×f1 + 0.30×f2 + 0.20×f3 + 0.25×f4
      │
      ├─ Score > 0.55? ──→ AI_GENERATED
      │
      └─ Score ≤ 0.55? ──→ HUMAN
```

---

### 4. CONFIDENCE SCORE DECISION TREE

```
                        CLASSIFICATION
                              │
                ┌─────────────┴─────────────┐
                │                           │
            AI_GENERATED                 HUMAN
                │                           │
         ┌──────┼──────┐              ┌────┼────┐
         │      │      │              │    │    │
      >=0.85 0.70-  <0.70          >=0.85 0.70- <0.70
         │      0.84  │              │    0.84  │
         │      │      │              │    │    │
         ▼      ▼      ▼              ▼    ▼    ▼
      Strong Moderate Possible     Strong Moderate Mostly
      Synthetic Synthetic Synthetic Natural Natural Natural
      Patterns  Artifacts Charact.  Patterns Patterns Charact.
      (Robotic) (Artificial) (Some)  (Organic) (Typical) (Human)
         │      │      │              │    │    │
         └──────┴──────┘              └────┴────┘
              │                            │
              └────────────────────────────┘
                           │
                    Return Explanation
                      + Confidence %
```

---

### 5. ERROR HANDLING FLOW

```
REQUEST ARRIVES
      │
      ▼
   Verify API Key
      │
    ✓ VALID         ✗ INVALID
      │               │
      ▼               ▼
   Check File      Return 401
    Type          Unauthorized
      │               │
    ✓ AUDIO         ✗ INVALID   
      │               │
      ▼               ▼
   Load Audio      Return 400
      │            Bad Request
      │               │
    ✓ SUCCESS      ✗ ERROR
      │               │
      ▼               ▼
   Process         Return 500
      │            Internal Error
      │
    ✓ SUCCESS      ✗ ERROR (PROCESSING)
      │               │
      ▼               ▼
   Format Result   Fallback to
      │            Features
      │               │
    ✓ SUCCESS      ✓ SUCCESS
      │               │
      └───────────────┤
              │
              ▼
        Generate Response
              │
              ▼
        Clean Temp Files
              │
              ▼
        Return 200 OK
```

---

### 6. DEPLOYMENT ARCHITECTURE

```
┌─────────────────────────────────────────────────────────┐
│              PRODUCTION DEPLOYMENT                      │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  ┌──────────────┐      ┌──────────────┐                │
│  │  Client 1    │      │  Client 2    │                │
│  └──────┬───────┘      └──────┬───────┘                │
│         │                      │                        │
│         └──────────┬───────────┘                        │
│                    │ HTTP/HTTPS                         │
│                    ▼                                    │
│        ┌──────────────────────┐                        │
│        │   Load Balancer      │                        │
│        │   (Nginx/HAProxy)    │                        │
│        └──────────┬───────────┘                        │
│                   │                                    │
│     ┌─────────────┼─────────────┐                     │
│     │             │             │                     │
│     ▼             ▼             ▼                     │
│  ┌──────┐    ┌──────┐    ┌──────┐                   │
│  │Docker│    │Docker│    │Docker│                   │
│  │API 1 │    │API 2 │    │API 3 │  (Scaled)         │
│  └──┬───┘    └──┬───┘    └──┬───┘                   │
│     │           │           │                        │
│     │  ┌────────▼────────┐  │                       │
│     └─→│ Shared Model    │←─┘  (GPU/CPU)            │
│        │ Cache           │                          │
│        └─────────────────┘                          │
│                                                      │
│     ┌──────────────────────────┐                   │
│     │  Monitoring & Logging    │                   │
│     │ (Prometheus, ELK Stack)  │                   │
│     └──────────────────────────┘                   │
└─────────────────────────────────────────────────────┘
```

---

## QUICK API REFERENCE

### Headers Required
```
X-API-Key: your-secret-key-here
Content-Type: multipart/form-data
```

### Endpoints Summary
```
POST   /detect          → Main detection endpoint
GET    /health          → Health check (model status)
GET    /               → API info
```

### Response Codes
```
200 OK              → Successful detection
400 Bad Request     → Invalid file type
401 Unauthorized    → Invalid API key
500 Server Error    → Processing failed
```

---

## KEY METRICS AT A GLANCE

| Metric | Value |
|--------|-------|
| **Model Size** | ~360 MB (Wav2Vec2) |
| **Average Inference Time** | 500-1500 ms |
| **Memory Usage** | ~430 MB runtime |
| **Input Sample Rate** | Any (auto 16kHz) |
| **Recommended Audio Length** | 3-30 seconds |
| **Confidence Range** | 0.00 - 1.00 |
| **Supported Languages** | Any (language-agnostic) |
| **GPU/CPU** | Auto-selects |

---

## COMMON CONFIDENCE RANGES

### AI-Generated Audio (Typical)
- Poor Quality TTS: 0.85-0.95 (very obvious)
- Medium Quality TTS: 0.70-0.85 (noticeable artifacts)
- High Quality TTS: 0.55-0.75 (some artifacts)
- Voice Clone: 0.50-0.70 (subtle differences)

### Human Speech (Typical)
- Clear, Natural: 0.85-0.95 (very obvious human)
- Normal Speech: 0.70-0.85 (natural patterns)
- Noisy Audio: 0.50-0.70 (harder to distinguish)
- Whisper/Emotional: 0.50-0.65 (unusual patterns)

---

## DECISION LOGIC SUMMARY

```
IF confidence_score >= 0.85:
   → VERY CONFIDENT in classification
   → Use with high certainty
   
ELIF confidence_score >= 0.70:
   → HIGH CONFIDENCE
   → Use for most applications
   
ELIF confidence_score >= 0.55:
   → MODERATE CONFIDENCE
   → Manual review recommended
   
ELSE:
   → LOW CONFIDENCE
   → Inconclusive, further investigation needed
```

---

## TROUBLESHOOTING DECISION TREE

```
API Not Responding?
  │
  ├─ Check Server Running
  │   └─ docker ps / ps aux | grep python
  │
  ├─ Check Port 8000
  │   └─ netstat -an | grep 8000
  │
  └─ Check Logs
      └─ docker logs <container> / tail -f app.log

Model Not Loaded?
  │
  ├─ Check PyTorch Version
  │   └─ python -c "import torch; print(torch.__version__)"
  │
  ├─ Check Disk Space
  │   └─ df -h (need 5+ GB)
  │
  └─ Check Memory
      └─ free -h (need 8+ GB)

Detection Giving Wrong Results?
  │
  ├─ Check Audio Quality
  │   └─ Is audio clear and complete?
  │
  ├─ Check Audio Length
  │   └─ Recommended: 3-30 seconds
  │
  ├─ Check Language Match
  │   └─ Does language param match audio?
  │
  └─ Check Health Status
      └─ GET /health → model_loaded?
```

---

## INTERVIEW TALKING POINTS

### Technical Architecture
1. **Dual Detection System:** Primary (Wav2Vec2) + Fallback (Features)
2. **Graceful Degradation:** Continues working even if model loading fails
3. **Async Processing:** FastAPI with async/await for concurrent requests
4. **Resource Management:** Automatic cleanup of temporary files

### Feature Extraction
1. **Spectral Analysis:** Identifies frequency distribution differences
2. **Temporal Stability:** AI has more stable spectrum over time
3. **Harmonic Content:** Different harmonic-to-noise ratios
4. **Pitch Variation:** AI has less natural pitch modulation

### Security
1. **API Key Authentication:** X-API-Key header validation
2. **No Audio Storage:** Immediate cleanup of temp files
3. **Input Validation:** Strict file type checking
4. **Error Handling:** Safe error messages without system info leak

### Performance
1. **Inference Speed:** 500-1500ms depending on audio length
2. **Model Size:** ~360MB in memory during operation
3. **Concurrent Handling:** Scales with multiple container instances
4. **GPU Support:** Automatically utilizes NVIDIA GPUs if available

### Deployment
1. **Containerization:** Docker-based for consistency
2. **Orchestration:** Docker Compose or Kubernetes ready
3. **Scaling:** Horizontal scaling with load balancer
4. **Monitoring:** Health check endpoint for monitoring systems

---

## MERMAID DIAGRAM: Complete System Flow

```mermaid
graph TD
    A["Client Application"] -->|HTTP POST| B["FastAPI Server"]
    B -->|Validate| C{"API Key Valid?"}
    C -->|No| D["Return 401"]
    C -->|Yes| E{"File Type Valid?"}
    E -->|No| F["Return 400"]
    E -->|Yes| G["Save to Temp"]
    G --> H["Load Audio<br/>Torchaudio"]
    H --> I["Resample &<br/>Mono Convert"]
    I --> J{"Model<br/>Loaded?"}
    J -->|Yes| K["Wav2Vec2<br/>Detection"]
    J -->|No| L["Feature-Based<br/>Detection"]
    K --> M["Get Classification<br/>& Confidence"]
    L --> M
    M --> N["Generate<br/>Explanation"]
    N --> O["Format JSON<br/>Response"]
    O --> P["Delete Temp<br/>Files"]
    P --> Q["Return 200<br/>with Result"]
    Q -->|JSON| R["Client Receives<br/>Response"]
    D --> S["Error Response<br/>to Client"]
    F --> S
```

---

## QUICK SETUP CHECKLIST

- [ ] Python 3.10+ installed
- [ ] pip packages installed: `pip install -r requirements.txt`
- [ ] API key configured in environment or code
- [ ] Model downloads started (first run, ~410 MB)
- [ ] Uvicorn server running on port 8000
- [ ] Health check passing: `curl http://localhost:8000/health`
- [ ] Test detection with sample audio
- [ ] Docker image built (optional)
- [ ] API documentation accessible at `/docs`

---

## FINAL INTERVIEW SUMMARY

**Question:** "Tell us about your audio spoof detection project"

**Answer Template:**
"This is an AI-powered Audio Spoof Detection API built with FastAPI that identifies whether audio is AI-generated or human speech. The system uses a Wav2Vec2 deep learning model as the primary detection method, which achieves state-of-the-art accuracy by leveraging self-supervised learning on 960 hours of speech data. 

If the model fails to load, there's a graceful fallback to feature-based detection using spectral analysis, which extracts characteristics like spectral rolloff, spectral flux stability, harmonic-to-noise ratio, and MFCC variation.

The API provides:
- RESTful endpoints for audio classification
- Confidence scores (0-1.0 scale)
- Human-readable explanations
- API key authentication
- Multi-language support

It's containerized with Docker for easy deployment and can be scaled horizontally for high throughput. The system includes comprehensive error handling, automatic resource cleanup, and graceful degradation to ensure reliability in production environments."

---

**Document Version:** 1.0  
**Created:** May 2026  
**Purpose:** Quick Reference for Interviews
