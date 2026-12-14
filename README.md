# Okta Labs: Bulk Import, Groups, Salesforce SSO, User Lifecycle, and Group Rules

## Goal
Import 9 fictional users (Hey Arnold characters) for a made-up
organization, P.S. 118 Digital, into an Okta trial org, organize them
into groups by department, use those groups to give users
single sign-on (SAML) access to Salesforce, walk a user through
the joiner, mover, and leaver lifecycle, and automate group membership
with group rules.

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
own; that is what group rules automate (see Part 5).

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

## Part 5: Group Rules
The mover test in Part 4 showed that changing a department does not
change group membership when groups are assigned by hand. Group rules
fix that by assigning users to groups from their `department`
attribute, so a profile edit is enough to move someone.

### Rules
Created one rule per group:

| Rule | Condition | Assigns to |
|---|---|---|
| Dept-Support | `user.department == "Support"` | Support |
| Dept-Sales | department equals `Sales` | Sales |
| Dept-IT | department equals `IT` | IT |
| Dept-Security | department equals `Security` | Security |

Dept-Support was written in Okta Expression Language and Dept-Sales
with the basic condition builder. For a single-attribute match the two
produce the same rule. Rules are saved as inactive, so each one had to
be activated. I used Preview on the rule form to confirm Dept-Support
matched Olga before saving.

![Dept-Support rule (Expression Language)](screenshots/38-grouprules-Support-OEL.png)
![Dept-Sales rule (basic condition)](screenshots/39-grouprules-Sales-basic_condition.png)
![All four rules active](screenshots/40-grouprules-rules-list-active.png)

### Finding: manual memberships are not rule-managed
I tried the rules on Olga first. The System Log showed her Support
membership had been added by hand, and no rule event appeared after
activation, because the rule found her already in the group. When I
removed her from Support manually, the Dept-Support rule did not add
her back, which matches the note on the rule form that a rule will not
add users to a group they have been manually removed from. Olga was
the wrong test subject, so I used a new user.

### Test user: Ernie Potts
Imported Ernie from [ernie_potts.csv](ernie_potts.csv) with
`department` set to Support and no manual group assignment. His
Support membership appeared on its own, labeled "Managed by
Dept-Support", and the log lists Okta System as the actor. The rule
fired while he was still staged.

![CSV import](screenshots/41-grouprules-ernie-csv-import.png)
![Rule-managed membership](screenshots/42-grouprules-ernie-groups-rule-managed.png)
![Rule actor in the log](screenshots/43-grouprules-ernie-logs-rule-actor.png)

I then activated him:

![Activated](screenshots/44-grouprules-ernie-activated.png)

### Mover: Support to Sales
Changed Ernie's department from Support to Sales. One profile edit by
an admin was followed, in the same second, by Okta System adding him
to Sales, removing him from Support, and assigning Salesforce. The
Salesforce access came from the Sales group assignment from Part 3, so
it shows as a group assignment, not an individual one.

![Profile after](screenshots/45-grouprules-ernie-profile-after.png)
![Groups after](screenshots/46-grouprules-ernie-groups-after.png)
![Salesforce assigned through the group](screenshots/47-grouprules-ernie-salesforce-group-assigned.png)
![Mover log](screenshots/48-grouprules-ernie-logs-mover.png)

### Mover: Sales back to Support
Changed the department back to Support. Okta System added him to
Support, removed him from Sales, and removed his Salesforce
assignment, with no manual action.

![Salesforce removed automatically](screenshots/49a-grouprules-ernie-salesforce-removed-automatically.png)
![App removed automatically](screenshots/49b-grouprules-ernie-app-removed-automatically.png)
![Assigned](screenshots/49c-grouprules-ernie-assigned.png)
![Revert log](screenshots/50-grouprules-ernie-logs-revert.png)

### Results
- Group membership and app access now follow the department attribute
  in both directions with a single profile edit.
- The log shows Okta System as the actor on every group and app change
  after the edit, so nothing was done by hand.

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
  groups are assigned manually. Group rules automate it.
- A group rule only manages memberships it created. A manual
  membership is left alone, and a manual removal stops the rule from
  re-adding the user.
- Rule matching is an exact string comparison, so capitalization
  matters, and Preview on the rule form catches mismatches before
  activation.
- Rules run asynchronously. The UI can lag by a minute or more, so
  refresh before concluding a rule failed.
- The System Log shows who changed what and when, which made it easy
  to find where the extra access came from and to confirm that the
  rules, not an admin, made each change.

## Next
- Okta MFA policy
- Microsoft Entra ID tenant setup and conditional access