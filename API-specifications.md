# API specifications

## Resources

**Note:** Any resource or part of a resource that requires auth is marked with \*.

- User\*
    - Name
    - Note briefs (sorted in : owned by user, shared with user, fav'd)
    - Tags (tags found the notes)
- Tag\*
    - Name
    - Number of notes
- Note
    - Brief
        - Owner\* (user)
        - Public (boolean)
        - ReadOnly\* (boolean)
        - _Sharers_\* (users, has meaning when public = false)
        - Tags\* (list of strings)
        - Fav'd\* (boolean)
    - Content\*

## API endpoints

### `/api/user/`

`GET /api/user/` => Returns the User resource of the connected user

`POST /api/user/favorites/ (noteId)` => Adds a note to the connected user's favorites

`DELETE /api/user/favorites/ (noteId)` => Removes a note from the connected user's favorites


### `/api/tags/`

`GET /api/tags/` => Returns the Tag resources for each tag the connected user should see

**Note:** Tags are generated from the notes content, so there are no create, update, or delete methods

### `/api/note/`

`GET /api/note/{id}/` => Returns the Note Content resource of the note with matching id, granted the connected user has access to it

`POST /api/note/ (public, readOnly, sharedWith, content)` => Creates new note with given parameters

`UPDATE /api/note/{id}/ (public, readOnly, sharedWith)` => Updates the given note with the given parameters

`PATCH /api/note/{id}/ (diff)` => Updates the note content according to the given diff

`DELETE /api/note/{id}/` => Deletes the given note, granted the connected user owns the note