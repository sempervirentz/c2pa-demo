[README.md](https://github.com/user-attachments/files/23017967/README.md)
# C2PA / Content Credentials Demo Image

This repository hosts a public image used to demonstrate the **Content Authenticity Initiative (CAI)** and **C2PA Verify Tool**.

## 🔍 What this is
The image in this repository can be verified using the official **Content Credentials Verify** site:  
👉 [https://verify.contentauthenticity.org](https://verify.contentauthenticity.org)

You can directly load the image into the verification tool with this link:  
```
https://verify.contentauthenticity.org?source=https://raw.githubusercontent.com/sempervirentz/c2pa-demo/main/content-credentials-test.png
```

## 💡 Purpose
The goal of this repository is to provide a **simple public example** for testing and demonstrating how the C2PA Verify Tool works — without needing to host files yourself or modify any server configuration.

This setup works because **GitHub’s raw file delivery** includes the required  
`Access-Control-Allow-Origin: *` header, allowing browser-based CORS requests.

## 🧩 Notes
- The hosted image may or may not contain embedded C2PA metadata — it’s primarily intended to test URL-based verification.
- You can fork this repository and replace the image with your own C2PA-signed file.
- To learn more about C2PA and the Content Authenticity Initiative:
  - [https://contentauthenticity.org](https://contentauthenticity.org)
  - [https://c2pa.org](https://c2pa.org)
  - [https://opensource.contentauthenticity.org/docs/verify/](https://opensource.contentauthenticity.org/docs/verify/)

---

⭐ **Tip:** Use this as a quick, working example when teaching, presenting, or debugging C2PA verification.
