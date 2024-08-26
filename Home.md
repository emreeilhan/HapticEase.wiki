### HapticEase Documentation

Welcome to the HapticEase documentation! This guide provides comprehensive information on how to integrate, customize, and make the most out of HapticEase in your SwiftUI applications. Whether you're new to haptic feedback or looking to create complex tactile interactions, you'll find everything you need right here.

---

#### **Getting Started**

##### Installation

To start using HapticEase in your project, you first need to install it using Swift Package Manager. Follow the instructions provided in the [Installation Section](#installation) to add HapticEase to your project.

##### Basic Usage

Once installed, you can begin by triggering basic haptic feedback using the `HapticFeedback` class:

```swift
import HapticEase

let haptic = HapticFeedback()
haptic.success() // Triggers a success haptic feedback
```

For more examples, see the [Basic Haptic Feedback](#basic-haptic-feedback) section.

---

#### **API Reference**

##### HapticFeedback Class

- **success()**: Triggers a success notification haptic feedback.
- **error()**: Triggers an error notification haptic feedback.
- **warning()**: Triggers a warning notification haptic feedback.
- **selection()**: Triggers a selection change haptic feedback.
- **lightImpact()**: Triggers a light impact haptic feedback.
- **mediumImpact()**: Triggers a medium impact haptic feedback.
- **heavyImpact()**: Triggers a heavy impact haptic feedback.
- **customLightPattern()**: Triggers a custom light pattern.
- **lightAndMediumPattern()**: Triggers a light and medium impact sequence.
- **heavyAndWarningPattern()**: Triggers a heavy impact followed by a warning.
- **heartbeatPattern()**: Triggers a heartbeat haptic feedback pattern.
- **tensionAndReleasePattern()**: Triggers a tension and release haptic feedback pattern.
- **doubleSelectionPattern()**: Triggers a double selection haptic feedback pattern.
- **complexFeedbackPattern()**: Triggers a complex feedback haptic feedback pattern.
- **chainReactionPattern()**: Triggers a chain reaction haptic feedback pattern.
- **rippleEffectPattern()**: Triggers a ripple effect haptic feedback pattern.
- **earthquakePattern()**: Triggers an earthquake effect haptic feedback pattern.
- **pulsePattern()**: Triggers a pulse haptic feedback pattern.
- **echoPattern()**: Triggers an echo effect haptic feedback pattern.
- **sosSignalPattern()**: Triggers an S.O.S. signal haptic feedback pattern.

Each of these methods is designed to provide a specific type of haptic feedback, enhancing the tactile experience in your application.

---

#### **Custom Patterns**

HapticEase allows you to create custom haptic feedback patterns to fit your specific needs.

Example of a custom pattern:

```swift
let haptic = HapticFeedback()
haptic.rippleEffectPattern() // Triggers a ripple effect pattern
```

You can combine multiple feedback types to create unique patterns that match your app's interactions.

---

#### **Integrating with SwiftUI**

HapticEase integrates seamlessly with SwiftUI. Use the `HapticFeedbackModifier` to add haptic feedback to any SwiftUI view with ease.

Example integration:

```swift
import SwiftUI
import HapticEase

struct ContentView: View {
    @State private var triggerHaptic = false

    var body: some View {
        Button("Trigger Success Haptic") {
            triggerHaptic.toggle()
        }
        .hapticFeedback(trigger: triggerHaptic, type: .success)
    }
}
```

This code snippet shows how to trigger a success haptic feedback when a button is pressed.

---

#### **Advanced Topics**

##### Creating Custom Haptic Sequences

Beyond the built-in patterns, HapticEase supports creating custom haptic sequences. For advanced users, this feature allows you to design feedback that aligns perfectly with your application's requirements.

---

#### **Troubleshooting**

If you encounter any issues while using HapticEase, refer to the troubleshooting section in this documentation. Common issues and their solutions are provided to help you resolve problems quickly.

---

#### **Examples**

Explore a collection of examples that demonstrate how to use HapticEase in various scenarios. From simple button interactions to complex animations, these examples will guide you through the practical applications of haptic feedback.

---

#### **Contributing**

Contributions to HapticEase are welcome! If you'd like to contribute, please see the [Contributing Section](#contributing) for guidelines on how to get started.

---

#### **License**

HapticEase is licensed under the MIT License. For more information, see the [License Section](#license).

---

This documentation is designed to help you get the most out of HapticEase. Whether you're building a simple app or a complex user interface, HapticEase provides the tools you need to deliver a rich, tactile experience to your users.

For more detailed information, visit the full documentation at the [HapticEase Wiki](https://github.com/emreeilhan/HapticEase/wiki).