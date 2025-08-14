# 🔍 Browser Extension Security Audit

## 📌 Objective
To review, analyze, and manage all installed browser extensions in **Google Chrome** to enhance browser security and performance. This includes identifying unused or suspicious extensions, checking permissions, reviewing ratings, and removing potentially harmful add-ons.

---

## 🛠 Tools Used
- **Google Chrome**
- Chrome Web Store
- Google Search (for reputation checks)

---

## 📂 Steps Performed

### **Step 1: Open Browser’s Extension Manager**
- **Method 1:** Menu → Extensions → Manage Extensions.
- **Method 2:** Directly enter `chrome://extensions/` in the address bar.

**Screenshot:**
https://github.com/tanishac23/browser-extension-security-audit/blob/main/MenuPath_toExtension.png

---

### **Step 2: Review All Installed Extensions**
- Checked all installed extensions (7 total initially).
- Verified the name, developer, permissions, and last updated date for each extension.

**Screenshot:**
-https://github.com/tanishac23/browser-extension-security-audit/blob/main/MyExtensions.png

---

### **Step 3: Check Permissions & Reviews for Each Extension**
- **Actions Taken:**
  - Opened the **Details** page for each extension.
  - Reviewed permissions (special focus on high-risk permissions like “Read and change all your data on all websites”).
  - Checked the extension's Chrome Web Store page for:
    - Ratings
    - User reviews
    - Last updated date
  - Searched online for security concerns.

**Example Findings:**

| Extension Name             | Permissions Summary                             | Reviews / Reputation                  | Action   |
|----------------------------|-------------------------------------------------|----------------------------------------|----------|
| Free VPN for Chrome        | Read/change all website data                    | Mixed reviews, kept for testing/demo   | **Kept** |
| Grammarly for Chrome       | Access to text input fields                     | Positive reviews, not needed           | Removed  |
| Google Translate           | Access to webpage content for translation       | Positive reviews, not needed           | Removed  |
| uBlock Origin              | Block ads, modify page content                  | Trusted, but not required              | Removed  |
| Dark Reader                | Change appearance of all websites               | Good reviews, not required             | Removed  |
| ColorZilla                 | Read page colors, eyedropper                    | Good reviews, not required             | Removed  |
| Web Timer (example)        | Track website usage                             | Not needed                             | Removed  |

**Screenshots:**
- https://github.com/tanishac23/browser-extension-security-audit/blob/main/Colorzilla_Details.png
- https://github.com/tanishac23/browser-extension-security-audit/blob/main/Colorzilla_Reviews.png
- https://github.com/tanishac23/browser-extension-security-audit/blob/main/DarkReader_Details.png
- https://github.com/tanishac23/browser-extension-security-audit/blob/main/VPNforChorme_Details.png
- https://github.com/tanishac23/browser-extension-security-audit/blob/main/VPNforChorme_Details.png
  
---

### **Step 4: Identify and Remove Suspicious/Unnecessary Extensions**
- Removed extensions that were unused, had poor reviews, or requested excessive permissions.
- Example reasons for removal:
  - Not in regular use
  - High-risk permissions
  - Negative user feedback

**Screenshot:**
- https://github.com/tanishac23/browser-extension-security-audit/blob/main/Removing_UnwantedEx.png
- https://github.com/tanishac23/browser-extension-security-audit/blob/main/After_RemovalUnwantedExtension.png
  
---

### **Step 5: Restart Browser & Check Performance**
- Restarted Chrome to apply changes.
- Observed improved loading speed and reduced memory usage.

---

## 📊 Outcome
- **Before Cleanup:** 7 extensions installed.
- **After Cleanup:** 1 extensions installed.
- **Result:** Reduced security risks, improved browser performance, and better awareness of extension permissions.

---

## 📖 Awareness: How Malicious Extensions Can Harm Users
- **Track browsing history** without user knowledge.
- **Steal sensitive data** like passwords and payment info.
- **Inject ads or malicious scripts** into websites.
- **Redirect traffic** to phishing or scam sites.

---

## ✅ Final Note
Regularly auditing and removing unused extensions is a simple yet effective step towards maintaining **browser security** and **online privacy**.
