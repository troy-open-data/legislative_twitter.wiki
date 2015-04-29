Rails is a MVC (model-view-controller) framework, so it's easy to change the appearance of the app without messing with the model or controller code. For changing the overall theme, here is a basic tree of the files you'd be interested in:

```
.
├── app
│   ├── assets
│   │   ├── images
│   │   │   └── jquery-te.png
│   │   ├── javascripts
│   │   │   └── application.js.erb
│   │   └── stylesheets
│   │       ├── application.scss
│   │       ├── bills.scss
│   │       ├── foundation_and_overrides.scss
│   │       └── meetings.scss
│   └── views
│       ├── application
│       │   ├── _banner.html.erb
│       │   ├── _footer.html.erb
│       │   ├── _navbar.html.erb
│       │   ├── _notice.html.erb
│       │   ├── _sidenav.html.erb
│       │   └── _touch_icons.html.erb
│       └── layouts
│           └── application.html.erb
└── vendor (if something is conflicting with your code)
```

In particular:
* **app/assets/stylesheets/foundation_and_override.scss** contains the code to override Foundation defaults; it's easy to change colors or comment in/out modifications.
* **app/assets/stylesheets/application.scss** is for application-wide styles.
* **app/assets/javascripts/application.js.erb** is for application-wide js.

## Technologies

* Most of the styles use scss. CSS is valid SCSS, however, so feel free to write straight CSS despite the file extension.
* The views and js are interpreted with erb (embedded ruby); any time you see `<% code %>`, that is ruby. 

## Third-Party Tools

* Foundation for front-end framework
* jQuery datetimepicker for a calendar datetimepicker
* jQueryTE for a rich text editor input
* Geocomplete for selecting location
* Diffy to highlight differences in versions