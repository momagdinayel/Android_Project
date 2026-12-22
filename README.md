# Android_Project

[![Robot dry run](https://github.com/momagdinayel/Android_Project/actions/workflows/tests.yml/badge.svg)](https://github.com/momagdinayel/Android_Project/actions/workflows/tests.yml)
![Robot Framework](https://img.shields.io/badge/Robot%20Framework-7.5-00C0B5?logo=robotframework&logoColor=white)
![AppiumLibrary](https://img.shields.io/badge/AppiumLibrary-3.2-7B1FA2)
![Appium](https://img.shields.io/badge/Appium-2%2B-662D91?logo=appium&logoColor=white)
![Platform](https://img.shields.io/badge/Android-UiAutomator2-3DDC84?logo=android&logoColor=white)

Robot Framework + AppiumLibrary tests for the staging Android build of the **MobilCare** fleet app. They cover the owner and driver login flows, adding a vehicle, and a driver trip that uses a mock-location app to simulate driving.

The tests need a real device or emulator, an Appium server and the apps installed, so they cannot run end to end on CI. CI runs a syntax and keyword **dry run** instead (see [Run it](#run-it)).

## What it covers

| Suite | Test | Checks |
|-------|------|--------|
| `001_OwnerAddVehicle` | Add A Vehicle | Owner login, add a vehicle (plate, mileage, brand, type, photo), "Vehicle added!" message, then adding it again shows the "already exists" dialog |
| `001_OwnerAddVehicle` | Adding already added Vehicle | Duplicate vehicle is rejected |
| `002_DriverLogin` | Login As Driver | Phone number + OTP login, home icon and points bar are shown |
| `002_DriverLogin` | Login with just loggedIn Driver | Requesting a second OTP within a minute shows the wait message |
| `003_OwnerLogin` | Login As Owner / Login with just loggedIn Owner | Same two checks for the owner role |
| `004_DriverNewTrip` | Driver starts a trip | Start a shift, fake the GPS route with the mock-location app, end the shift, check the distance and feedback screens |

## Tech stack

- **Robot Framework 7.5** and **AppiumLibrary 3.2** (Appium-Python-Client 6)
- **Appium 2+** server with the **UiAutomator2** driver
- Resource-file layout: `Resources/` (locators and keywords per role) and `Tests/` (test cases)
- Robocop (errors only) and `robot --dryrun` in GitHub Actions

## Project structure

```
.
├── Resources
│   ├── Android-res.robot   # Appium connection, shared locators, login keywords
│   ├── Data.robot          # test data (accounts, vehicle, trip)
│   ├── Driver-res.robot    # driver and mock-location keywords
│   └── Owner-res.robot     # owner keywords
├── Tests
│   ├── 001_OwnerAddVehicle.robot
│   ├── 002_DriverLogin.robot
│   ├── 003_OwnerLogin.robot
│   └── 004_DriverNewTrip.robot
├── requirements.txt        # pinned Python dependencies
└── .github/workflows/tests.yml
```

## Run it

### Dry run (no device needed)

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
robot --dryrun --output NONE --report NONE --log NONE Tests
```

### Full run (needs a device and Appium)

1. Start an emulator or connect a device (`adb devices` must list it) and install the MobilCare staging build and the Mock Locations app (`ru.gavrikov.mocklocations`). The APKs are not in this repository.
2. Install and start Appium 2 with the Android driver:
   ```bash
   npm install -g appium
   appium driver install uiautomator2
   appium            # listens on http://localhost:4723
   ```
3. Set your device ids in [`Resources/Android-res.robot`](Resources/Android-res.robot) (`${deviceOne}`, `${SAMSUNG_A22}`, ports) or override them, then run:
   ```bash
   robot -d results Tests
   robot -d results -v SAMSUNG_A22:emulator-5554 Tests/002_DriverLogin.robot
   ```

## Reports

Robot writes `log.html`, `report.html` and `output.xml` to the output directory (`results/` above). They are git-ignored.

## Notes

- Test accounts (phone numbers and OTP codes) are hard-coded in `Resources/Data.robot` (lines 2-5). Move them to a variable file or environment variables before sharing the project.
- `Resources/Driver-res.robot` used to import a `Swiping` library that was never committed. That import is commented out; the swipe uses AppiumLibrary's own `Swipe`.
- `Long Press` was removed in AppiumLibrary 3.2, so `Detect My Location` now uses `Tap` with a 1 second duration, which is the replacement the library documents.
- The `Profile_Icon` variable was defined twice in `Owner-res.robot`; the second definition (the text `Profile`) is now `${Profile_Icon_Label}` and is not referenced, so behaviour is unchanged.
- `Driver Ends the Trip` waits 300 s with `Sleep` while the mock route plays. It is kept as written.
- The locators belong to one staging build. The full run has not been re-verified in 2026.

## Changelog

- **2026-12**: modernized for Robot Framework 7.5 and AppiumLibrary 3.2. Server URL no longer has `/wd/hub`, capabilities use the `appium:` prefix, `Long Press` became `Tap`, `Swipe` uses its named arguments, `Element Should Be Visible` became `Expect Element`, the unresolvable `Swiping` import was removed and a variable that was evaluated at import time (`Get Text` in the Variables section) became a locator plus a real `Get Text` step. Stopped committing Robot output and IDE files, pinned `requirements.txt` and added a GitHub Actions dry run.
- **2023-05**: unified id locators.
- **2023-04**: first version.
