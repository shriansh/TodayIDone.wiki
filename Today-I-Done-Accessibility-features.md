# Today I Done - Accessibility Features

We believe "Today I Done" should be usable and enjoyable for everyone. We've built in key accessibility features from the ground up to ensure a supportive and inclusive experience.

Here's a breakdown of our support for iOS accessibility features:

---

### ✅ Supported

* **Dark Interface**
    * **Status:** **Supported**
    * **Details:** The app is designed as a "Dark Mode First" experience and is set to `preferredColorScheme(.dark)` to ensure a consistent, high-contrast, and easy-on-the-eyes interface.

* **Larger Text (Dynamic Type)**
    * **Status:** **Supported**
    * **Details:** All text elements in the app, from task names and dates to settings and onboarding, are built with standard SwiftUI views. This means they fully support Dynamic Type and will scale gracefully as you adjust the system-wide text size.

* **Differentiate Without Color Alone**
    * **Status:** **Supported**
    * **Details:** We don't rely on color as the only way to convey information.
        * **Task Completion:** Completed tasks are indicated by a glowing outline and a solid-colored icon, while incomplete tasks have a simple grey outline and a dimmer icon. This provides multiple visual cues (shape, glow, and color).
        * **Task Categories:** While tasks are color-coded by category (e.g., Fitness, Health), they are primarily identified by their unique icons, which you select when creating a task.

* **Sufficient Contrast**
    * **Status:** **Supported**
    * **Details:** The "Dark Mode First" design uses a true black background with vibrant colors (like cyan for completion) and standard system foreground styles (`.primary`, `.secondary`), which are optimized for high contrast and legibility.

* **VoiceOver**
    * **Status:** **Supported**
    * **Details:** The app is built using native SwiftUI controls (`Button`, `Toggle`, `NavigationStack`, `DatePicker`, etc.), which provide robust, default VoiceOver support for navigating the app, adding tasks, and logging completions.

* **Voice Control**
    * **Status:** **Supported**
    * **Details:** All standard interface controls are designed to be compatible with Voice Control, allowing for navigation and interaction using voice commands.

---

### ⚠️ Partially Supported

* **Reduced Motion**
    * **Status:** **Partially Supported**
    * **Details:** The app respects the user's "Reduce Motion" setting for some animations, such as the undo toast and the empty-state pulsing icon. However, some of the more celebratory "surprise and delight" animations (like confetti and completion particle effects) do not currently check for this setting.

---

### 🚫 Not Applicable

* **Captions**
    * **Status:** **Not Applicable**
    * **Details:** The app does not contain any video content that would require captions.

* **Audio Descriptions**
    * **Status:** **Not Applicable**
    * **Details:** The app does not contain any pre-recorded video content that would require descriptive audio tracks.