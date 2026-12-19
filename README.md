💊 MediTime – Medicine Reminder

<p align="center">
<img src="app/src/main/res/drawable/medicine.png" width="120" alt="MediTime Logo">
</p>

<h3 align="center">Never Miss Your Medicine! 💙</h3>

<p align="center">
MediTime is a native Android application designed to help users manage their medication schedules, set reminders, and keep track of their medication history.
</p>

<p align="center">
<img src="https://img.shields.io/badge/Platform-Android-green?style=for-the-badge&logo=android" alt="Android">
<img src="https://img.shields.io/badge/Language-Java-orange?style=for-the-badge&logo=java" alt="Java">
<img src="https://img.shields.io/badge/Database-SQLite-blue?style=for-the-badge&logo=sqlite" alt="SQLite">
<img src="https://img.shields.io/badge/License-Apache%202.0-blue?style=for-the-badge" alt="License">
</p>

📖 About the Project

MediTime is a simple and user-friendly medicine reminder application built to help people who have busy schedules or sometimes forget to take their medications on time.

The application allows users to add medicines, schedule multiple reminders, view their daily medication plans, and maintain a history of their medication intake.

All medication details, reminders, and history are stored locally using SQLite.

🎯 Project Goals
Help users remember to take their medicines on time.
Allow users to manage multiple medications.
Create flexible medication schedules.
Provide a daily overview of scheduled medicines.
Maintain a history of medication intake.
Store medication information locally on the device.
✨ Features
💊 Medicine Management – Add and manage multiple medications.
⏰ Custom Reminders – Set multiple alarms for individual medicines.
📅 Flexible Scheduling – Schedule reminders for specific times and repeat them on selected days of the week.
📋 Daily Medication Overview – View all medicines scheduled for the current day.
🗓️ Calendar View – Browse medication schedules for different days.
📊 Medication History – Keep track of previously recorded medication intake.
💾 Local Database – Store medicines, alarms, and history using SQLite.
📱 Native Android Experience – Built using Java and Android components.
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


Note: The package and directory structure above reflects the original project organization. Update it if the source code structure changes.

🚀 Getting Started

Follow these steps to set up the project locally.

Prerequisites
Android Studio
Java Development Kit (JDK) compatible with the project Gradle version
Android SDK
Android Emulator or a physical Android device
Clone the Repository
bash
git clone https://github.com/CaptainVish/Medicine-Time-Android-App-Project.git

Navigate to the Project
bash
cd Medicine-Time-Android-App-Project

Open in Android Studio
Open Android Studio.
Select Open Project.
Choose the cloned project directory.
Allow Gradle synchronization to complete.
Select the prodDebug build variant.
Run the application on an emulator or Android device.
Build from Command Line

On Linux or macOS:

bash
./gradlew assembleProdDebug


On Windows:

bash
gradlew.bat assembleProdDebug

Build Configuration

The original project uses:

Gradle Wrapper: 5.6.4
Android Gradle Plugin: 3.6.3
Java compatibility: 8
Compile SDK: 29
Target SDK: 29
Minimum SDK: 16
Android Build Tools: 29.0.3

Important: This is an older Android project. You may need to configure a compatible JDK, Android SDK, signing configuration, and dependency repositories before building successfully.

🗄️ Data Storage

MediTime uses SQLite to store application data locally.

The application manages three primary types of information:

Medicines: Medication details stored by the user.
Reminders: Scheduled medication alarms and repeat days.
History: Records of medication intake.

No cloud database is required for the original local-storage design.

🔔 Reminder System

The application uses Android's AlarmManager to schedule medication reminders.

Users can configure:

Individual reminder times.
Multiple reminders for a medicine.
Repeating reminders on selected weekdays.
Medication schedules for different days.

Reminder behavior should be tested on supported Android versions, especially after device restarts and under battery restrictions.

⚠️ Important Disclaimer

MediTime is a learning and educational project. It is not a clinically validated medication-management system and does not provide medical advice.

Always follow instructions provided by your doctor or pharmacist.
Verify medication schedules and dosage information independently.
Do not rely solely on app notifications for critical medication schedules.
Reminder delivery may be affected by device settings, battery optimization, permissions, and operating-system restrictions.
🛠️ Future Improvements

Potential improvements for future versions include:

🎨 Modern Material 3 user interface.
🔔 Improved notification and alarm reliability.
📈 Advanced medication tracking and statistics.
🌙 Dark mode support.
💾 Database backup and restore.
🌍 Multiple language support.
🧪 Automated unit and UI tests.
🔐 Improved data protection and privacy controls.
🤝 Contributing

Contributions are welcome! ❤️

If you have ideas for new features, improvements, or bug fixes, feel free to contribute.

How to Contribute
Fork the repository.
Create a new branch.
bash
git checkout -b feature/your-feature-name

Make your changes.
Test your changes.
Commit your work.
bash
git add .
git commit -m "Add your feature"

Push your branch.
bash
git push origin feature/your-feature-name

Open a Pull Request.

For major changes, please open an issue first to discuss your ideas.

📄 License

This project is licensed under the Apache License 2.0.

See the LICENSE file for details.

👨‍💻 Developer

<h3 align="center">Rumaiz Ahamed</h3>

<p align="center">
Android Developer | Open Source Enthusiast
</p>

<p align="center">
<a href="https://github.com/rumaisahamedg">
<img src="https://img.shields.io/badge/GitHub-rumaisahamedg-181717?style=for-the-badge&logo=github" alt="GitHub">
</a>
<a href="https://www.linkedin.com/in/rumaisahamedg">
<img src="https://img.shields.io/badge/LinkedIn-Rumaiz%20Ahamed-0A66C2?style=for-the-badge&logo=linkedin" alt="LinkedIn">
</a>
</p>

<p align="center">
<b>GitHub:</b> <a href="https://github.com/rumaisahamedg">@rumaisahamedg</a>
<br>
<b>LinkedIn:</b> <a href="https://www.linkedin.com/in/rumaisahamedg">rumaisahamedg</a>
<br>
<b>Instagram:</b> @rumaiz_029
</p>

<p align="center">
<h3 align="center">💊 Take Your Medicine on Time!</h3>
<p align="center">Made with ❤️ by Rumaiz Ahamed</p>
</p>
