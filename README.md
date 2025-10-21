# Activity 6: Form and Input Fields

## Overview
This Flutter application demonstrates how to create a simple input form using text fields and a submit button. The app allows users to enter their **Name**, **Age**, and **Email**, and displays the entered information using a **SnackBar** when the submit button is pressed.

---

## How the App Works

1. **App Initialization**
    - The app starts by running the `MyApp` widget, which sets up the `MaterialApp` with the title *"Activity 6: Form and Input Fields"*.
    - The main screen of the app is the `FormScreen` widget, which contains the form and its functionality.

2. **Form Structure**
    - Inside the `FormScreen`, a `Form` widget is created with a global key (`_formKey`) to manage form validation.
    - The form includes three input fields built using `TextFormField`:
        - **Name Field** — accepts plain text.
        - **Age Field** — uses a number keyboard (`TextInputType.number`).
        - **Email Field** — uses an email keyboard (`TextInputType.emailAddress`).

3. **Input Controllers**
    - Each text field is linked to a controller (`_nameController`, `_ageController`, `_emailController`) that retrieves the user’s input.

4. **Submit Button and Validation**
    - An **ElevatedButton** is provided for submission.
    - When clicked:
        - The app retrieves the text from each controller.
        - If any field is empty, a red `SnackBar` appears saying *“Please fill out all fields.”*
        - If all fields are filled, a green `SnackBar` displays the entered **Name**, **Age**, and **Email**.

5. **User Feedback**
    - The use of `SnackBar` provides immediate and clear feedback without leaving the screen, making it user-friendly and interactive.

---

## Key Concepts Demonstrated
- Use of **TextFormField** for user input.
- Managing user input with **TextEditingController**.
- Form validation and feedback using **SnackBar**.
- Structuring widgets within a **Form** for data entry.

---

- Developed by: Janlee Estoy
- Course: Computer Engineering
- Activity: 6 Form and Input Fields

