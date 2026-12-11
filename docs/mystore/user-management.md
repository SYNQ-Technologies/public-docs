---
sidebar_position: 2
---

# User Management

## User Types
SYNQ provides different roles that control what each user can access: 
- Organization Administrator: Can edit organizational level settings and store level settings for any store in the organization.
- Location Administrator: Can edit store level settings for a single store.
- Employee: A frontline worker that can access apps, but cannot edit any settings.


## Manage Users
To manage the users of a location:
1. Sign into __MyStore__ as an Organization or Location Administrator.
2. Select __Manage Users__.

### Add a User
1. Sign into __MyStore__ as an Organization or Location Administrator.
2. Select __Manage Users__.
3. Click the __＋__ button at the top of the Users table to add a new user.
4. Select the desired __Role__.
5. Click __Continue__.
6. Select the desired login method:
   - __Microsoft account__ (single sign-on)
   - __Username and password__
   :::note
   The available login method options will depend on your organization's allowed login methods.
   :::
7. Click __Continue__.
8. Finish adding the user by following the steps for the login method you selected:
   - [Microsoft Account Users](#microsoft-account-users)
   - [Username and Password Users](#username-and-password-users)

#### Microsoft Account Users
1. Enter the user's Microsoft email address and press Enter.
   :::note
   You can add multiple users by pressing the __Add New__ button, or by supplying a comma separated list of emails.
   :::
2. Click __Continue__.
3. Verify the user information is correct.
4. Click __Create__.
5. The user is now able to sign in. On the login page they should select the __Sign in with Microsoft__ option.

#### Username and Password Users
1. Enter the following information:
   - Email
   - User Full Name
   - Password
   :::note
   This is only an initial password. Be sure to copy the initial password value to distribute it to your users.
   :::
2. Click __Continue__.
3. Verify the user information is correct.
4. Click __Create__.
5. The user is now able to sign in. On the login page they should enter their email and the initial password, and then they will be prompted to set a new password.

### Microsoft Accounts
The __Manage Users__ page provides a setting that allows users that sign in with Microsoft accounts to request access to your store location. When enabled, users can request access that must be approved by an Organization or Location Administrator.

### Approving Microsoft Account Access
To approve user access to a store location requested by a Microsoft account:
1. Sign into __MyStore__ as an Organization or Location Administrator.
2. Select __Manage Users__.
3. Click the __Your store has N Microsoft users who requested access...__ link.
4. For each user, verify the role to assign and click __Approve User__ or __Decline User__.

## Permissions
In addition to their role, you can explicitly grant a user permissions for specific features:
- __Dashboard Viewer__: Can view the [Call for Help Dashboard](../call-for-help/reporting.md), but can't see or edit any settings.
- __Radio Viewer__: Can view radio transcripts.
- __Radio Admin__: Can view radio transcripts and change radio settings.

### Assign Additional Permissions
To grant a user additional permissions:
1. Sign into __MyStore__ as an Organization or Location Administrator.
2. Select __Manage Users__.
3. Click the __Edit__ button of the desired user.
4. In the __Permission Groups__ section, toggle on each permission you want to grant, such as __Dashboard Viewer__.

## Password Reset
So long as a user has registered with a valid email address they are able to reset their own password. 
1. Sign into __MyStore__.
2. Click __Login__.
3. Click __Forgot password__.
4. Enter your email address (which is your username).
5. Click __Send Password Reset Link__.
6. Check your inbox for an email from `noreply@synqtech.com` that includes a password reset link.
   :::tip
   Check your junk email folder if the email does not arrive in your inbox.
   :::
7. Click the link in the email to complete the password reset.

## Email Preferences
To manage your email preferences:
1. Sign into __MyStore__.
2. Open the User menu by clicking the user icon on the top right of the page.
3. Click __Profile__.
4. Click the __Manage your Email Preferences__ link.
5. Toggle on/off the desired email notifications.

### Available Emails
The following email alerts and reports are available:
- New user(s) approved for your MyStore dashboard
- A new user has requested access to your store
- Weekly store report
- Weekly Call for Help report

## Service Accounts
Service accounts provide a means for other applications to access services. For example, the SYNQ Radio application uses a service account to claim Call for Help requests.

To create a service account:
1. Sign into __MyStore__ as an Organization or Location Administrator.
2. Select __Manage Users__.
3. Select the __Service Account__ role.
4. Click __Continue__.
5. Service accounts always authenticate using a Personal Access Token, so there are no authentication options to select. Click __Continue__.
6. Supply a __Full Name__ for the user.
7. Click __Continue__.
8. Click __Create__.

### Personal Access Tokens
To assign a Personal Access Token (PAT) to a Service Account user:
1. Sign into __MyStore__ as an Organization or Location Administrator.
2. Select __Manage Users__.
3. Click the __Edit__ button of the desired service account user.
4. In the __Personal Access Tokens__ section provide the following:
   - __Token Name__: A display name to help you remember the purpose/use of this token.
   - __Scopes__: Select the capabilities you want to grant this token.
5. Click __Generate Token__.
6. Copy the generated token value so you can use it in another application. This token is a credential so keep it secure.
:::important
This is the only chance you get to copy the token value. If you don't record it you will need to delete the token and generate a new one.
:::
