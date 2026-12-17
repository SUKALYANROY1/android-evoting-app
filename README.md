# 📱 Android E-Voting App

An Android voting application built with **Java** and **Firebase**. A voter enters their Voter ID, checks their (masked) details, verifies their identity with an **OTP sent to their registered phone number**, and casts a single vote.

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![Android Studio](https://img.shields.io/badge/Android_Studio-3DDC84?style=flat-square&logo=androidstudio&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)

---

## ✨ Features

- **Voter ID check:** the app compares the entered ID with the list of registered voters in Firebase Realtime Database.
- **Masked voter details:** only the last four digits of the voter's Aadhaar and phone numbers are shown (e.g. `XXXXXXXX1234`).
- **OTP verification:** Firebase Phone Authentication sends a one-time code to the voter's registered number before they can vote.
- **One vote per voter:** a voter who has already voted is stopped with an "already voted" message.
- **Party ballot:** AAP, BJP, CONG, CPI(M), TMC and NOTA.
- **Real-time storage:** the chosen party is saved straight to the voter's record in Firebase.
- **Confirmation screen:** shown after a successful vote.

## 🔄 App Flow

```
Enter Voter ID ──► ID found in Firebase? ──► Already voted? ──► Show masked details
                         │ no                    │ yes                 │
                         ▼                       ▼                     ▼
                  "Voter ID is not valid"  "You have already voted"   Send OTP
                                                                        │
                                                       Verify OTP ──► Choose party ──► Vote saved ──► Exit screen
```

## 🧱 Tech Stack

| Area | Technology |
|---|---|
| Language | Java |
| Platform | Android (min SDK 27, target SDK 33) |
| UI | AndroidX AppCompat, Material Components, ConstraintLayout |
| Auth | Firebase Authentication (phone / OTP) |
| Database | Firebase Realtime Database |
| Build | Gradle, Android Studio |

## 📁 Project Structure

```
app/src/main/java/com/example/EVotingSystem/
├── MainActivity.java    # Voter ID entry and validation
├── Show_details.java    # Masked voter details + OTP send / verify
├── Voting.java          # Party selection and vote submission
└── Exit.java            # Vote confirmation screen
```

## 🗄️ Firebase Data Structure

The app expects the Realtime Database to look like this:

```json
{
  "VoterID": {
    "0": "ABC1234567",
    "1": "XYZ7654321"
  },
  "ABC1234567": {
    "Aadhar": "123412341234",
    "Gender": "Male",
    "Name": "Voter Name",
    "Party": "0",
    "Phone": "+919876543210"
  }
}
```

`Party` is `"0"` until the voter votes. After voting it holds the chosen party's name.

## 🚀 Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/SUKALYANROY1/android-evoting-app.git
   ```
2. Open the project in **Android Studio**.
3. Create a Firebase project and add an Android app with package name `com.example.EVotingSystem`.
4. Turn on **Phone** sign-in under *Authentication*. Add your debug SHA-1 fingerprint in the Firebase project settings.
5. Download your own `google-services.json` and replace `app/google-services.json`.
6. Add voter records to the Realtime Database in the format shown above.
7. Run the app on a device or emulator (Android 8.1 or later).

## 🔐 Security Notes

This is an educational project and has not been security-audited. Don't use it for real elections. Known limitations:

- **Ballot secrecy:** the chosen party is stored on the voter's own record, so anyone who can read the database can see how each person voted. A real system would record the ballot separately from the voter's identity.
- **Client-side checks:** the app downloads the list of valid Voter IDs and decides who may vote on the device. These checks belong in Firebase security rules or a trusted backend.
- **Firebase config:** `app/google-services.json` identifies the Firebase project. Use your own file, and lock the database down with security rules.

## 🛣️ Roadmap

- [ ] Add a results screen with live vote counts per party
- [ ] Store ballots separately from voter records to keep votes secret
- [ ] Add Firebase security rules so only verified voters can write their own record
- [ ] Load the ballot from the database instead of hard-coding it
- [ ] Add an admin panel for managing voters and parties

## 👨‍💻 Author

**Sukalyan Roy**: [Portfolio](https://sukalyan.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/sukalyan1/) · [GitHub](https://github.com/SUKALYANROY1)
