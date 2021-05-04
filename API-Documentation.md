## API Routes

### Notebooks:
- A logged in user can update, create, delete, and view their notebooks.
  - POST api/notebooks

  - GET api/notebooks/<int:notebookId>
  - PUT api/notebooks/<int:notebookId>
  - DELETE api/notebooks/<int:notebookId>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

### Notes:
- A logged in user can update, create, delete, and view their notes.
  - POST api/notes

  - GET api/notes/<int:noteId>
  - GET api/notebooks/<int:notebookId>/notes

  - PUT api/notes/<int:noteId>
  - DELETE api/notes/<int:noteId>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

### Resources:
- A logged in user can update, create, delete, and view their libraries.
  - POST api/libraries

  - GET api/resource
  - PUT api/resource/<int:resourceId>
  - DELETE api/resource/<int:resourceId>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;


