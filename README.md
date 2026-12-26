# USR Manufacturing Internship — Week 1 (`INT-26-L4VAVK`)

**Intern:** Damisetti Satya Thanoj  
**Track:** USR Manufacturing (12 Weeks, USR Academy)

## Week 1: Set-up and Tour — Evidence & Findings

- **Screenshot:**

![Work Email Error](week1_usrinfo_signup_error.png)

- **Screen Recording:** [week1_usrinfo_recording.mp4](week1_usrinfo_recording.mp4)

### Key Finding / Bug Report
When opening `https://apps.usrinfo.tech/signup?utm_source=internship` and entering a personal Gmail address, the form displays a red **"Not sent"** error:

> *"Please use your company email, for example you@yourcompany.com. Personal email addresses such as Gmail or Yahoo cannot start a company account. No company email yet? Request access and we will reply within one working day."*

Students typically do not have a corporate email domain, so this creates an onboarding barrier unless SSO (`Continue with Google` / `Microsoft` / `LinkedIn`) is clearly highlighted or a direct **Student Access** button is shown inside the alert.
