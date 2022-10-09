The following are the current features that are required.

## Admin

### Login

The login would be shared between the sites therefore the session would have to be set across the wildcarded domain.

### Many to Many relationship For Admins

The relationship between site and admin should be a many to many relationship to allow multiple users to manage a given site (such as Bob and Alice managing PHP and Alice and Tom managing python)

### Many to Many relationship For Contributors

The relationship between site and contributors should be a many to many relationship to allow multiple users to contribute to a given site (such as Bob and Alice contributing to PHP and Alice and Tom contributing to python)

## Site

### Available Widgets

The following are the current planned widgets

* Function/Class details
* Blog/Article
* Opensource project focus (to highlight interesting open source projects related to the site content)
* Developer Biography

### Widget configuration

A widget can be assigned a specific day on a 1-1 basis. The content of the widget would have custom content for a given day that it would be active.

The assigned widget for a day can be overridden so for example if Monday is usually an Open source profile it can be over ridden to be a different widget for that week.

#### Widget Display

In the event that a widget is not configured for the day, the previous days widget would be displayed (or at least the widget for the last day configured)

#### Admin/Contributors

Admin and contributors would be able to edit content by specifying the date in the calendar and clicking edit on the page.

#### Non Admin/Contributor users and guests

Non contributiong members and guests would only be able to see content using the calendar for the current day and previous days, any future days the content would have a coming soon type message or maybe a countdown.

### Non Main Content Widgets

The following widgets could be side bar content

* Advertising (targetted only, i.e. only related services for example ide's, learning sites)
* Calendar
* Related content
* Podcasts