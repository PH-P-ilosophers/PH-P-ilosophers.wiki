## Description

This purpose of this section is to document the purpose and full functionality of each of the student made custom plugins.



## Hadith Reminders 
**Author - Jared De Four**

The Hadith reminders plugin fetches daily hadith reminders from an [online API service](https://hadithapi.com/). 



## Zakaat Calculator
**Author - Sajdah Al Razi**

### What is it?

A Zakat calculator that helps Muslims calculate their obligatory charity based on various assets and liabilities.

### What does it do?  

* Creates a shortcode [zakat_calculator] that displays the calculator on any page
* Calculates Zakat based on a comprehensive wealth assessment (including personal and business assets)
* Fetches gold prices (using an api) to determine the *Nisab threshold
* Provides results showing if the user has reached the Nisab threshold
* Has an admin settings page to configure the calculator parameters

### Security measures:

## Prayer Times

**Author - Mark Lessey**

### Description

This plugin first fetches data from an [online API service](https://aladhan.com/prayer-times-api) that provides data on the different prayer times during a given day. When this is done, a new prayer times page is generated and the information is displayed there using a template inside the plugin. The Location of the user was intended to be a variable parameter, but the location of Port Of Spain is used since the geographical area of the country is sufficient for this cause. The prayer times appear dynamically for day, which is displayed in the prayer times page. 

### 
1. ABSPATH Check: Checks for the defined ABSPATH constant, which prevents direct access to the plugin file. This ensures it can only be executed through the WordPress environment.
2. Nonce Verification: Implements WordPress nonces (number used once) to prevent CSRF attacks. They’re created when the form is generated, and verified when the form is submitted.
