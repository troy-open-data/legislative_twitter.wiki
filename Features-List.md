# Features List
This page lists the added, changed, and removed features from the public releases of Legislative Twitter. 

At the moment, since the 1.0.0-alpha has not yet been released, the purpose of this page is to collect features as they are being developed. After the release of the 1.0.0-alpha, this wiki page will contain feature sets of each release.

***

## 1.0.0-alpha
Public should be able to search, view, and download legislation, agendas, and minutes; they should be able to see meetings, organizations, and status. Clerk should be able to easily generate agendas from legislation as well as perform any tasks needed to that legislation during the meetings.

### General Features
* Heroku build information and links to the edge/stable site now live in the footer
* Side and top navigation now include useful links
* "Admin" toggle helps users visualize the difference between pages for an admin and non-admin
* "Create new" menus in both the side and top navigation
* Links to the meetings, legislations, organizations, and statuses index pages

### Legislation
* **add: basic functionality** - Can create, edit, view, and archive legislation.
* add: legislation has a short title for display
* **add: versioning** - All updates to legislation are saved in the database. This allows the user to revert to previous versions of the legislation.
* **add: attachments** - Legislation can have many attachments <1megabyte and of the jpg, png, or pdf format.
* **add: pdf download** - Can download PDF report of the legislation with the option of with or without attachments.

### Meetings
* add: meetings can be created/edited/destroyed
* add: legislation can be added to a meeting via folios
* add: meetings can be started after the meeting start time, which allows taking notes, recording votes, and marking sponsors for each piece of legislation
* add: meeting details page shows pertinent details for a meeting, including meta-information (who, where, when) as well as legislation on the docket
* add: agendas and minutes can be viewed as an html page or downloaded as a pdf
* add: agendas and minutes can be marked as draft or approved, which changes how they appear on the page and on the PDF download

### Organizations
* add: organizations can be created/edited/destroyed
* add: meetings on the index page are grouped by organization

### Statuses
* add: statuses can be created/edited/destroyed