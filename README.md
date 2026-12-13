# Okta Labs: Bulk Import, Groups, Salesforce SSO, and User Lifecycle

## Goal
Import 9 fictional users (Hey Arnold characters) for a made-up
organization, P.S. 118 Digital, into an Okta trial org, organize them
into groups by department, use those groups to give users
single sign-on (SAML) access to Salesforce, and walk a user through
the joiner, mover, and leaver lifecycle.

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

## Part 3: Salesforce SSO (SAML 2.0)
Connected Okta to a Salesforce Developer Edition org so that members
of the Sales group can sign in to Salesforce through Okta.

1. **Salesforce side:** confirmed My Domain was deployed (required for
   SAML SSO).

   ![My Domain](screenshots/16-salesforce-my-domain.png)

2. **Okta side:** added the Salesforce app from the Okta app catalog
   and filled in the general settings.

   ![Okta app catalog](screenshots/17-okta-app-catalog.png)
   ![Okta app settings](screenshots/18-okta-app-settings.png)

3. **Metadata exchange:** took the SAML metadata from the Okta app and
   used it to create a SAML Single Sign-On Setting in Salesforce.

   ![Okta SAML metadata](screenshots/19-okta-saml-metadata.png)
   ![Salesforce SAML config](screenshots/20-salesforce-saml-config.png)

4. **Endpoints:** copied the Login URL and Logout URL from the
   Salesforce SAML setting into the Okta app's advanced sign-on
   settings.

   ![Salesforce SAML endpoints](screenshots/21-salesforce-saml-endpoints.png)
   ![Okta advanced sign-on](screenshots/22-okta-advanced-sign-on.png)

5. **Salesforce login page:** set the new SAML setting as the
   Authentication Service on the My Domain login page.

   ![Salesforce authentication](screenshots/23-salesforce-authentication.png)

6. **Group-based access:** assigned the Sales group to the Okta
   Salesforce app, so access follows group membership instead of being
   granted user by user.

   ![Group assignment](screenshots/24-okta-group-app-assignment.png)

7. **Test user:** created Rhonda Lloyd in Salesforce as a Standard User
   with a username matching her Okta username.

   ![Salesforce test user](screenshots/24f-salesforce-test-user.png)

8. **Activation:** activated Rhonda in Okta, set her password, and
   enrolled Okta Verify on a phone.

   ![Pending activation](screenshots/24b-okta-pending-activation.png)
   ![User activated](screenshots/24c-okta-user-activated.png)
   ![Okta Verify enrollment](screenshots/24d-okta-verify-enrollment.png)

### Results
Signed in to Okta as Rhonda. The Salesforce tile appeared on her
dashboard because she is in the Sales group.

![Okta dashboard](screenshots/24e-okta-end-user-dashboard.png)

Clicking the tile signed her into Salesforce as herself with no
separate Salesforce login:

![SSO success](screenshots/25-salesforce-sso-success.png)

## Part 4: User Lifecycle (Joiner, Mover, Leaver)
Walked a consultant, Olga Pataki, through the full account lifecycle to
see how access follows group membership.

### Joiner
Okta free orgs only allow manually added users to have an email domain
matching the org creator's, so adding Olga through the Add person form
failed:

![Domain restriction](screenshots/27-lifecycle-domain-restriction.png)

CSV import accepted the example.com address (as in Part 1), so I
imported Olga from [olga_pataki.csv](olga_pataki.csv), added her to the
Sales group, and activated her. Her profile shows the Sales department
and P.S. 118 Digital as the organization:

![Olga profile](screenshots/28-lifecycle-olga-profile.png)
![Olga profile, continued](screenshots/28a-lifecycle-olga-profile.png)

Her Applications tab showed Salesforce:

![Sales access](screenshots/29-lifecycle-olga-sales-access.png)

### Mover
Moved Olga from Sales to Support by changing her department and
swapping her group membership. Because groups were assigned manually,
changing the department field did not move her between groups on its
own; that is what group rules would automate.

![Department change](screenshots/30-lifecycle-olga-department-change.png)
![Groups after move](screenshots/31-lifecycle-olga-groups-after-move.png)

After the move, Salesforce was still assigned to her. The System Log
showed why: an "Add user to application membership" event had assigned
Salesforce to her directly, separate from the Sales group, so leaving
Sales did not remove it.

![System log](screenshots/32a-lifecycle-olga-logs.png)

I removed the direct assignment, and her Applications tab no longer
listed Salesforce:

![Access removed](screenshots/33-lifecycle-olga-access-removed.png)

### Leaver
Activated Olga, then deactivated her account (rather than deleting it)
to show the offboarding state:

![Active](screenshots/34-lifecycle-olga-active.png)
![Deactivate](screenshots/35-lifecycle-olga-deactivate.png)
![Deactivated](screenshots/36-lifecycle-olga-deactivated.png)
![Deactivation log](screenshots/37-lifecycle-olga-log.png)

## What I Learned
- Okta's CSV import accepted standard profile attributes (including
  department and organization) with no errors.
- I left users staged because activation would send emails to
  example.com addresses, and the free trial caps active users at 10.
- Salesforce requires My Domain before SAML SSO can be used.
- Salesforce would not accept Okta's metadata URL directly (it only
  fetches from registered remote sites), so the metadata had to be
  handled another way.
- Assigning an app to a group is what makes the tile appear for each
  member, which is the basis for access by department.
- The Okta username has to match the Salesforce username for SSO to
  find the right user.
- A direct app assignment survives group changes, so a mover can keep
  old access. Assigning apps only through groups avoids this.
- Changing a user's department does not change their groups when
  groups are assigned manually. Group rules would automate it.
- The System Log shows who changed what and when, which made it easy
  to find where the extra access came from.

## Next
- Group rules (automatic group membership from the department attribute)
- Okta MFA policy
- Microsoft Entra ID tenant setup and conditional access