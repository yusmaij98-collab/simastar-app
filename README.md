# SIMASTAR SOLAR DIAGNOSTIC — Android starter project

This is the initial Android source project for SIMASTAR TECHNOLOGIES LTD.

## Included now
- Android 7.0 minimum (API 24)
- Brand selector: MUST, Deye, Felicity, Growatt, Luminous, Axpert/Voltronic, Haisic, SAKO, itel, HZ, SMS, Other
- Inverter or lithium battery/BMS selection
- Wi-Fi, Bluetooth, USB-OTG RS232/RS485 and CAN connection choices
- Dashboard placeholders

## Important limitation
This is a starter UI, not a completed universal monitoring app. It does not yet read real inverter/BMS data or generate real diagnostic PDFs. Real data needs the exact model, communication protocol, pinout, baud rate/register map and compatible interface. A brand name alone does not guarantee compatibility.

## Build APK using only an Android phone
A GitHub Actions workflow is included at `.github/workflows/android.yml`.
1. Sign in to GitHub on your phone and create a new repository.
2. Extract this ZIP, then upload all its contents to the repository, including the hidden `.github` folder.
3. Open the repository's Actions tab.
4. Select "Build SIMASTAR Android APK" and tap "Run workflow".
5. When the workflow finishes, open the run and download the artifact named `SIMASTAR-SOLAR-DIAGNOSTIC-debug`.
6. Extract that downloaded artifact ZIP and install `app-debug.apk`. Android may ask permission to install apps from that source.

This creates a debug APK only. It does not add device communication protocols.

## Next phase
Implement and bench-test one exact inverter/BMS model at a time. Never connect adapters to unknown ports or use unisolated equipment on hazardous circuits.
