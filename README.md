💊 MediTime – Medicine Reminder

<p align="center">
<img src="app/src/main/res/drawable/medicine.png" width="120" alt="MediTime Logo">
</p>

<h3 align="center">Never Miss Your Medicine! 💙</h3>

<p align="center">
A simple and user-friendly Android application designed to help users manage their medications, schedule medicine reminders, and track their medication history.
</p>

<p align="center">
<img src="https://img.shields.io/badge/Platform-Android-green?style=for-the-badge&logo=android" alt="Android">
<img src="https://img.shields.io/badge/Language-Java-orange?style=for-the-badge&logo=java" alt="Java">
<img src="https://img.shields.io/badge/Database-SQLite-blue?style=for-the-badge&logo=sqlite" alt="SQLite">
<img src="https://img.shields.io/badge/License-Apache%202.0-blue?style=for-the-badge" alt="Apache License">
</p>

📖 About the Project

MediTime – Medicine Reminder is a native Android application developed to help people manage their medication schedules and remember to take their medicines on time.

The application allows users to add multiple medicines, create custom reminders, schedule recurring alarms, view daily medication schedules, and maintain a history of medication intake.

All medication details, reminder schedules, and history records are stored locally using SQLite.

This project focuses on making medication management simple, organized, and convenient.

🎯 Project Goals
Help users remember to take their medicines on time.
Allow users to manage multiple medications.
Create flexible medication schedules.
Provide a daily overview of scheduled medicines.
Maintain a history of medication intake.
Store medication information locally on the device.
Make medication tracking simple and user-friendly.
✨ Features
💊 Medicine Management – Add, edit, and manage multiple medications.
⏰ Custom Reminders – Set multiple alarms for individual medicines.
📅 Flexible Scheduling – Schedule reminders for specific times and repeat them on selected days of the week.
📋 Daily Medication Overview – View all medicines scheduled for the current day.
🗓️ Calendar View – Browse medication schedules for different days.
📊 Medication History – Keep track of previously recorded medication intake.
💾 Local Database – Store medicines, alarms, and history using SQLite.
📱 Native Android Experience – Built using Java and Android components.
📱 Screenshots

<!-- Add your actual application screenshots here -->

<p align="center">
<img src="screenshots/home.png" width="23%" alt="Home Screen">
<img src="screenshots/medicine-list.png" width="23%" alt="Medicine List">
<img src="screenshots/reminder.png" width="23%" alt="Reminder Screen">
<img src="screenshots/history.png" width="23%" alt="History Screen">
</p>

🛠️ Technology Stack
Technology	Purpose
Java	Primary programming language
Android SDK	Native Android development
AndroidX	Android compatibility libraries
Material Components	UI components and design
RecyclerView	Display medication lists
Butter Knife	View binding
CompactCalendarView	Calendar-based navigation
SQLite	Local database storage
AlarmManager	Schedule medication reminders
MVP Architecture	Separate presentation and application logic
📂 Project Structure
text
Medicine-Reminder/
│
├── app/
│   └── src/
│       ├── main/
│       │   ├── java/
│       │   │   └── com/vishwajeeth/medicinetime/
│       │   │       ├── Activities/
│       │   │       ├── Presenters/
│       │   │       ├── Models/
│       │   │       └── Data/
│       │   │
│       │   ├── res/
│       │   │   ├── layout/
│       │   │   ├── drawable/
│       │   │   ├── values/
│       │   │   └── mipmap/
│       │   │
│       │   └── AndroidManifest.xml
│       │
│       ├── mock/
│       └── prod/
│
├── gradle/
├── app/build.gradle
├── build.gradle
├── settings.gradle
├── gradlew
├── gradlew.bat
└── README.md


Note: The package and directory structure reflects the original project organization. Update it if the source code structure changes.

🚀 Getting Started

Follow these steps to download and set up the project on your local machine.

Prerequisites

Make sure you have the following installed:

Android Studio
Java Development Kit (JDK) compatible with the project
Android SDK
Android Emulator or a physical Android device
1. Clone the Repository
bash
git clone https://github.com/rumaisahamedg/Medicine-Reminder.git

2. Navigate to the Project Directory
bash
cd Medicine-Reminder

3. Open in Android Studio
Launch Android Studio.
Select Open Project.
Choose the cloned project directory.
Wait for Gradle synchronization.
Select the prodDebug build variant.
Run the application on an emulator or Android device.
4. Build Using Terminal

For Linux or macOS:

bash
./gradlew assembleProdDebug


For Windows:

bash
gradlew.bat assembleProdDebug

Build Configuration

The original project uses:

Configuration	Version
Gradle Wrapper	5.6.4
Android Gradle Plugin	3.6.3
Java Compatibility	8
Compile SDK	29
Target SDK	29
Minimum SDK	16
Android Build Tools	29.0.3

Important: This is an older Android project. You may need to configure a compatible JDK, Android SDK, signing configuration, and dependency repositories before building successfully.

🗄️ Database Management

MediTime uses SQLite for local data storage.

The application manages three primary types of information:

💊 Medicine Details

Stores medication information added by the user.

⏰ Reminder Schedules

Stores alarm times and recurring reminder days.

📊 Medication History

Maintains records of medication intake to help users review their previous activity.

All data is stored locally on the device in the original application design.

🔔 Reminder System

The application uses Android's AlarmManager to schedule medication reminders.

Users can:

Set individual reminder times.
Create multiple reminders for a medicine.
Configure recurring reminders for selected weekdays.
View scheduled medications for a particular day.

Reminder delivery should be tested across Android versions, particularly after device restarts and under battery restrictions.

🧪 Testing

The following areas should be tested to ensure reliable application behavior:

Adding and editing medicines.
Creating multiple medication reminders.
Scheduling recurring reminders.
Viewing daily medication schedules.
Browsing different dates using the calendar.
Recording medication intake.
Checking medication history.
Deleting medicines and associated reminders.
Reminder behavior after device restart.
Local database persistence.
🔐 Privacy
Medication information is stored locally using SQLite.
The original application is designed around local data storage.
Users should protect their devices against unauthorized access.
No cloud synchronization is included in the original project design.
⚠️ Disclaimer

MediTime is a learning and educational project. It is not a clinically validated medication-management system and does not provide medical advice.

Always follow instructions provided by your doctor or pharmacist.
Verify medication schedules and dosage information independently.
Do not rely solely on application notifications for critical medication schedules.
Reminder delivery may be affected by device settings, battery optimization, permissions, and operating-system restrictions.
🛣️ Future Improvements

Potential improvements for future versions:

🎨 Modern Material Design interface.
🌙 Dark mode support.
🔔 Improved reminder reliability.
📈 Advanced medication statistics.
💾 Database backup and restore.
🌍 Multiple language support.
🧪 Automated unit and UI testing.
🔐 Enhanced privacy and data protection.
📅 Improved calendar and scheduling experience.
🤝 Contributing

Contributions are always welcome! ❤️

If you have ideas for new features, improvements, or bug fixes, feel free to contribute.

How to Contribute
Fork the repository.
Create a new branch.
bash
git checkout -b feature/your-feature-name

Make your changes.
Test your changes.
Commit your changes.
bash
git add .
git commit -m "Add your feature"

Push your branch.
bash
git push origin feature/your-feature-name

Submit a Pull Request.

For major changes, please open an issue first to discuss your ideas.

📄 License

This project is licensed under the Apache License 2.0.

See the LICENSE file for more details.

👨‍💻 Developer

<h3 align="center">Rumaiz Ahamed</h3>

<p align="center">
Android Developer | Open Source Enthusiast
</p>

<p align="center">
<a href="https://github.com/rumaisahamedg">
<img src="https://img.shields.io/badge/GitHub-rumaisahamedg-181717?style=for-the-badge&logo=github" alt="GitHub Profile">
</a>
<a href="https://www.linkedin.com/in/rumaisahamedg">
<img src="https://img.shields.io/badge/LinkedIn-Rumaiz%20Ahamed-0A66C2?style=for-the-badge&logo=linkedin" alt="LinkedIn Profile">
</a>
</p>

<p align="center">
<b>GitHub:</b> <a href="https://github.com/rumaisahamedg">@rumaisahamedg</a>
<br>
<b>LinkedIn:</b> <a href="https://www.linkedin.com/in/rumaisahamedg">Rumaiz Ahamed</a>
<br>
<b>Username:</b> @rumaiz_029
</p>

<p align="center">
<h3 align="center">💊 Never Miss Your Medicine!</h3>
<p align="center">Made with ❤️ by Rumaiz Ahamed</p>
</p>
