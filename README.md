# Okta Bulk User Import

## Goal
Import 9 fictional users (Hey Arnold characters) for a made-up
organization, P.S. 118 Digital, into an Okta trial org using a CSV file.

## Steps
1. Prepared a CSV with firstName, lastName, email, login, department,
   and organization columns: [OKTA-PS118users.csv](OKTA-PS118users.csv)

   ![CSV file](screenshots/01-csv-file.png)

2. Checked the People list before importing (10 existing test users).

   ![Before import](screenshots/02-people-before-import.png)

3. Went to Directory > People > More actions > Import users from CSV
   and uploaded the file. Okta parsed it successfully.

   ![Upload parsed](screenshots/03-csv-upload-parsed.png)

4. Left "Automatically activate new users" unchecked, then imported.

   ![Import results](screenshots/04-import-results.png)

## Results
- 9 new users imported, 0 errors
- Users were created in Staged status

![After import](screenshots/05-people-after-import.png)

Profile fields mapped correctly, including department and organization:

![Profile identity](screenshots/06-profile-identity.png)
![Organization and department](screenshots/07-profile-org-department.png)

## What I Learned
- Okta's CSV import accepted standard profile attributes (including
  department and organization) with no errors.
- I left users staged because activation would send emails to
  example.com addresses, and the free trial caps active users at 10.

## Next
- Create groups (IT, Support, Security, Sales) and assign users by department