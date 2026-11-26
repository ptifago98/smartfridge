## Technologies

### Core
| Technology | Used for |
|---|---|
| **React Native** | Building the mobile app UI with React components that render as native Android/iOS views |
| **Expo (SDK 57)** | Development tooling: running the app on a phone with Expo Go, access to native features (camera, notifications) without native code, and cloud builds with EAS |
| **TypeScript** | Static typing for the data model (`Product`, `Recipe`), navigation routes and component props, so many errors are caught before running the app |

### User interface
| Technology | Used for |
|---|---|
| **React Navigation** | Bottom tabs (Fridge, Recipes, Stats) nested inside a native stack for full-screen pages (product form, scanner, product and recipe details, favourites). Routes are fully typed |
| **React Native Paper** | Material Design components (cards, chips, FAB menu, text inputs, progress bar) and one central theme for all colours |
| **@expo/vector-icons** | Material Community Icons for tabs, buttons and badges |
| **@react-native-community/datetimepicker** | The phone's native date picker for choosing expiry dates |

### Backend and data
| Technology | Used for |
|---|---|
| **Firebase Authentication** | Anonymous sign-in: each phone gets its own user automatically, kept between launches with AsyncStorage |
| **Cloud Firestore** | Cloud database for products and favourite recipes, stored under `users/{uid}/...`. Real-time listeners (`onSnapshot`) update the screens automatically |
| **Firestore Security Rules** | Each user can only read and write their own data |
| **AsyncStorage** | Local storage on the phone, used to keep the user signed in |

### Device features
| Technology | Used for |
|---|---|
| **expo-camera** | Live camera preview and barcode reading (EAN-13, EAN-8, UPC) with permission handling |
| **expo-haptics** | Vibration feedback when a barcode is scanned |
| **expo-notifications** | Local reminders scheduled at 9:00 the day before a product expires. Reminders are rescheduled or cancelled when a product is edited, eaten, thrown away or deleted, and tapping one opens the product |

### External APIs
| API | Used for |
|---|---|
| **Open Food Facts** | Free product database: gets a product's name, brand and photo from its barcode |
| **TheMealDB** | Free recipe database: recipes by ingredient and full recipe details. Several ingredients are combined by running one search per ingredient and ranking recipes by how many they use |
| **patch-package** | Applies a small fix to `expo-notifications` to work around a known Expo Go 57 crash on Android |
| **ESLint / `tsc --noEmit` / expo-doctor** | Code style, type checking and dependency checks |
| **EAS Build** | Cloud build of an installable Android APK |
