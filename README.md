# SecureGuard – Unauthorized Access Detection System

SecureGuard is a Python-based security application that monitors login attempts and detects unauthorized access. After three consecutive incorrect password attempts, it captures an image using the webcam and sends an email alert to the registered owner.

## Features
- Password-based authentication with a three-attempt limit.
- Webcam image capture after repeated failed login attempts.
- Email notifications with captured images.
- Voice alerts for incorrect login attempts.
- Graphical login interface using Tkinter.

## Technologies Used
- Python
- OpenCV
- Tkinter
- SMTP
- pyttsx3
- Pillow

## How It Works
1. The application prompts the user to enter a password.
2. It allows up to three login attempts.
3. Incorrect attempts trigger voice alerts.
4. After three failed attempts, the webcam captures an image.
5. An email alert is sent to the configured email address.

## Configuration
Email credentials are not included in this repository for security reasons.

To run the project, configure your own email credentials locally before execution.
