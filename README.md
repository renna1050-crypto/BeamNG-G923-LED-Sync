Ecco la traduzione perfetta in inglese, formattata in Markdown e pronta da copiare e incollare nel tuo file README.md su GitHub:

🏎️ BeamNG.drive G923 LED Sync Pro
A lightweight, smart, and completely invisible application to synchronize the RPM LEDs of the Logitech G923 steering wheel (and compatible models) with BeamNG.drive telemetry.

Unlike other basic scripts, this tool was designed to fix BeamNG's physics engine glitches, calibrate the power band gear by gear, and run fully autonomously in the background.

✨ Main Features
🎨 Modern Interface: Clean Frutiger Aero style design built with CustomTkinter.

🌍 Multi-language: Built-in support for Italian, English, Spanish, French, and German.

🕵️ Sentinel Mode: The app launches invisibly, monitors Windows processes, and activates automatically only when you start BeamNG. When you close the game, it hides again, consuming zero resources.

🚀 Start with Windows: Integrates into the system registry to boot silently when you turn on your PC.

⚙️ One-File Executable: No installation or libraries required. The program already packs the official Logitech DLL inside a single plug-and-play .exe file.

🛠️ What We Improved (Anti-Glitch & Physics Fixes)
BeamNG's physics engine sometimes sends "dirty" data (e.g., 40,000 RPM spikes when braking hard at very high speeds or crashing). This app includes advanced logic shields:

🛡️ Anti-Spike Shield: Ignores unrealistic RPM jumps (e.g., +4000 RPM in 1 millisecond) caused by physics crashes, wheel lock-ups, or high-speed reverse shifts.

⚡ Electric Vehicles Fix: EVs have instant torque spikes and no gears, which break normal calculators. The system adapts automatically and auto-resets every time the car comes to a complete stop.

📊 Realistic Power Band (Gear by Gear): Instead of using a global engine limit, the tool dynamically learns the minimum and maximum limit for each individual gear. This way, the LEDs scale perfectly and progressively even in the highest gears!

🚗 Vehicle Change Detection: Instantly detects the unique vehicle ID (by pressing TAB or spawning new cars) and resets the LED calibration without needing to touch the app.

👻 Ghost Signal Fix: If the game is paused or crashes, the program instantly cuts power to the steering wheel LEDs, preventing them from getting stuck on the last RPM value.

🎮 How to Use
Download the executable from the Releases section.

Open it (it will ask for your language only the very first time).

Check the Sentinel Mode and Start with PC boxes.

Click "Connect" (or just let the Sentinel do it).

Close the window with the "X" (the app will hide in the background).

Launch BeamNG.drive and enjoy!

In-game calibration note: As soon as you get into a new car, give it a good rev or pull through a couple of gears. The program will instantly learn the engine limit and adapt the LEDs accordingly. If you have a crazy crash and the LEDs mess up, just bring the car to a complete stop: the program will recalibrate itself!

💻 Requirements
Windows 10/11

Logitech steering wheel with RPM LEDs (G29, G920, G923)

BeamNG.drive with OutGauge telemetry enabled (default is port 4444).
