This page presents the architecture of the bug tracker.

## Built using
To check the list of frameworks/libraries/tools used to build the app check [here](https://github.com/SamNzo/Bug-tracker-VariaMos#built-using).

## Architecture
The app is built using the **Model View Controller (MVC)** pattern.

This pattern is mainly composed of four components: routes, models, views and controllers.

**Routes**

Each route is associated with a controller – more specifically, a certain function within a controller. When a URL is entered, the app attempts to find a route matching it and the HTTP request method (get, post, put, patch, delete).

**Controllers**

Within the controller action, two main things typically occur: the models are used to retrieve all of the necessary data from a database; and that data is passed to a view, which renders the requested page. The data retrieved via the models is generally added to a data structure (like an array), and that structure is what’s sent to the view. Here the models are in the **entity** folder.

**Views**

In the view, that structure of data is accessed and the information contained within is used to render the HTML content of the page the user ultimately sees in their browser.

Making all these components independent makes modifying the app easier as changes do not affect the entire model. It can be maintained easily because of separation of concern. In the same time many developers can work on it at a time.

<img src="https://github.com/SamNzo/Bug-tracker-VariaMos/blob/master/screenshots/mvc.png">

## Database model
The database management system is **PostgreSQL**.
The database model is composed of five tables: one for bugs, one for notes, one for users, one for assignments and one for invitation codes.

The following diagram shows their respective rows and how they are linked.
<img src="https://github.com/SamNzo/Bug-tracker-VariaMos/blob/master/screenshots/database.png">

## Github REST API
The synchronization of the app with Github is done through the [Github REST API](https://docs.github.com/en/rest).

Whenever an issue is added/updated on the app, a request is made to the API and the corresponding action is done in [Github Issues](https://docs.github.com/en/issues/tracking-your-work-with-issues/about-issues).

<img src="https://raw.githubusercontent.com/SamNzo/Bug-tracker-VariaMos/master/screenshots/api_diagram.svg">

The following diagram shows an example of what happens when an issue is created on the app **or** on Github.

<img src="https://raw.githubusercontent.com/SamNzo/Bug-tracker-VariaMos/master/screenshots/api_example.svg">

The same process happens when closing, re-opening, updating, assigning or deleting an issue and when posting, editing or removing a note.

The synchronization is only made possible by the **personal access token** of the owner of the VariaMos repository **(the scope has to be set to repo)**.


