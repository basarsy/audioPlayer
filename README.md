# Java Audio Player

This project is a simple console application that allows you to control `.wav` format audio files using Java's `javax.sound.sampled` library.

## 🚀 Features

The following commands are available when the application is running:
* **P (Play):** Starts/resumes the audio.
* **S (Stop):** Pauses the audio.
* **R (Reset):** Rewinds the audio position to the beginning.
* **Q (Quit):** Closes the resources and exits the application.

## 🛠️ Installation and Requirements

1.  **Java JDK:** Ensure that Java JDK is installed on your system.
2.  **File Structure:** Make sure your audio file is located at the `src/` path.
3.  **Execution:**
    * Compile the `Main.java` file: `javac Main.java`
    * Run the application: `java Main`

## ⚠️ Error Handling

The code includes error handling mechanisms for the following scenarios:
* File not found at the specified path (`FileNotFoundException`).
* Unsupported audio formats (`UnsupportedAudioFileException`).
* Audio line is busy or unavailable (`LineUnavailableException`).
* General input/output errors (`IOException`).

