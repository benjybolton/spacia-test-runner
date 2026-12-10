# Spacia Test Runner: tester one-pager

A Windows app that tests app.spacia.africa as a Host, B2C, B2B and SaaS user and e-mails you a report after every round. Setup takes about 15 minutes.

## 1. Before you start

Create your own 4 test accounts on app.spacia.africa: one each for "Host", "B2C", "B2B" and "SaaS". Don't share them with other testers.

Sign each one up with a "+" version of the test mailbox, for example `spaciatesting+yourname-host@gmail.com`. This lets the app read Spacia's e-mails.

You also need a Windows 10 or 11 PC that can stay on and plugged in.

## 2. Install

[Download](https://github.com/benjybolton/spacia-test-runner/releases/latest) and run the setup file. If Windows warns, choose **"More info" → "Run anyway"**, then choose **"Only for me"**.

## 3. Set up

1. **"Test mailbox":** enter the app password.
2. **"Test accounts":** enter each username and password.
3. **"Reports":** add your e-mail under **"Send reports to"**.

## 4. Run

1. Choose **"Continuous"**, tick all four accounts and all test groups, then press **"Start"**.
2. Keep the PC on. Closing the window keeps testing running in the system tray.

> **"Paid checks":** when the app beeps, enter the bank code or approve on your phone within 6 minutes.

## 5. Read the report

You get one e-mail after each round.

| Result | What to do |
| --- | --- |
| "Fail, New" | Try it by hand, then report it (step 6). |
| "Fail, seen before" | Add the date to the existing issue. |
| "Error" | Run that group again. Report it only if it fails twice. |
| Anything else | Nothing to do. |

## 6. Report a failure

Log it in the team's issue tracker with:

- **"Title":** check ID and what went wrong
- **"Account type"** and date and time
- **"Actual result"**, copied from the report
- **"Expected result"**
- **"Tried by hand?"** Same result, or worked
- **"Screenshot"** from the results folder
- **"How bad":** blocks customers, usable, or cosmetic

## Points of notice

- **"[AUTOTEST]" items** on the site (spaces, bookings, offers, buildings) are needed by the tests. Only remove them if a test failed to do so.
- **Test account passwords:** after changing one, update it in **"Settings → Test accounts"** and re-verify the account. Otherwise, verify your accounts there once a day.
