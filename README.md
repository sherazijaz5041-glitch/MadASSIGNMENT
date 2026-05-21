# LocationMapApp — Setup Guide
## Assignment #4 | Expo SDK 51

---

## ✅ Prerequisites (Install these first)

1. **Node.js** → https://nodejs.org  (Download LTS version)
2. **Expo Go app** on your phone:
   - Android: https://play.google.com/store/apps/details?id=host.exp.exponent
   - iOS: https://apps.apple.com/app/expo-go/id982107779

---

## 🚀 Steps to Run

### Step 1 — Open terminal in the project folder
```
cd LocationMapApp
```

### Step 2 — Install dependencies
```
npm install
```
> Wait for it to finish (may take 1-2 minutes)

### Step 3 — Start the app
```
npx expo start
```

### Step 4 — Scan QR code
- Open **Expo Go** on your phone
- Scan the QR code shown in terminal
- Make sure phone and PC are on the **same WiFi**

---

## 📱 What the App Does

1. Asks for location permission
2. Fetches your GPS coordinates
3. Displays your location on an interactive map with a marker
4. Shows your exact latitude & longitude
5. Refresh button to update location

---

## ❗ Common Issues

| Problem | Fix |
|---|---|
| `npm install` fails | Run `npm install --legacy-peer-deps` |
| Map not showing on Android | This is normal in Expo Go without Google Maps API key |
| Location permission denied | Go to phone Settings → Apps → LocationMapApp → Permissions → Allow Location |
| QR code not working | Press `w` for web, or try `npx expo start --tunnel` |
| Expo Go version mismatch | Update Expo Go from Play Store / App Store |

---

## 🗂 File Structure

```
LocationMapApp/
├── App.js          ← Main code (location + map)
├── app.json        ← Expo config + permissions
├── package.json    ← Dependencies
├── babel.config.js ← Babel config
└── assets/         ← (auto-created by Expo)
```

---

## 💡 Key Code Concepts

```js
// 1. Request permission
const { status } = await Location.requestForegroundPermissionsAsync();

// 2. Get location
const loc = await Location.getCurrentPositionAsync({ accuracy: Location.Accuracy.High });

// 3. Show on map
<MapView region={{ latitude, longitude, latitudeDelta: 0.01, longitudeDelta: 0.01 }}>
  <Marker coordinate={{ latitude, longitude }} />
</MapView>
```
