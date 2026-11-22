# TeamUp — Skill-Based Team Formation Platform

## Desktop Application (Java2D / Pure AWT)

Built in strict compliance with the **TeamUp Landing Page – Product Requirements Document (PRD v1.0, Dribbble Edition)** and interactive **Student Workspace Dashboard**.
_Team:_ Sadia Rimi, Sanjida Mostak, Md. Shakib Akando

---

### 1. Clean Project Architecture & Folder Structure

```
teamup/
├── src/                        # Clean application source code
│   ├── Main.java               # Entry point
│   ├── LandingWindow.java      # Main 60 FPS double-buffered frame & view manager
│   ├── Theme.java              # Color tokens, fonts, and dark/light system
│   ├── Anim.java               # Motion solvers (spring physics, cursor lag, ease tweens)
│   ├── Draw.java               # Vector graphics & icon rendering library
│   ├── Elastic.java            # Spring physics engine
│   ├── LeadStore.java          # Thread-safe persistent storage with CSV sanitization
│   ├── Section.java            # Section contract interface
│   ├── dashboard/              # Dedicated dashboard modules
│   │   └── StudentDashboard.java # Student workspace overview dashboard
│   ├── sections/               # Modular landing page sections
│   │   ├── Hero.java           # Eyebrow, staggered words, squiggle, masonry grid, marquee
│   │   ├── NavBar.java         # Sticky glass navigation with dashboard toggle
│   │   ├── Problem.java        # Pain-point interactive cards
│   │   ├── HowItWorks.java     # 4-step timeline with gradient badges
│   │   ├── Features.java       # Bento pastel grid with micro-animations
│   │   ├── MatchDemo.java      # Live interactive candidate re-ranking simulation
│   │   ├── Audience.java       # Role tabs (Students, Developers, Freelancers...)
│   │   ├── Compare.java        # Side-by-side feature matrix
│   │   ├── NumbersStrip.java   # Count-up metric counters
│   │   ├── Faq.java            # Animated accordion list
│   │   ├── Cta.java            # Dark contrast band with lead capture
│   │   └── Footer.java         # Dark footer band with navigation links
│   └── widgets/                # Reusable UI components
│       ├── Modal.java          # Glassmorphic Login & Registration dialog
│       ├── TextBox.java        # Custom text box with cursor & password eye toggle
│       ├── Dropdown.java       # Frosted glass popup dropdown selector
│       ├── Button.java         # Primary & ghost button components
│       ├── Chip.java           # Interactive toggle chips
│       └── Accordion.java      # Smooth expandable accordion item
├── bin/                        # Compiled bytecode output (.class files, gitignored)
├── data/                       # Local persistent data storage
│   └── leads.csv               # Registered leads
├── tests/                      # Unit and integration test scripts
│   └── TestLeadStore.java
├── build.bat / build.sh        # One-click build scripts (src -> bin, Java 8 compatible)
├── run.bat / run.sh            # One-click launcher scripts (with auto-build)
├── .gitignore                  # Git rules ignoring bin/, *.class, and jdk/
└── README.md
```

---

### 2. Technology Constraints

- **Pure Core Java**: Rendered entirely with Java2D (`java.awt.Frame`, `java.awt.Canvas`, double buffering `BufferStrategy`, and `Graphics2D`).
- **Zero Third-Party Dependencies**: No Maven, Gradle, Spring, JavaFX, or Swing (`javax.swing`).
- **Zero Web Technologies**: No HTML, CSS, JavaScript, or browser runtimes.
- **Java 8 Bytecode Compatible**: Compiled with `--release 8 -d bin` (major version 52) to run smoothly across Java 8 through Java 21+.

---

### 3. Build & Run Instructions

#### Run with Shell Scripts (Git Bash or CMD):

```bash
# Launch Landing Page
./run.sh

# Or launch directly into Student Dashboard
./run.sh --dashboard
```

#### In Windows Command Prompt:

```cmd
run.bat
run.bat --dashboard
```

#### Backend

The app uses the live backend on Render by default: **https://teamup-r3oz.onrender.com/api**
(health check: https://teamup-r3oz.onrender.com/api/health). The free instance sleeps when idle,
so the first request after a quiet period can take up to a minute.

To use a local backend instead (`npm start` in `server/`, port 5050):

```cmd
set TEAMUP_API_URL=http://localhost:5050/api
run.bat
```

#### 📦 Packaging Standalone Desktop App (Installer & Portable)

To package TeamUp as a standalone Windows desktop app (bundles its own lightweight JRE, zero Java install required by end users):

```cmd
package.bat
```

Outputs generated in `dist/`:
- **`dist\TeamUp\TeamUp.exe`**: Standalone portable Windows desktop application.
- **`dist\TeamUp-Windows-x64.zip`**: Portable distribution zip archive ready to share.
- **`dist\TeamUp.jar`**: Universal executable JAR.

On macOS / Linux:
```bash
./package.sh
```

#### Direct Compilation & Execution:

```bash
# Compile src -> bin
javac --release 8 -d bin src/*.java src/sections/*.java src/widgets/*.java src/dashboard/*.java

# Run from bin
java -cp bin Main
java -cp bin Main --dashboard
```

#### Hotkeys:

- Press **`F2`** anytime to instantly toggle between **Landing Page** and **Student Dashboard**!
- Press **`M`** to toggle motion / animations on and off.
- Use **`Ctrl +`** / **`Ctrl -`** / **`Ctrl 0`** to zoom interface in, out, or reset.



#define BLYNK_TEMPLATE_ID "TMPL6wc82MsR9"
#define BLYNK_TEMPLATE_NAME "Smart Home"
#define BLYNK_AUTH_TOKEN "pEpUr42KPqTotVeJE731hj8Qxk1D42k-"

#define BLYNK_PRINT Serial
#include <WiFi.h>
#include <BlynkSimpleEsp32.h>


char ssid[] = "Sha_KiB";
char pass[] = "#Shakib75#";


#define RELAY_1 13  
#define RELAY_2 14  
#define RELAY_3 27  
#define RELAY_4 26 


BLYNK_WRITE(V1) { digitalWrite(RELAY_1, !param.asInt()); }
BLYNK_WRITE(V2) { digitalWrite(RELAY_2, !param.asInt()); }
BLYNK_WRITE(V3) { digitalWrite(RELAY_3, !param.asInt()); }
BLYNK_WRITE(V4) { digitalWrite(RELAY_4, !param.asInt()); }

void setup() {
  Serial.begin(115200);

  pinMode(RELAY_1, OUTPUT);
  pinMode(RELAY_2, OUTPUT);
  pinMode(RELAY_3, OUTPUT);
  pinMode(RELAY_4, OUTPUT);

  
  digitalWrite(RELAY_1, HIGH);
  digitalWrite(RELAY_2, HIGH);
  digitalWrite(RELAY_3, HIGH);
  digitalWrite(RELAY_4, HIGH);

  Blynk.begin(BLYNK_AUTH_TOKEN, ssid, pass);
}

void loop() {
  Blynk.run();
}
