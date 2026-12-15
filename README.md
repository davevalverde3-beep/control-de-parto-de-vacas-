# control-de-parto-de-vacas-

Cattle and Calving Management

This website is designed to help manage the cattle on a farm. It allows you to record calvings, look up individual cows by their ear tag number, and receive an alert when 9 months have passed since a cow's last calving. It is tailored for farmers and farm workers who may not have much experience with technology; therefore, it features large text, large buttons, and simple, easy-to-understand language. It can be accessed via mobile phone or computer.

The website is available at: https://davevalverde3-beep.github.io/control-de-parto-de-vacas-/

What You Can Do

By entering an ear tag number, you can view a cow’s profile, which includes its breed, birth date, status, calving history, and an alert. The alert appears in green when there is still time remaining, and in red once 9 months have passed—displaying the time elapsed as a negative number (e.g., -35 days). You can also record calvings, assign ear tags to offspring, add or edit cow records, and upload or download data using an Excel file. The platform offers light mode, dark mode, and a large-text option.

Who Can Use It

Users log in with their Google accounts, and everyone sees the same farm data. The farm is created by the owner. Administrators can grant or revoke access, upload Excel files, and delete cow records. Members can look up information, record calvings, and add or edit cow records. To grant access, an administrator enters the person’s Google email address under the "More" tab.

How to Use It

Open the website and click "Sign in with Google." The first time you use it, the owner creates the farm and uploads an Excel file, or adds cows one by one via the "Register" tab. The tabs at the bottom are: "Search Cow," "Alerts," "Register," and "More." The Excel file must contain sheets labeled "Cows" ("Vacas") and "Calvings" ("Partos"). Please note that uploading an Excel file will overwrite all existing data, so it is recommended to download a backup copy beforehand. How it’s built

It consists of a single file, `index.html`, hosted via GitHub Pages. It uses Firebase for Google-based authentication and data storage, and the SheetJS library to read and create Excel files. To set up your own instance, you need to create a Firebase project, enable Google sign-in, set up a Firestore database, paste the configuration details into the `index.html` file, and add the page’s URL to the list of authorized domains.

Data for each farm is visible only to individuals whose email addresses have been added by an administrator.

I wasn’t sure whether you wanted this text to be shorter or longer than the previous version; this one falls somewhere in between. Let me know which you prefer, and I can adjust it accordingly.
