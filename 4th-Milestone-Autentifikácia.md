## 03.-12.03.2019

Do aplikácie sa dá prihlásiť dvomi spôsobmi, buď cez FB (React Native FBSDK), alebo zadaním emailu a hesla (Firebase Authentication), ktoré sa bude používať iba pre prístup do tejto aplikácie.

### Firebase Authentication
* funguje, ešte chýba možnosť na odhlásenie

### Facebook SignIn
* pomocou https://github.com/facebook/react-native-fbsdk
* funguje aj log in/out, user ostane prihlásený aj po vypnutí a znovu zapnutí aplikácie

## 13.-17.03.2019
Dokončené zakomponovanie React-Redux (https://www.valentinog.com/blog/redux/) - po prihlásení sa údaje o používateľovi uchovajú v store.
Funguje odhlasovanie aj z Facebook-u aj z Firebase-u.
