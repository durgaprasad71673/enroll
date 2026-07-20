Setup Your Mac is an open-source automation project for macOS. It helps IT administrators automatically configure new Mac computers after they are enrolled in a Mobile Device Management (MDM) solution such as Jamf Pro.

Instead of manually installing software and configuring settings, the project automates these tasks and provides users with a simple graphical interface using swiftDialog.

Purpose

The main goals of the project are to:

Automate Mac setup after enrollment.
Reduce manual work for IT teams.
Ensure every Mac is configured consistently.
Improve the end-user onboarding experience.
Technologies Used
Bash – Automation scripting.
Jamf Pro – Apple device management (MDM).
swiftDialog – Interactive dialog windows for macOS.
macOS – Operating system.
Main Script
Setup-Your-Mac-via-Dialog.bash

This is the primary script of the project. It:

Displays an interactive setup window.
Installs required applications.
Runs Jamf Pro policies.
Shows installation progress.
Verifies that installation is complete.
SYM-Helper

The README also introduces SYM-Helper, a companion application that makes configuring and customizing Setup Your Mac easier.

It allows administrators to manage script settings without editing the Bash script manually.

Prompt-to-Setup-Your-Mac

Another important feature described in the README is the Prompt-to-Setup-Your-Mac script.

Its purpose is to:

Detect Macs that have enrolled but have not completed setup.
Continue reminding users to run the setup process.
Ensure every device is fully configured.
Contributors

The README thanks all project contributors and provides links for developers who want to contribute improvements to the project.

Documentation

The README contains links to:

Project Wiki
Releases
Documentation
Contribution Guide
Change Log

These resources help administrators install, customize, and maintain the project.
