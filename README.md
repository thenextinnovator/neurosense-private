# NeuroSense App

The companion mobile app for the **NeuroSense** neckband—designed to give you calm, long-term insight into your stress and energy patterns without triggering "data anxiety."

While the NeuroSense collar handles real-time stress detection and closed-loop interventions (haptic pacing, sound therapy, and in-ear guidance) 100% offline on the device, the app serves as your private dashboard for syncing trends, tuning preferences, and managing safety contacts.

## What the App Does

- **Smart Ecosystem Sync:** Connects to your ESP32-S3 neckband over BLE/Wi-Fi to sync encrypted summaries for long-term trend analysis.
- **Biometric Mood Mirror:** Helps you see how your daily emotional states line up with your physiological metrics over time.
- **Predictive Energy Monitoring:** Tracks mental fatigue trends and suggests strategic rest intervals before burnout hits.
- **Custom Intervention Profiles:** Lets you adjust your preferences for haptic mindfulness pacing, frequency-based sound therapy, and the in-ear AI behavioral mentor.
- **Safety & SOS Setup:** Configure emergency contacts and lifeline routing for real-time fall detection (with GPS SOS broadcasting) and autonomous crisis alerts.

## Privacy First, Always

- **Zero Cloud Dependency:** Core sensing and TinyML inference stay on the neckband, and all local logs are protected with hardware-accelerated **AES-256 encryption**—no plain-text biometric data is ever sent to third-party servers.
- **No Unassisted Charts:** Built to support your well-being rather than overwhelm you with raw retrospective graphs.# neurosense-private
