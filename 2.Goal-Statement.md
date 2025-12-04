## Problem Definition

### The Challenge
Stair navigation presents a significant hazard for individuals with visual impairments. Traditional assistive technologies (white canes, guide dogs) provide tactile feedback only upon contact with obstacles, offering no advance warning for stairs. This results in:

- **Increased fall risk** at stair transitions
- **Reduced mobility independence**
- **Limited spatial awareness** in unfamiliar environments
- **Anxiety and hesitation** when approaching potential stair locations

### Who This Helps

**Primary Users:**
- Individuals with complete or partial vision loss
- People with degenerative eye conditions (macular degeneration, glaucoma)
- Elderly users with declining vision and balance
- Individuals navigating unfamiliar environments

**Secondary Benefits:**
- Caregivers and mobility trainers
- Accessibility researchers
- Smart building navigation systems

### Why Stair Detection Matters

**Safety Statistics:**
- 1 million+ stair-related injuries annually (US data)
- 12,000+ deaths from stair falls per year
- Visually impaired individuals have 3x higher fall risk
- 60% of severe mobility injuries occur at stair transitions

**Current Limitations of Existing Solutions:**
1. **White Canes**: Only detect stairs upon contact (reactive, not proactive)
2. **Guide Dogs**: Expensive ($40,000+), require extensive training
3. **Wearable Sensors**: Often bulky, uncomfortable, limited accuracy
4. **Building Modifications**: Not universally available, costly infrastructure

**StairVision Advantage:**
- **Proactive Detection**: 1-5 meter advance warning
- **Affordable**: Smartphone-based, no additional hardware
- **Portable**: Works anywhere, anytime
- **Intelligent**: Contextual guidance beyond simple alerts

### Input Constraints

**Camera Input Requirements:**
- **Resolution**: 640×640 pixels (processed)
- **Frame Rate**: 3-5 FPS minimum for real-time response
- **Lighting**: Works in indoor (>100 lux) and outdoor conditions
- **Angle**: Rear camera held at waist level, angled ~30° downward
- **Distance**: Effective detection range 0.5-5 meters
- **Occlusion Tolerance**: Handles partial stair visibility

**Environmental Constraints:**
- Clear line of sight to stairs (not behind walls/doors)
- Minimum stair width: 60cm (standard building code)
- Step height variation: 10-25cm (typical stair dimensions)

**User Constraints:**
- Requires Android 8.0+ (API 26)
- Camera permission granted
- Internet connection for Gemini AI (optional, falls back to TTS)
- Basic smartphone handling ability

### Output Format

#### 1. Visual Feedback
- **Hazard Banner**: Red "HAZARD DETECTED" warning at top
- **Stair Type Icon**: ⬆️ (ascending), ⬇️ (descending), ↔️ (side view)
- **Distance Display**: "2m away" with confidence percentage
- **Step Count**: "10-15 steps" estimation
- **Handrail Guidance**: "⬅️ HANDRAIL ON RIGHT - Use right arm for support"
- **Bounding Boxes**: Green rectangles around detected stairs
- **FPS Counter**: Real-time performance indicator

#### 2. Audio Feedback

**Basic TTS (0-8 seconds):**
- "Ascending stairs detected. Distance 2 meters."

**Gemini AI (8+ seconds):**
- "I see a well-maintained ascending staircase with approximately 10 to 15 steps. There's a handrail visible on the right side. The lighting appears good. I recommend approaching slowly and using the right handrail for support."

#### 3. Haptic Feedback
- **Very Close (<1m)**: Rapid vibration burst (200ms every 1 sec)
- **Close (1-2m)**: Medium pulse (150ms every 2 sec)
- **Medium (2-4m)**: Gentle pulse (100ms every 3 sec)
- **Far (>4m)**: No vibration

#### 4. Data Outputs
- **Detection Log**: Timestamp, type, confidence, distance
- **Performance Metrics**: FPS, detection count, model accuracy
- **Gemini Analysis Log**: AI-generated scene descriptions

### Success Criteria

1. **Detection Accuracy**: >90% precision on real-world stairs
2. **Real-time Performance**: 3-5 FPS on mobile device
3. **Distance Accuracy**: ±0.5m error within 3m range
4. **Audio Latency**: <8 seconds for Gemini guidance
5. **False Positive Rate**: <5% in non-stair environments
6. **User Satisfaction**: Positive feedback from accessibility testing

---