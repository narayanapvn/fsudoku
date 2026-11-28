FOREST SUDOKU - LEGAL WEBSITE PACKAGE
=====================================

Files
-----
index.html                 Home page (forest theme)
privacy-policy.html        Privacy Policy URL
terms-and-conditions.html  Terms & Conditions URL
delete-account.html        Account / Data Deletion URL
style.css                  Shared forest theme styles

How to host it free (pick one)
------------------------------
1. GitHub Pages: create a repo, upload all files, Settings > Pages > Deploy from branch (main / root).
   URLs will be https://<username>.github.io/<repo>/privacy-policy.html etc.
2. Netlify Drop: drag the unzipped folder to https://app.netlify.com/drop
3. Cloudflare Pages or Firebase Hosting also work.

Google Play Console - where to paste the URLs
---------------------------------------------
- Privacy policy:  App content > Privacy policy        -> .../privacy-policy.html
- Data deletion:   App content > Data safety > "Delete account / data" URL -> .../delete-account.html
  (Forest Sudoku has no accounts; the page explains this and how to delete data.)
- Terms & Conditions: add to your store listing / website; Play does not require a separate field.

Data safety form hints (confirm against your final build)
---------------------------------------------------------
- Data collected: Device or other IDs (Advertising ID) - shared with Google AdMob for advertising.
- Also commonly declared for AdMob: approximate location (IP-derived), app interactions, diagnostics.
- No account creation. Data is not sold. Encrypted in transit: yes.
- Ads: the app contains ads = Yes.
- Target audience: 13+ / general audience (do NOT select under-13 unless you adopt Families policy).
- Manifest should include permission: com.google.android.gms.permission.AD_ID

Before you publish
------------------
- Set USE_TEST_ADS = false in AdManager.kt.
- Replace "Governing law: India" in terms-and-conditions.html if you prefer another jurisdiction.
- These pages are a template based on your app's description, not legal advice.
  Have a lawyer review them if you want full legal certainty.

Support: itspvn4@gmail.com
Developer: https://parsha.is-a.dev/
