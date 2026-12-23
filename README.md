# Divine Public School, Balrampur (UP) — Main, Parents & Student Portal

Public multi-portal website ecosystem with **real interactive 3D elements (Three.js)** and unified Firebase backend (`chat-7c5d9`).

## Live Links
- **Main Website:** https://coderanand936941.github.io/divine-public-school-balrampur/
- **Parents Page (Inside Main Site):** https://coderanand936941.github.io/divine-public-school-balrampur/parents.html
- **Student Portal Website:** https://coderanand936941.github.io/divine-public-school-balrampur/student/
- **Separate Admin Website Repo:** https://github.com/coderanand936941/divine-public-school-balrampur-admin
- **Live Admin Website:** https://coderanand936941.github.io/divine-public-school-balrampur-admin/

## Shared Firebase Config & Unified Rules
Both repositories share the **exact same Firebase config (`chat-7c5d9`)** and **single unified `firestore.rules`**:
- Config File: `shared/firebase-config.js` (already pre-filled — used by `index.html`, `parents.html`, and `student/index.html`)
- Unified Rules File: `firestore.rules` (identical in both repositories)

### Quick Firebase Console Checklist
1. **Authentication → Sign-in method:** Enable **Email/Password** and **Google**.
2. **Authentication → Settings → Authorized domains:** Add `coderanand936941.github.io`.
3. **Firestore Database → Rules:** Paste `firestore.rules` and click **Publish**.
4. **Admin Access (Any Email Allowed):** Sign in on the Admin Website with **any email or Google account**, click **Copy UID**, and create a document at Firestore collection `admins` with Document ID = your UID (`role: "admin"`).
