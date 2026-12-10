# Okta Bulk User Import and Groups

## Goal
Import 9 fictional users (Hey Arnold characters) for a made-up
organization, P.S. 118 Digital, into an Okta trial org using a CSV file,
then organize them into groups by department.

## Part 1: Bulk User Import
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

### Results
- 9 new users imported, 0 errors
- Users were created in Staged status

![After import](screenshots/05-people-after-import.png)

Profile fields mapped correctly, including department and organization:

![Profile identity](screenshots/06-profile-identity.png)
![Organization and department](screenshots/07-profile-org-department.png)

## Part 2: Groups
Created four groups to match the departments in the CSV: IT, Support,
Security, and Sales.

1. Opened Directory > Groups before adding anything.

   ![Groups before](screenshots/08-groups-before.png)

2. Used Add group to create each group with a short description.

   ![Add group](screenshots/09-add-group.png)
   ![Group added](screenshots/10-group-added.png)

3. Confirmed all four groups exist.

   ![Groups created](screenshots/11-groups-created.png)

4. Assigned users to each group manually by department:

| Group | Members |
|---|---|
| IT | Arnold Shortman |
| Support | Gerald Johanssen, Eugene Horowitz |
| Security | Phoebe Heyerdahl, Helga Pataki, Stinky Peterson |
| Sales | Rhonda Lloyd, Harold Berman, Sid |

![IT group](screenshots/12-group-it.png)
![Support group](screenshots/13-group-support.png)
![Security group](screenshots/14-group-security.png)
![Sales group](screenshots/15-group-sales.png)

## What I Learned
- Okta's CSV import accepted standard profile attributes (including
  department and organization) with no errors.
- I left users staged because activation would send emails to
  example.com addresses, and the free trial caps active users at 10.
- Groups were assigned manually here. Groups are what later lets
  access to apps be granted by department instead of user by user.

## Next
- Okta + Salesforce SSO (SAML) with group-based app assignment
- MFA policy