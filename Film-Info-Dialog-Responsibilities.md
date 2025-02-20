# Responsibilities of the Film Details View
## Transition
The C# version is being replaced by the Django version.

On this page, we have started to indicate the differences.
This will probably lead to this page documenting the Django version, and another page listing features that are still unique in the C# version.

## Responsibility
### C# version
In the C# version, the sole responsibility of the Film Info Dialog is to display all the [film info](https://github.com/maar35/film-festival-planner/wiki/Film-Info) we have available.

### Django version
The [Django version](https://github.com/maar35/film-festival-planner/wiki/Django-Festival-Planner-Web-Project#django-festival-planner-project) is named Film Details View and has the same responsibilities as above.

Specifics of the details view:
- If the film is a combination program, links to the screened films are displayed on top of the page.
- If the film is screened in one or more combination programs, links to those programs are displayed on top of the page.
- The screenings of the film being detailed are displayed, with links to their place in the [Day Schema](https://github.com/maar35/film-festival-planner/wiki/Django-Festival-Planner-Web-Project#screenings).
- If the film is screened in one or more combination programs, the screenings of the programs are displayed.
- If the website has a list of metadata, it will be displayed in the detail view.
- Not all [film info](https://github.com/maar35/film-festival-planner/wiki/Film-Info) is available yet.


## Appearance C#
The Film Info "dialog" comes in two appearances.

### Modal dialog
Provides full functionality, including a list of the films screenings, which click pads linked to the representation in its day scheme.

### Sheet
From [Screening Info Dialog](https://github.com/maar35/film-festival-planner/wiki/Screening-Info-dialog-responsibilities), Film Info is displayed in a sheet.
A sheet can't have controls, these must be available in the calling dialog.