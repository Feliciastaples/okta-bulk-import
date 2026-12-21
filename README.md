# Okta Labs: Bulk Import, Groups, Salesforce SSO, User Lifecycle, Group Rules, MFA, Delegated Admin, and Session Management

## Goal
Import fictional users (Hey Arnold characters) for a fictional
company, P.S. 118 Digital, into an Okta trial org and put them in
groups by department. Use the groups to give users single sign-on
(SAML) access to Salesforce, walk a user through the joiner, mover,
and leaver lifecycle, and automate group membership with group rules.
Then require phishing-resistant multi-factor authentication (MFA) for
Sales users in Salesforce, set up delegated admin access with a
custom role, and shorten the session length for Sales users with a
global session policy.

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
Connected Okta to a Salesforce Developer Edition org so members of the
Sales group can sign in to Salesforce through Okta.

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
   given user by user.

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
Signed in to Okta as Rhonda. The Salesforce tile showed up on her
dashboard because she is in the Sales group.

![Okta dashboard](screenshots/24e-okta-end-user-dashboard.png)

Clicking the tile signed her into Salesforce as herself with no
separate Salesforce login:

![SSO success](screenshots/25-salesforce-sso-success.png)

## Part 4: User Lifecycle (Joiner, Mover, Leaver)
Took a consultant, Olga Pataki, through the full account lifecycle to
see how access follows group membership.

### Joiner
Okta free orgs only let manually added users have an email domain that
matches the org creator's, so adding Olga with the Add person form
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
swapping her group membership. Groups were assigned by hand, so
changing the department field did not move her between groups on its
own. Group rules do that (see Part 5).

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
Activated Olga, then deactivated her account (instead of deleting it)
to show the offboarding state:

![Active](screenshots/34-lifecycle-olga-active.png)
![Deactivate](screenshots/35-lifecycle-olga-deactivate.png)
![Deactivated](screenshots/36-lifecycle-olga-deactivated.png)
![Deactivation log](screenshots/37-lifecycle-olga-log.png)

## Part 5: Group Rules
The mover test in Part 4 showed that changing a department does not
change group membership when groups are assigned by hand. Group rules
fix that by putting users in groups based on their `department`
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
give the same rule. Rules are saved as inactive, so each one had to be
activated. I used Preview on the rule form to confirm Dept-Support
matched Olga before saving.

![Dept-Support rule (Expression Language)](screenshots/38-grouprules-Support-OEL.png)
![Dept-Sales rule (basic condition)](screenshots/39-grouprules-Sales-basic_condition.png)
![All four rules active](screenshots/40-grouprules-rules-list-active.png)

### Finding: manual memberships are not rule-managed
I tried the rules on Olga first. The System Log showed her Support
membership had been added by hand, and no rule event showed up after
activation because the rule found her already in the group. When I
removed her from Support manually, the Dept-Support rule did not add
her back. This matches the note on the rule form that a rule will not
add users to a group they were manually removed from. Olga was the
wrong test subject, so I used a new user.

### Test user: Ernie Potts
Imported Ernie from [ernie_potts.csv](ernie_potts.csv) with
`department` set to Support and no manual group assignment. His
Support membership showed up on its own, labeled "Managed by
Dept-Support", and the log lists Okta System as the actor. The rule
fired while he was still staged.

![CSV import](screenshots/41-grouprules-ernie-csv-import.png)
![Rule-managed membership](screenshots/42-grouprules-ernie-groups-rule-managed.png)
![Rule actor in the log](screenshots/43-grouprules-ernie-logs-rule-actor.png)

Then activated him:

![Activated](screenshots/44-grouprules-ernie-activated.png)

### Mover: Support to Sales
Changed Ernie's department from Support to Sales. After one profile
edit by an admin, Okta System added him to Sales, removed him from
Support, and assigned Salesforce, all in the same second. The
Salesforce access came from the Sales group assignment from Part 3, so
it shows as a group assignment and not an individual one.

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
  in both directions with one profile edit.
- The log shows Okta System as the actor on every group and app change
  after the edit, so nothing was done by hand.

## Part 6: MFA Enrollment and Authentication Policies
The earlier parts controlled who gets Salesforce access through group
membership. This part controls how Sales users have to sign in to get
to it.

### Authenticator Enrollment Policy
Went to Security > Authenticators > Enrollment and created a policy
named Sales - MFA Enrollment Policy for the Sales group. Okta Verify is
required, with no enrollment grace period.

![Sales authenticator enrollment policy](screenshots/51-mfa-sales-enrollment-policy.png)

Created and activated a rule named Sales - Mandatory MFA Enrollment.

![Sales mandatory enrollment rule](screenshots/52-mfa-sales-enrollment-rule.png)

### Application Authentication Policy
Went to Security > Authentication Policies > App sign-in and created a
policy named Salesforce - MFA Authentication Policy.

![Salesforce authentication policy](screenshots/53-mfa-salesforce-auth-policy.png)

Created a sign-in rule named Sales - Require MFA with these settings:

| Setting | Configuration |
|---|---|
| Rule name | Sales - Require MFA |
| Priority | 1 |
| Group membership | Sales |
| Access | Allowed after successful authentication |
| Authentication | Password + another factor |
| Phishing resistant | Required |
| User interaction | Required |
| Password re-authentication | Every 1 day |
| Other authenticator re-authentication | Every 1 hour |
| Status | Enabled |

The Sales rule runs before the default catch-all rule. It needs a
password plus a phishing-resistant factor, like Okta Verify FastPass
or a FIDO2 WebAuthn passkey.

![Sales MFA rule](screenshots/54-mfa-salesforce-auth-rule.png)

Assigned the Salesforce app to this policy.

![Salesforce policy assignment](screenshots/55-mfa-salesforce-app-assignment.png)

### Test User: Rhonda Lloyd
Tested with Rhonda from Part 3. She already had Salesforce through the
Sales group and had enrolled in Okta Verify.

Signed in as Rhonda on the Okta dashboard and launched Salesforce. The
System Log showed the Sales - Require MFA rule was evaluated and
returned a CHALLENGE.

![MFA policy challenge](screenshots/56-mfa-policy-challenge-logs.png)

After she finished MFA, the log showed a successful MFA event and a
successful Salesforce SSO event.

![Successful MFA and SSO](screenshots/57-mfa-authentication-success-logs.png)

### System Log Analysis
Opened the successful MFA event and expanded the Target section to look
at Rhonda's authentication details.

![Expanded System Log event - FastPass authentication details](screenshots/58-mfa-fastpass-verification.png)

| Log field | Value |
|---|---|
| Event type | `user.authentication.auth_via_mfa` |
| Outcome | SUCCESS |
| Severity | INFO |
| Authenticator | Okta Verify |
| Method | FastPass |
| Operating system | macOS |
| Device registered | True |
| Device managed | False |
| Binding method | LOOPBACK |
| Factor | SIGNED_NONCE |
| Key type | PROOF_OF_POSSESSION |

The enrollment details showed three verified properties:

| Verified property | Meaning |
|---|---|
| DEVICE_BOUND | Credential is tied to the enrolled device |
| PHISHING_RESISTANT | Sign-in resists phishing |
| HARDWARE_PROTECTED | Credential is protected by device hardware |

### Authentication Event Timeline
Put the log events in order to confirm the policy was checked before
Salesforce access was given:

| Time (System Log display) | Event | Outcome |
|---|---|---|
| 22:11:19 | SSO to Okta Dashboard | SUCCESS |
| 22:11:51 | Salesforce sign-on policy evaluation | CHALLENGE |
| 22:12:52 | Authentication via MFA using Okta Verify | SUCCESS |
| 22:12:53 | Verify user identity | SUCCESS |
| 22:12:53 | Salesforce single sign-on | SUCCESS |

The log also had some UNANSWERED MFA events. I read them alongside the
successful events and did not treat them as a failed sign-in. The
successful MFA and Salesforce SSO events match the Salesforce login I
saw work.

### Finding: Enrollment vs. Authentication
Enrollment policies decide which authenticators users have to set up.
Application authentication policies decide what users have to do to
sign in to an app. Requiring Okta Verify enrollment does not make
sign-in phishing resistant, because Okta Verify also has methods that
are not. The app rule is what adds the phishing-resistant requirement.

### Finding: Registered vs. Managed Devices
The log showed the MacBook was registered with Okta but not managed.
These are different things. A device can be registered and used for
FastPass without being managed by an endpoint management tool. My rule
did not require a managed device, so this one met the requirements.

### Results
- Set up an MFA enrollment policy for Sales users.
- Set up an MFA requirement for Salesforce with phishing-resistant
  authentication and separate re-authentication times for the password
  and other authenticators.
- Saw the Sales rule trigger an MFA challenge.
- Signed in with Okta FastPass and confirmed in the log that it was
  device-bound, phishing-resistant, and hardware-protected.
- Used the log events to confirm the MFA step happened before
  Salesforce SSO.

## Part 7: Delegated Administration and RBAC
Gave a help desk user the ability to reset passwords and unlock
accounts for Sales users only, without making him a broad admin. This
used a custom admin role, a resource set, and a group to hold the
assignment.

### Setup

| Item | Name | What it does |
|---|---|---|
| Custom role | Sales Help Desk | Sets what the admin can do |
| Resource set | Sales Users | Limits the role to the Sales group and its users |
| Admin group | Sales Help Desk Admins | Holds the role assignment |
| Delegate | Gerald Johanssen | Support user, only member of the admin group |
| In-scope user | Rhonda Lloyd | Sales user, used for the positive test |
| Out-of-scope user | Ernie Potts | In Support after Part 5, used for the negative test |

### Step 1: Custom role
Went to Security > Administrators > Roles > Create new role and made a
role named Sales Help Desk with only the permissions a help desk needs:

| Category | Permission |
|---|---|
| User permissions | Unlock users |
| User permissions | View users and their details |
| User permissions | Reset users' passwords |
| Group permissions | View groups and their details |

No permissions for editing profiles, managing groups, apps, or
policies.

![Sales Help Desk role permissions](screenshots/59-rbac-custom-role-permissions.png)

### Step 2: Resource set
Went to the Resources tab and made a resource set named Sales Users.

| Setting | Configuration |
|---|---|
| Resource set name | Sales Users |
| Resource: Users | Sales |
| Resource: Groups | Sales |

Left out the other resource types (Applications, Workflows, Hooks,
Authorization servers, Identity and Access Management) because the
role has no permissions for them.

![Sales Users resource set](screenshots/60-rbac-resource-set.png)

### Step 3: Admin group
Went to Directory > Groups > Add group and made Sales Help Desk Admins,
then added Gerald as the only member. I used a group so access can be
added or removed by changing membership.

![Sales Help Desk Admins group](screenshots/61-rbac-admin-group.png)

### Step 4: Assign the role to the group
Went to Security > Administrators > Admins > Add administrator and
picked the group, the role, and the resource set:

| Setting | Configuration |
|---|---|
| Admin | Sales Help Desk Admins (group) |
| Role | Sales Help Desk |
| Resource set | Sales Users |

Gerald now shows in the Admins tab with the Sales Help Desk role. The
group icon next to his name means he gets it through the group, not
directly.

![Gerald's inherited role assignment](screenshots/62-rbac-binding.png)

### Problem: resource set missing from the dropdown
When making the assignment, the Resource set dropdown only listed the
built-in Workflows Resource Set. My Sales Users set was not saved yet.
Adding resources in the side panel does not save the set, so I had to
click Create on the set itself. After that it showed up. The Workflows
Resource Set is built in and can't be used with a custom role.

### Step 5: Test as the delegate
Signed in as Gerald in a private browser window.

| Test | Expected | Result |
|---|---|---|
| Reset password for Rhonda Lloyd (Sales) | Allowed | Worked. Okta showed "Password reset. User is now in one-time password mode." |
| Find Ernie Potts (Support) | Not visible | Ernie was not in Gerald's user list, and searching the Sales group for him returned no results |
| Edit the Sales group | Blocked | Okta showed "You don't have permission to edit this group" and Assign people was disabled |
| View Sales group members | Allowed (read-only) | Gerald could see the three Sales members |

Positive test, Rhonda's profile after the reset:

![Delegate password reset succeeded](screenshots/63a-rbac-delegate-success.png)

Gerald's People list showed 4 users: himself and the three Sales users,
not the whole org.

![Delegate scoped user list](screenshots/63-rbac-delegate-scoped-user-list.png)

The Sales group page is read-only for Gerald:

![Sales group read-only for delegate](screenshots/64-rbac-delegate-group-read-only.png)

![Edit blocked for delegate](screenshots/63b-rbac-delegate-edit-blocked.png)

Searching the Sales group for Ernie, who moved to Support in Part 5,
returns nothing:

![Ernie not found in Sales group](screenshots/64a-rbac-delegate-ernie-not-found.png)

### Step 6: Audit trail
Went to Reports > System Log and found the password reset event. It
shows Gerald Johanssen as the actor, Rhonda Lloyd as the target, and
SUCCESS.

![System Log password reset event](screenshots/65-rbac-system-log.png)

Then requested the Admin role assignments report from Reports >
Reports > Administrator reports. Okta emails this report instead of
showing it on screen. It shows how Gerald got the access:

| Field | Value |
|---|---|
| Resource set | Sales Users |
| Role | Sales Help Desk |
| Admin | Gerald Johanssen |
| Role assigned to | group: Sales Help Desk Admins |

The report times are in UTC, so they can differ from the local times in
the System Log.

![Admin role assignments report](screenshots/66-rbac-assignment-report.png)

### Step 7: Revoke access
Went to Security > Administrators > Admins, switched View by assignee
to Groups, and deleted the admin assignment for Sales Help Desk Admins.
Gerald disappeared from the Admins list. After signing out and back in,
he landed on the regular end-user My Apps dashboard with no Admin
Console access.

![Delete confirmation for the group's admin assignment](screenshots/67-rbac-binding-removed.png)
![Delegate access revoked](screenshots/68-rbac-delegate-access-revoked.png)

### Results
- Gerald could reset passwords, unlock accounts, and view the Sales
  group, and nothing else.
- He could not edit the Sales group.
- Ernie was out of Gerald's view because he left the Sales group in
  Part 5. I did not change the role or resource set for that.
- The System Log and the assignment report show who did what and how
  the access was given.
- Removing the group's assignment removed Gerald's admin access.
- Not tested: reset and unlock for the two Staged Sales users (Harold
  and Sid), and removing one member from the admin group.

## Part 8: Session Management and Global Session Policies
Global session policies control how long an Okta session lasts after
sign-in. This lab gave one group a much shorter session than everyone
else and tested that it was enforced.

### Baseline
The Default Policy applies to Everyone, and its Default Rule allows a
maximum idle time of 2 hours and a session lifetime of 1 day, with
cookies not persisting across browser sessions. I left it unchanged
because it also covers admin sign-in.

![Default policy](screenshots/69-sessions-default-policy.png)
![Default rule settings](screenshots/70-sessions-default-rule-settings.png)

### Policy for the Sales group
Group scoping is set on the policy, not on the rule. A rule added to
the Default Policy has no group condition and would have applied to
everyone, so I created a separate policy assigned to the Sales group
with one rule. The idle time can be set in minutes, hours, or days.

| Setting | Default Policy | Sales-Session-Policy |
|---|---|---|
| Assigned to | Everyone | Sales |
| Maximum idle time | 2 hours | 5 minutes |
| Maximum session lifetime | 1 day | 30 minutes |
| Cookies persist across browser sessions | Disabled | Disabled |

Policies are evaluated top to bottom, so the Sales policy has to sit
above the Default Policy. It is priority 1 and the Default Policy is
priority 2.

![Idle time units](screenshots/71-sessions-idle-time-units.png)
![Sales rule, conditions](screenshots/72-sessions-sales-rule-settings.png)
![Sales rule, session settings](screenshots/72a-sessions-sales-rule-settings.png)
![Policy order](screenshots/73-sessions-policy-order.png)

### Test
Signed in as Rhonda Lloyd (Sales) in an incognito window and left the
tab untouched. She signed in at about 6:55 PM, and the dashboard was
open at 6:57 PM. At 7:02 PM the tab showed the sign-in page again, so
her session had ended by about 6 minutes after sign-in, consistent
with the 5-minute idle limit.

![Signed in](screenshots/74-sessions-rhonda-signed-in.png)
![Signed out after idle timeout](screenshots/75-sessions-idle-timeout.png)

### Limits of this test
- The System Log shows the sign-in but no event for the idle expiry,
  so the timeout is shown by the screenshots and timestamps, not by a
  log entry.
- I didn't test the browser-close behavior or compare against an admin
  session, so I'm claiming only that the Sales policy ended Rhonda's
  idle session.
- The Okta Verify prompt at sign-in comes from an authentication
  policy, not from the session policy. The Sales session rule has MFA
  set to Not required.

## What I Learned
- Okta's CSV import accepted standard profile attributes (including
  department and organization) with no errors.
- I left users staged because activation would send emails to
  example.com addresses, and the free trial caps active users at 10.
- Salesforce requires My Domain before SAML SSO can be used.
- Salesforce would not accept Okta's metadata URL directly (it only
  fetches from registered remote sites), so the metadata had to be
  handled another way.
- Assigning an app to a group is what makes the tile show up for each
  member, which is the basis for access by department.
- The Okta username has to match the Salesforce username for SSO to
  find the right user in this configuration.
- A direct app assignment survives group changes, so a mover can keep
  old access. Assigning apps only through groups avoids this.
- Changing a user's department does not change their groups when
  groups are assigned manually. Group rules automate it.
- A group rule only manages memberships it created. A manual
  membership is left alone, and a manual removal stops the rule from
  adding the user back.
- Rule matching is an exact string comparison, so capitalization
  matters, and Preview on the rule form catches mismatches before
  activation.
- Rules run asynchronously. The UI can lag by a minute or more, so
  refresh before deciding a rule failed.
- The System Log shows who changed what and when, which made it easy
  to find where extra access came from and to confirm that the rules,
  not an admin, made each change.
- Enrollment policies and application authentication policies do
  different jobs.
- Okta Verify enrollment alone does not guarantee phishing-resistant
  sign-in.
- Application sign-in rules run in priority order.
- Password and other authenticator re-authentication times can be set
  separately.
- The System Log shows challenges, successful MFA, and successful app
  SSO as separate events.
- Expanded log events show the authentication method, device info, and
  verified security properties.
- A registered device is not always a managed device.
- FastPass gives device-bound, phishing-resistant, and
  hardware-protected sign-in.
- Look at the events around the one you care about before drawing
  conclusions.
- A custom admin role only has the permissions picked for it, and a
  resource set limits what it applies to. Neither does anything until
  they are assigned to an admin.
- Assigning the role to a group means admin access follows group
  membership.
- A delegate's reach follows group membership. Ernie dropped out of
  Gerald's view as soon as he left Sales.
- A resource set has to be saved on its own page before it shows up
  when assigning a role.
- A role assigned through a group can't be edited from the user's row.
  It has to be changed from the Groups view.
- The admin role assignments report is emailed, not shown on screen.
- Session timeouts are scoped on the policy, not the rule, so a
  group-specific session needs its own policy assigned to that group.
- Global session policies are evaluated in order, and the Default
  Policy is the catch-all, so a custom policy has to sit above it.
- An idle-timeout expiry isn't written to the System Log, so the
  evidence for it is the timestamps and screenshots.

## Next
- Microsoft Entra ID tenant setup and conditional access
- Linux administration labs