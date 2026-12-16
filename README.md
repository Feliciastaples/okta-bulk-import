# Okta Labs: Bulk Import, Groups, Salesforce SSO, User Lifecycle, Group Rules, and MFA

## Goal
Import fictional users (Hey Arnold characters) for a made-up
organization, P.S. 118 Digital, into an Okta trial org, organize them
into groups by department, use those groups to give users
single sign-on (SAML) access to Salesforce, walk users through
the joiner, mover, and leaver lifecycle, automate group membership
with group rules, and enforce phishing-resistant multi-factor
authentication (MFA) for Sales users accessing Salesforce.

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

## Part 6: MFA Enrollment and Authentication Policies

The previous labs established who should have access to Salesforce
through group membership. This lab adds another layer of security
by controlling how Sales users must authenticate before accessing
the application.

### Authenticator Enrollment Policy

Went to Security > Authenticators > Enrollment and created
a policy named Sales - MFA Enrollment Policy, assigned
specifically to the Sales group.

Configured Okta Verify as a required authenticator with
no enrollment grace period.

![Sales authenticator enrollment policy](screenshots/51-mfa-sales-enrollment-policy.png)

Created and activated a rule named Sales - Mandatory MFA
Enrollment to enforce the enrollment requirements.

![Sales mandatory enrollment rule](screenshots/52-mfa-sales-enrollment-rule.png)

### Application Authentication Policy

Went to Security > Authentication Policies > App sign-in and
created a dedicated authentication policy named
Salesforce - MFA Authentication Policy.

![Salesforce authentication policy](screenshots/53-mfa-salesforce-auth-policy.png)

Created a sign-in rule named Sales - Require MFA with the
following settings:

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

The Sales rule is evaluated before the default catch-all rule.
The rule requires a password and an additional phishing-resistant
factor, such as Okta Verify FastPass or a FIDO2 WebAuthn passkey.

![Sales MFA rule](screenshots/54-mfa-salesforce-auth-rule.png)

Assigned the Salesforce application to the custom authentication
policy.

![Salesforce policy assignment](screenshots/55-mfa-salesforce-app-assignment.png)

### Test User: Rhonda Lloyd

Used Rhonda from Part 3 to test the new authentication policy.
She already had Salesforce access through her Sales group
membership and had previously enrolled in Okta Verify.

Signed in as Rhonda through the Okta End-User Dashboard and
launched Salesforce.

The System Log showed that the Sales - Require MFA rule was
evaluated and returned a CHALLENGE outcome.

![MFA policy challenge](screenshots/56-mfa-policy-challenge-logs.png)

After completing authentication, the System Log recorded
successful MFA and Salesforce SSO events.

![Successful MFA and SSO](screenshots/57-mfa-authentication-success-logs.png)

### System Log Analysis

Expanded the Target section of the successful MFA event to
inspect Rhonda's identity, authenticator enrollment details,
authentication method, and verified security properties.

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

The authenticator enrollment details confirmed three verified
security properties:

| Verified property | Meaning |
|---|---|
| DEVICE_BOUND | Credential is bound to the enrolled device |
| PHISHING_RESISTANT | Authentication is resistant to phishing attacks |
| HARDWARE_PROTECTED | Authentication credential is protected by device hardware |

![FastPass verification](screenshots/58-mfa-fastpass-verification.png)

### Authentication Event Timeline

Reviewed the System Log to reconstruct the authentication
sequence and verify that the custom policy was evaluated
before Salesforce access was granted.

| Time (System Log display) | Event | Outcome |
|---|---|---|
| 22:11:19 | SSO to Okta Dashboard | SUCCESS |
| 22:11:51 | Salesforce sign-on policy evaluation | CHALLENGE |
| 22:12:52 | Authentication via MFA using Okta Verify | SUCCESS |
| 22:12:53 | Verify user identity | SUCCESS |
| 22:12:53 | Salesforce single sign-on | SUCCESS |

The log also contained UNANSWERED MFA events. These were
reviewed alongside the successful authentication events
rather than being treated as evidence of a failed sign-in.

The successful MFA and Salesforce SSO events, together with
the observed Salesforce login, confirmed that the test user
completed authentication and gained application access.

### Finding: Enrollment vs. Authentication

Authenticator enrollment policies determine which authenticators
users must register. Application authentication policies determine
which authentication requirements users must satisfy before
accessing an application.

Requiring Okta Verify enrollment alone does not guarantee
phishing-resistant authentication because Okta Verify also
supports methods that are not phishing resistant.

The application authentication rule adds the phishing-resistant
possession factor requirement.

### Finding: Registered vs. Managed Devices

The expanded System Log showed that the MacBook used during
authentication was registered with Okta but was not managed.

This demonstrates that device registration and device management
are separate security concepts. A device can be registered
and used for FastPass authentication without being managed
by an endpoint management platform.

The configured application rule did not require a managed
device, so this device was able to satisfy the authentication
requirements.

### Results

- Configured a group-specific MFA enrollment policy for Sales users.
- Configured application-level MFA requirements for Salesforce.
- Required phishing-resistant authentication and user interaction.
- Configured separate password and additional authenticator
  re-authentication frequencies.
- Observed the custom Sales rule triggering an MFA challenge.
- Successfully authenticated using Okta FastPass.
- Verified device-bound, phishing-resistant, and hardware-protected
  authentication properties through the System Log.
- Reconstructed the authentication sequence using security events.
- Confirmed successful Salesforce SSO following MFA authentication.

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
  find the right user in this configuration.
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
- Authenticator enrollment policies and application authentication
  policies serve different purposes.
- Okta Verify enrollment alone does not guarantee phishing-resistant
  authentication.
- Application authentication rules are evaluated in priority order.
- Password and additional authenticator re-authentication frequencies
  can be configured separately.
- The System Log can distinguish between authentication challenges,
  successful MFA events, and successful application SSO.
- Expanded System Log events provide authentication methods, device
  information, network context, and verified security properties.
- A registered device is not necessarily a managed device.
- FastPass authentication can provide device-bound,
  phishing-resistant, and hardware-protected credentials.
- Individual authentication events should be correlated with
  surrounding events before drawing conclusions about an incident.

## Next
- Risk-Based Authentication and Adaptive MFA
- Delegated Administration and Role-Based Access Control (RBAC)
- Account Recovery and Authenticator Reset
- Session Management and Global Session Policies
- Access Revocation and Identity Security Auditing
