This page presents the architecture of the bug tracker.

## Built using
To check the list of frameworks/libraries/tools used to build the app check [here](https://github.com/SamNzo/Bug-tracker-VariaMos#built-using).

## Architecture
The app is built using the Model View Controller (MVC) pattern.

<img src="https://github.com/SamNzo/Bug-tracker-VariaMos/blob/master/screenshots/mvc.png">

## Database model
The database management system is **PostgreSQL**.

<img src="https://github.com/SamNzo/Bug-tracker-VariaMos/blob/master/screenshots/database.png">

## Github REST API
The synchronization of the app with Github is done through the [Github REST API](https://docs.github.com/en/rest).

Whenever an issue is added/updated on the app, a request is made to the API and the corresponding action is done in [Github Issues](https://docs.github.com/en/issues/tracking-your-work-with-issues/about-issues).

<img src="https://github.com/SamNzo/Bug-tracker-VariaMos/blob/master/screenshots/api.png">

The following diagram shows an example of what happens when an issue is created on the app **or** on Github.

<img src="https://github.com/SamNzo/Bug-tracker-VariaMos/blob/master/screenshots/api example2.drawio.png">

The same process happens when closing, re-opening, updating, assigning or deleting an issue and when posting, editing or removing a note.

The synchronization is only made possible by the **personal access token** of the owner of the VariaMos repository **(the scope has to be set to repo)**.


