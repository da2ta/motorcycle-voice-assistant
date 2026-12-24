# Jo Motorcycle Voice Assistant

A hands-free Android voice assistant designed for motorcycle riders. Use natural voice commands through Bluetooth earbuds to control calls, WhatsApp messages, music, navigation, and other phone actions without touching the phone.

> The assistant name is customizable. “Jo” is only the default example.

## Features

- Custom assistant name and wake word
- Offline wake-word detection
- Personalized voice enrollment
- Natural-language voice commands
- Fast local handling for common commands
- Answer, reject, make, and end phone calls
- Send and reply to WhatsApp messages
- Read incoming WhatsApp messages
- Navigate with Google Maps
- Play, pause, skip, and control music
- Adjust volume
- Ask for the current time
- Bluetooth earbud support
- Confirmation before calls, messages, and other important actions
- Contact matching with clarification for duplicate names
- Modern, simple Android interface
- Command history and diagnostics

## Example Commands

```text
Hey Jo, call Sam.

Hey Jo, send Sam a WhatsApp message saying I will reach home in ten minutes.

Hey Jo, reply to Mom that I am riding and will call later.

Hey Jo, read my latest message from Rahul.

Hey Jo, navigate to the nearest petrol bunk.

Hey Jo, pause the music.

Hey Jo, reject the call.

Hey Jo, stop listening.
```

Before sending a message, the assistant confirms the action:

```text
Message to Sam: “I will reach home in ten minutes.” Send it?
```

The message is sent only after a clear confirmation such as:

```text
Yes, send it.
```

## Safety

This app is intended for hands-free use, but riding safety comes first.

- Test the app while parked before using it on the road.
- Do not type, read the screen, or change settings while riding.
- Keep spoken responses short.
- Use message and call confirmation.
- Do not use the app if the voice commands are unreliable.
- Always follow local traffic laws.
- Keep music volume low enough to hear surrounding traffic.

## Requirements

- Android phone
- Bluetooth earbuds or a Bluetooth helmet headset
- Microphone permission
- Phone and contacts permissions
- Location permission for navigation
- Notification or accessibility permission for supported WhatsApp features
- Internet connection for cloud speech, WhatsApp, and online navigation features

Some basic commands may work offline depending on the installed speech and wake-word models.

## Installation

1. Download the latest APK from the Releases page.
2. On your Android phone, allow installation from the source you used to download the APK.
3. Install the APK.
4. Open the app and grant the required permissions.
5. Connect your Bluetooth earbuds.
6. Choose an assistant name and configure the wake word.
7. Complete voice enrollment if you want personalized recognition.
8. Run the parked test before riding.

## First-Time Setup

After installation:

1. Choose the assistant name.
2. Connect your earbuds.
3. Grant microphone permission.
4. Grant phone and contacts permissions.
5. Grant location permission.
6. Enable notification or accessibility access if required for WhatsApp features.
7. Complete the optional voice-enrollment process.
8. Test the wake word with your helmet on.
9. Test calls, WhatsApp messages, music, and navigation while parked.

## Voice Enrollment

Voice enrollment helps the app adapt to the user’s pronunciation and speaking style.

The enrollment data should be stored securely and can be deleted from Settings. Users can skip enrollment, although speech recognition may be less personalized.

Voice enrollment does not necessarily train a completely new speech-recognition model. It may provide speaker adaptation or improve wake-word recognition depending on the device and voice engine.

## Contact Matching

The assistant should never silently choose a random contact.

It attempts to match:

1. Exact contact names
2. Normalized names
3. Nicknames
4. Pronunciation variations
5. Similar names

If multiple contacts match, the assistant asks for clarification:

```text
I found Sam Thomas and Sam Wilson. Which Sam?
```

## Performance

The app is designed to minimize response delay by:

- Keeping the wake-word detector local
- Handling simple commands locally
- Reusing loaded speech models
- Caching contacts
- Using streaming recognition where available
- Avoiding unnecessary AI requests
- Starting speech output as soon as a response is ready

A diagnostics screen can be used to measure:

- Wake word to listening
- Speech end to transcription
- Transcription to command detection
- Command detection to spoken response

Performance depends on the Android phone, Bluetooth device, network connection, background restrictions, and selected speech engine.

## Privacy

The app may request access to:

- Microphone
- Contacts
- Phone calls
- Notifications
- Location
- Bluetooth devices
- Accessibility services

Permissions should be used only to provide the selected features. Voice-enrollment data and command history should be removable from the app settings.

Do not use cloud speech or AI services unless you understand what audio or text may be sent to external servers.

## Known Limitations

- Android background microphone restrictions may affect always-listening behavior.
- Bluetooth microphone quality can vary between earbuds and helmets.
- WhatsApp automation may depend on Android permissions and WhatsApp limitations.
- Cloud speech recognition requires a network connection.
- Battery optimization may stop background services.
- Custom wake words may not be available on every device.
- Voice recognition may be less accurate in heavy traffic or strong wind.
- Some features may behave differently across Android versions and phone manufacturers.

## Roadmap

- Live-location sharing
- Weather queries
- Traffic updates
- “Where am I?” location command
- Play a specific song or playlist
- Better background reliability
- Improved wind and helmet-noise handling
- More natural voice choices
- Offline command processing
- Custom wake-word model training
- Safer trusted-contact automation
- Android Auto support

## Development

Clone the repository:

```bash
git clone https://github.com/your-username/your-repository.git
cd your-repository
```

Open the project in Android Studio, allow Gradle to sync, and run the app on a physical Android device.

A physical device is required for meaningful testing because wake-word detection, Bluetooth microphones, phone calls, WhatsApp, and background services are difficult to test accurately in an emulator.

## Testing

Run the automated tests with:

```bash
./gradlew test
```

Before using the app while riding, complete the full parked test:

- Wake word
- Speech recognition
- Contact matching
- Call confirmation
- WhatsApp message confirmation
- Message content preservation
- Music control
- Navigation
- Stop listening
- Bluetooth earbud microphone
- Helmet and traffic-noise conditions

## Project Status

This project is an active prototype. The core voice-agent logic and automated tests are in place, but real-device testing is required to verify Bluetooth microphones, background listening, WhatsApp actions, Android permissions, and response latency.

## License

Add your preferred license here, for example:

```text
MIT License
```
