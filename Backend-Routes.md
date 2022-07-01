## Session

Log In
  * POST /api/session
Log Out
  * DELETE /api/session

## Users

Sign Up
  * Post /api/users

## Notebooks

Get all notebooks belong to the user
  * GET /api/notebooks/user/id
Get all notes belong to the notebook
  * GET /api/notebooks/:id/notes
Get one notebook 
  * GET /api/notebooks/notebook/:id
Create notebook
  * POST /api/notebooks
Update notebook
  * PUT /api/notebooks/:id
Delete notebook
  * DELETE /api/notebooks/:id

## Notes
Get all notes belong to the user
  * GET /api/notes/user/:id
Get one note
  * GET /api/notes/:id
Create a new note
  * POST /api/notes
Update a note
  * PUT /api/notes/:id
Delete a note
  * DELETE /api/notes/note/:id