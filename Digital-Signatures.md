# Introduction 

A digital signature is an authenticated and encrypted electronic stamp for digital information.
It verifies that what has been signed originated from the signer and has not been changed.

In Excel you can add a digital signature in the following way:
![image](https://github.com/user-attachments/assets/5b2f2c38-94ce-4a68-b2d2-0313ad072295)
![InvisibleDigitalSignatureExcel](https://github.com/user-attachments/assets/92b80d10-49d5-479f-9d0a-6b6f59ee591b)

# Epplus Example

As of Epplus 8.0 You can also add a Digital Signature in Epplus via the workbook. To add a minimal digital signature you, [much like when signing VBA](https://github.com/EPPlusSoftware/EPPlus/wiki/VBA#sign-your-vba-code) must supply a `X509Certificate2` to sign with.

In code, it can be as simple as:
```
```