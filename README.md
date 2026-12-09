# Football Auto Shoot AI

Game ke liye floating AI jo **football icons detect** karke **khali jagah pe shoot** karta hai.

## Rule (exactly jaise tumne kaha)
- Jahan football icon **dikhe** → wahan shoot **MAT** karo
- Jahan football icon **na dikhe** → wahan **SHOOT** karo

Balls idhar-udhar move hoti hain, isliye real-time detection se empty spots dhundhta hai.

---

## Project Structure

```
FootballAutoShoot/
├── app/
│   ├── src/main/
│   │   ├── java/.../ 
│   │   │   ├── MainActivity.kt
│   │   │   ├── FloatingService.kt      ← Main AI logic yahan hai
│   │   │   └── AutoClickService.kt     ← Auto tap
│   │   ├── res/
│   │   ├── assets/                     ← yahan football_ball.png daalo
│   │   └── AndroidManifest.xml
│   └── build.gradle
└── README.md
```

---

## Setup Steps

### 1. OpenCV Add Karo (Important)

1. OpenCV Android SDK download karo: https://opencv.org/releases/
2. Android Studio → File → New → Import Module
3. OpenCV SDK ka `sdk` folder select karo
4. `app/build.gradle` mein add karo:
   ```gradle
   implementation project(':opencv')
   ```
5. `MainActivity` ke `onCreate` mein:
   ```kotlin
   if (!OpenCVLoader.initDebug()) {
       Log.e("OpenCV", "Init failed")
   }
   ```

### 2. Football Ball Template

1. Game se **ek clean football icon** ka screenshot lo (transparent background best)
2. Usse crop karke `football_ball.png` banao (size ~60x60 se 100x100)
3. `app/src/main/assets/` folder mein daal do

### 3. Coordinates Adjust Karo

`FloatingService.kt` mein ye values apne phone + game ke hisaab se badlo:

```kotlin
private val goalLeft = 80
private val goalTop = 60
private val goalRight = 640
private val goalBottom = 320
```

Screenshot se goal ke corners measure karke set karo.

### 4. Permissions

App install karke:
1. **Floating Permission** do
2. **Accessibility** settings mein "Football Auto Shoot" ON karo
3. Start dabao → pink football bubble aa jayega

Bubble drag kar sakte ho. Bubble pe tap karke stop.

---

## Detection Logic (short)

1. Screen capture (MediaProjection)
2. OpenCV `matchTemplate` se saari football icons dhundo
3. Goal area mein grid points banao
4. Jo points kisi ball ke 70px ke andar hain unko hata do
5. Bache hue empty points mein se ek pe auto-tap (shoot)

---

## Current Status

- Floating + Accessibility + Auto-tap → **Ready**
- OpenCV detection code → **Commented** (uncomment after adding OpenCV + template)
- Placeholder mode mein saari jagah empty maankar shoot karega (testing ke liye)

---

## Tips for better accuracy

- Template image clean aur same size ka rakho jaisa game mein dikhta hai
- `matchThreshold` 0.70 – 0.80 ke beech rakho
- `checkIntervalMs` 1000–1500 theek hai
- Dark/bright screens pe threshold thoda adjust karna pad sakta hai

Agar template image bhej doge to main detection code ko aur tight bana dunga.
