# User
## Main menu
On the main page you can see the list of issues.

<img src="https://github.com/SamNzo/Bug-tracker-VariaMos/blob/master/screenshots/bugs menu.png">

## Create an issue
To create a new issue, click on the **Add bug** button.
You will see the following panel.

<img src="https://github.com/SamNzo/Bug-tracker-VariaMos/blob/master/screenshots/add bug.png">

**Mandatory fields**:

Enter a title, description and priority for your issue.

**Optional fields**:

You can select a category (question, enhancement, bug...) depending of what you want.

You can add an image/video file and a JSON file of your VariaMos project.

## Bug detail page
To see a detailed issue click on its name on the main page. It will open the specific page.

You can post notes here to communicate with other users/developers.

<img src="https://github.com/SamNzo/Bug-tracker-VariaMos/blob/master/screenshots/bug page.png">

## Settings
You can use the tracker without creating an account but if you want to be able to receive email notifications when someone replies to one of your messages you have to sign up.

<img src="https://github.com/SamNzo/Bug-tracker-VariaMos/blob/master/screenshots/signup.png">

The **email** field is optional.

Once you are connected you can change your password/email and turn on/off notifications in the **Settings** section on the upper right.

<img src="https://github.com/SamNzo/Bug-tracker-VariaMos/blob/master/screenshots/user setting.png">

# Admin
This section is about what admins can do with the app.

## Getting started
If you are a VariaMos developer you should read [this](https://github.com/SamNzo/Bug-tracker-VariaMos/blob/master/AdminsREADME.md).

## Issues management
Admins can update, close, re-open, delete and assign issues to other admins.
To do so, click on the actions dots on the right or on the respective buttons on the issue page.
<img src="https://github.com/SamNzo/Bug-tracker-VariaMos/blob/master/screenshots/issues management.png">
To see only issues that have been assigned to you, select the **myBugs** filter.

They also can delete any user's note.

Finally, they can download JSON files attached to an issue on its detailed page.

<img src="https://github.com/SamNzo/Bug-tracker-VariaMos/blob/master/screenshots/download.png">

## Admin management
The first admin has to be added by hand by setting the field **isAdmin** to **true** in the database (only for the first admin).

Admins can see the admin list, remove or grant admin privilege to other users.

To add an admin click on the **Add admin** button.
You will see the following panel giving you two options.

<img src="https://github.com/SamNzo/Bug-tracker-VariaMos/blob/master/screenshots/add admin options.png">

You can grant admin privileges to already existing user(s).

<img src="https://github.com/SamNzo/Bug-tracker-VariaMos/blob/master/screenshots/add admin.png">

Or you can invite someone who does not have an account.
To do so, enter their email adress and they will receive and invitation.
By signing up with the invitation link they will be granted admin privileges.

<img src="https://github.com/SamNzo/Bug-tracker-VariaMos/blob/master/screenshots/invite admin.png">

To see other admins click on the **View admins** button. Then you can remove permissions.

<img src="https://github.com/SamNzo/Bug-tracker-VariaMos/blob/master/screenshots/admin list.png">

## Settings
If admins have permissions on the VariaMos Github repository they can link their Github account with the tracker.
Once it is linked, if they are assigned an issue on the bug tracker it will also be assigned to them on Github and vice versa.

<img src="https://github.com/SamNzo/Bug-tracker-VariaMos/blob/master/screenshots/admin settings.png">

To verify the Github username; the **personal access token** field is required.
You can check [here](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token) if you don't know how to generate one.

