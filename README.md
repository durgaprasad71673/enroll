# 🍎 Setup Your Mac

Setup Your Mac is an open-source macOS automation project that simplifies the deployment and configuration of new Mac devices. It automates software installation, system configuration, and validation using **Bash scripting**, **Jamf Pro**, and **swiftDialog**, providing a smooth onboarding experience for both IT administrators and end users.

---

## 📖 Overview

Deploying a new Mac manually can be time-consuming and error-prone. Setup Your Mac automates the entire setup process after a Mac is enrolled in a Mobile Device Management (MDM) solution such as **Jamf Pro**.

The project provides an interactive graphical interface that guides users through the setup while automatically installing applications, configuring settings, and validating successful installation.

---

## ✨ Features

- 🚀 Automated Mac provisioning
- 🖥️ Interactive setup using swiftDialog
- 📦 Automatic software installation
- ✅ Validation of installed applications
- 🔄 Reminder prompts for incomplete setups
- ⚡ Faster deployment with minimal manual effort
- 🛡️ Consistent configuration across all devices

---

## 🛠️ Technologies Used

- **Bash Scripting**
- **Jamf Pro**
- **swiftDialog**
- **macOS**
- **GitHub**

---

## 📁 Project Structure

```
Setup-Your-Mac/
│── README.md
│── Setup-Your-Mac-via-Dialog.bash
│── Prompt-to-Setup-Your-Mac.bash
│── CHANGELOG.md
│── CONTRIBUTING.md
│── CONTRIBUTORS.md
│── LICENSE
│── AGENTS.md
│
├── Images/
│     ├── icons
│     └── screenshots
│
└── Validations/
      ├── CiscoUmbrella
      ├── MicrosoftOffice365
      ├── CrowdStrike
      ├── GlobalProtect
      ├── Sophos
      └── Printer
```

---

## ⚙️ Workflow

1. Enroll a Mac device into Jamf Pro.
2. Launch the **Setup Your Mac** script.
3. Display an interactive setup window using swiftDialog.
4. Install required software and configure settings.
5. Run validation scripts.
6. Prompt users if setup is incomplete.
7. Complete deployment successfully.

---

## 📂 Main Scripts

### Setup-Your-Mac-via-Dialog.bash

The primary automation script responsible for:

- Displaying setup progress
- Installing applications
- Executing Jamf policies
- Configuring macOS
- Verifying successful installation

---

### Prompt-to-Setup-Your-Mac.bash

This script:

- Detects incomplete setups
- Sends reminder prompts
- Encourages users to complete configuration

---

### Validation Scripts

Validation scripts verify that required software has been installed correctly before marking the deployment as complete.

Examples include:

- Microsoft Office 365
- Cisco Umbrella
- CrowdStrike Falcon
- GlobalProtect VPN
- Sophos Endpoint
- Printer Installation

---

## 🎯 Advantages

- Reduces manual configuration
- Saves IT administration time
- Improves deployment consistency
- Minimizes installation errors
- Enhances user experience
- Supports enterprise-scale environments

---

## 🚀 Future Enhancements

- Support additional MDM platforms
- Cloud-based configuration management
- Automated reporting and analytics
- Enhanced deployment monitoring
- Additional software validation modules

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a new branch.
3. Commit your changes.
4. Push the branch.
5. Open a Pull Request.

---

## 📜 License

This project is licensed under the MIT License.

---

## 🙏 Acknowledgements

Special thanks to the contributors and the open-source community for developing and maintaining **Setup Your Mac**, **Jamf Pro**, and **swiftDialog**.

---

## 📧 Contact

For questions, suggestions, or improvements, please open an issue or submit a pull request through GitHub.

---

⭐ **If you find this project useful, don't forget to star the repository!**.
