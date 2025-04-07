## Description

This purpose of this section is to document the purpose and full functionality of each of the student made custom plugins.

**Security Measures**

### 
1. ABSPATH Check: Checks for the defined ABSPATH constant, which prevents direct access to the plugin file. This ensures it can only be executed through the WordPress environment.
2. Nonce Verification: Implements WordPress nonces (number used once) to prevent CSRF attacks. They’re created when the form is generated, and verified when the form is submitted.
