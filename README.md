
<h1 align="center">💊 MediTime – Medicine Reminder</h1>



<h3 align="center">Never Miss Your Medicine! 💙</h3>

<p align="center">
  A simple and user-friendly Android application designed to help users manage medications, schedule medicine reminders, and track medication history.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Android-green?style=for-the-badge&logo=android" alt="Android">
  <img src="https://img.shields.io/badge/Language-Java-orange?style=for-the-badge&logo=java" alt="Java">
  <img src="https://img.shields.io/badge/Database-SQLite-blue?style=for-the-badge&logo=sqlite" alt="SQLite">
  <img src="https://img.shields.io/badge/License-Apache%202.0-blue?style=for-the-badge" alt="License">
</p>

<hr>

<h2>📖 About the Project</h2>

<p>
  <strong>MediTime – Medicine Reminder</strong> is a native Android application developed to help people manage their medication schedules and remember to take their medicines on time.
</p>

<p>
  Users can add multiple medicines, create custom reminders, schedule recurring alarms, view daily medication schedules, and maintain a history of medication intake.
</p>

<p>
  All medication details, reminder schedules, and history records are stored locally using SQLite.
</p>

<h2>🎯 Project Goals</h2>

<ul>
  <li>Help users remember to take their medicines on time.</li>
  <li>Allow users to manage multiple medications.</li>
  <li>Create flexible medication schedules.</li>
  <li>Provide a daily overview of scheduled medicines.</li>
  <li>Maintain a history of medication intake.</li>
  <li>Store medication information locally on the device.</li>
  <li>Make medication tracking simple and user-friendly.</li>
</ul>

<h2>✨ Features</h2>

<ul>
  <li>💊 <strong>Medicine Management:</strong> Add, edit, and manage multiple medications.</li>
  <li>⏰ <strong>Custom Reminders:</strong> Set multiple alarms for individual medicines.</li>
  <li>📅 <strong>Flexible Scheduling:</strong> Schedule reminders for specific times and repeat them on selected weekdays.</li>
  <li>📋 <strong>Daily Medication Overview:</strong> View medicines scheduled for the current day.</li>
  <li>🗓️ <strong>Calendar View:</strong> Browse medication schedules for different days.</li>
  <li>📊 <strong>Medication History:</strong> Keep track of previously recorded medication intake.</li>
  <li>💾 <strong>Local Database:</strong> Store medicines, alarms, and history using SQLite.</li>
  <li>📱 <strong>Native Android Experience:</strong> Built using Java and Android components.</li>
</ul>

<h2>📱 Screenshots</h2>

<p align="center">
  <img src="screenshots/home.png" width="23%" alt="Home Screen">
  <img src="screenshots/medicine-list.png" width="23%" alt="Medicine List">
  <img src="screenshots/reminder.png" width="23%" alt="Reminder Screen">
  <img src="screenshots/history.png" width="23%" alt="History Screen">
</p>

<h2>🛠️ Technology Stack</h2>

<table>
  <thead>
    <tr>
      <th>Technology</th>
      <th>Purpose</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>Java</td><td>Primary programming language</td></tr>
    <tr><td>Android SDK</td><td>Native Android development</td></tr>
    <tr><td>AndroidX</td><td>Android compatibility libraries</td></tr>
    <tr><td>Material Components</td><td>UI components and design</td></tr>
    <tr><td>RecyclerView</td><td>Display medication lists</td></tr>
    <tr><td>Butter Knife</td><td>View binding</td></tr>
    <tr><td>CompactCalendarView</td><td>Calendar-based navigation</td></tr>
    <tr><td>SQLite</td><td>Local database storage</td></tr>
    <tr><td>AlarmManager</td><td>Schedule medication reminders</td></tr>
    <tr><td>MVP Architecture</td><td>Separate presentation and application logic</td></tr>
  </tbody>
</table>

<h2>📂 Project Structure</h2>

<pre>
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
</pre>

<p><em>Note: The package and directory structure reflects the original project organization. Update it if the source code structure changes.</em></p>

<h2>🚀 Getting Started</h2>

<h3>Prerequisites</h3>

<ul>
  <li>Android Studio</li>
  <li>Compatible Java Development Kit (JDK)</li>
  <li>Android SDK</li>
  <li>Android Emulator or physical Android device</li>
</ul>

<h3>1. Clone the Repository</h3>

<pre><code>git clone https://github.com/rumaisahamedg/Medicine-Reminder.git</code></pre>

<h3>2. Navigate to Project Directory</h3>

<pre><code>cd Medicine-Reminder</code></pre>

<h3>3. Open in Android Studio</h3>

<ol>
  <li>Launch Android Studio.</li>
  <li>Select Open Project.</li>
  <li>Choose the cloned project directory.</li>
  <li>Wait for Gradle synchronization.</li>
  <li>Select the <code>prodDebug</code> build variant.</li>
  <li>Run the application on an emulator or Android device.</li>
</ol>

<h3>4. Build Using Terminal</h3>

<p><strong>Linux / macOS:</strong></p>

<pre><code>./gradlew assembleProdDebug</code></pre>

<p><strong>Windows:</strong></p>

<pre><code>gradlew.bat assembleProdDebug</code></pre>

<h3>Build Configuration</h3>

<table>
  <tr><th>Configuration</th><th>Version</th></tr>
  <tr><td>Gradle Wrapper</td><td>5.6.4</td></tr>
  <tr><td>Android Gradle Plugin</td><td>3.6.3</td></tr>
  <tr><td>Java Compatibility</td><td>8</td></tr>
  <tr><td>Compile SDK</td><td>29</td></tr>
  <tr><td>Target SDK</td><td>29</td></tr>
  <tr><td>Minimum SDK</td><td>16</td></tr>
  <tr><td>Build Tools</td><td>29.0.3</td></tr>
</table>

<p><strong>Note:</strong> This is an older Android project. Compatible JDK, Android SDK, signing configuration, and dependency repositories may need to be configured before building.</p>

<h2>🗄️ Database Management</h2>

<p>MediTime uses SQLite for local data storage.</p>

<ul>
  <li><strong>Medicine Details:</strong> Stores medication information.</li>
  <li><strong>Reminder Schedules:</strong> Stores alarm times and repeat days.</li>
  <li><strong>Medication History:</strong> Maintains records of medication intake.</li>
</ul>

<h2>🔔 Reminder System</h2>

<p>The application uses Android's <code>AlarmManager</code> to schedule medication reminders.</p>

<ul>
  <li>Set individual reminder times.</li>
  <li>Create multiple reminders for a medicine.</li>
  <li>Configure recurring reminders for selected weekdays.</li>
  <li>View scheduled medications for a particular day.</li>
</ul>

<p>Reminder delivery should be tested across Android versions, especially after device restarts and under battery restrictions.</p>

<h2>🧪 Testing</h2>

<ul>
  <li>Adding and editing medicines.</li>
  <li>Creating multiple medication reminders.</li>
  <li>Scheduling recurring reminders.</li>
  <li>Viewing daily medication schedules.</li>
  <li>Browsing different dates using the calendar.</li>
  <li>Recording medication intake.</li>
  <li>Checking medication history.</li>
  <li>Deleting medicines and associated reminders.</li>
  <li>Testing reminder behavior after device restart.</li>
  <li>Checking local database persistence.</li>
</ul>

<h2>🔐 Privacy</h2>

<ul>
  <li>Medication information is stored locally using SQLite.</li>
  <li>The original application is designed around local data storage.</li>
  <li>Users should protect their devices against unauthorized access.</li>
  <li>No cloud synchronization is included in the original project design.</li>
</ul>

<h2>⚠️ Disclaimer</h2>

<p>
  MediTime is a learning and educational project. It is not a clinically validated medication-management system and does not provide medical advice.
</p>

<ul>
  <li>Always follow instructions provided by your doctor or pharmacist.</li>
  <li>Verify medication schedules and dosage information independently.</li>
  <li>Do not rely solely on application notifications for critical medication schedules.</li>
  <li>Reminder delivery may be affected by device settings, battery optimization, permissions, and operating-system restrictions.</li>
</ul>

<h2>🛣️ Future Improvements</h2>

<ul>
  <li>🎨 Modern Material Design interface.</li>
  <li>🌙 Dark mode support.</li>
  <li>🔔 Improved reminder reliability.</li>
  <li>📈 Advanced medication statistics.</li>
  <li>💾 Database backup and restore.</li>
  <li>🌍 Multiple language support.</li>
  <li>🧪 Automated unit and UI testing.</li>
  <li>🔐 Enhanced privacy and data protection.</li>
  <li>📅 Improved calendar and scheduling experience.</li>
</ul>

<h2>🤝 Contributing</h2>

<p>Contributions are always welcome! ❤️</p>

<ol>
  <li>Fork the repository.</li>
  <li>Create a new branch.</li>
  <li>Implement your changes.</li>
  <li>Test your changes.</li>
  <li>Commit and push your changes.</li>
  <li>Submit a Pull Request.</li>
</ol>

<pre><code>git checkout -b feature/your-feature-name
git add .
git commit -m "Add your feature"
git push origin feature/your-feature-name</code></pre>

<p>For major changes, please open an issue first to discuss your ideas.</p>

<h2>📄 License</h2>

<p>
  This project is licensed under the <strong>Apache License 2.0</strong>.
  See the <a href="LICENSE">LICENSE</a> file for more details.
</p>

<hr>

<h2 align="center">👨‍💻 Developer</h2>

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
  <strong>GitHub:</strong> <a href="https://github.com/rumaisahamedg">@rumaisahamedg</a>
  <br>
  <strong>LinkedIn:</strong> <a href="https://www.linkedin.com/in/rumaisahamedg">Rumaiz Ahamed</a>
  <br>
  <strong>Username:</strong> @rumaiz_029
</p>

<hr>

<h3 align="center">💊 Never Miss Your Medicine!</h3>

<p align="center">
  Made with ❤️ by Rumaiz Ahamed
</p>
