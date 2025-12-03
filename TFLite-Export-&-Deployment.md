### Step 4: Deploy TFLite Model

**Model Location:**
```
app/src/main/assets/stair_yolo_best_float32.tflite
```

**Verify Model Exists:**
```bash
ls -lh app/src/main/assets/
# Should show:
# stair_yolo_best_float32.tflite (12MB)
```

**If Model Missing:**
1. Download from: [Training outputs from Colab]
2. Place in `app/src/main/assets/`
3. Sync project again

---