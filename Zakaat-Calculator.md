**Author - Sajdah Al Razi**

### What is it?

A Zakat calculator that helps Muslims calculate their obligatory charity based on various assets and liabilities.

### What does it do?  

* Creates a shortcode [zakat_calculator] that displays the calculator on any page
* Calculates Zakat based on a comprehensive wealth assessment (including personal and business assets)
* Uses a static Silver price to determine the *Nisab threshold
* Provides results showing if the user has reached the Nisab threshold
* Has an admin settings page to configure the calculator parameters

### Security measures:

### 
1. ABSPATH Check: Checks for the defined ABSPATH constant, which prevents direct access to the plugin file. This ensures it can only be executed through the WordPress environment.
2. Nonce Verification: Implements WordPress nonces (number used once) to prevent CSRF attacks. They’re created when the form is generated, and verified when the form is submitted.

### Snippets
<img width="1278" alt="image" src="https://github.com/user-attachments/assets/94577035-cd4a-42fa-a755-639e8d209301" />

### Asset calculator

<img width="614" alt="image" src="https://github.com/user-attachments/assets/f388a845-4ea3-4bce-86fb-3e99cf84eec5" />

### Business asset calculator

<img width="704" alt="image" src="https://github.com/user-attachments/assets/cb9988bb-aeba-4df4-b16d-e0cec00c4132" />

### Liability calculator

<img width="632" alt="image" src="https://github.com/user-attachments/assets/23a6b848-0f68-43d2-bdb3-cb26e42c9c4f" />

### Results

<img width="642" alt="image" src="https://github.com/user-attachments/assets/f02d5b2a-def4-4cdc-9f02-da93870d558c" />

