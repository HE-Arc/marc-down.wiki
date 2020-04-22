# API specifications

## Resources

**Note:** Any resource or part of a resource that requires auth is marked with \*.

- User\*
    - `id` (number)
    - `name` (string)
    - `own_notes` (array of Note briefs)
    - `shared_notes` (array of Note briefs)
    - `favorites` (array of Note briefs)
    - `tags` (array of Tags)
- Tag\*
    - `id` (number)
    - `name` (string)
    - `count` (number) Number of note that have this tag
- Note
    - Brief
        - `id` (number)
        - `owner`\* (user)
        - `is_owner`\* (boolean)
        - `read_only`\* (boolean)
        - `public`\* (boolean)
        - `sharers`\* (users, has meaning when public = false)
        - `tags`\* (list of strings)
    - `content`\* (string)

## API endpoints
Note: queries to the endpoint must end with a `/`. E.g : `/api/user/favorites/3/`

### `/api/user/`

`GET /api/user/` - Get connected uesr
**Result** => `User`

`POST /api/user/favorites/` - Adds a note to the connected user's favorites

**Params**: `noteId` (number)

`DELETE /api/user/favorites/` - Removes a note from the connected user's favorites

**Params**: `noteId` (number)

### `/api/tags/`

`GET /api/tags/` => Returns the Tag resources for each tag the connected user should see

**Result**: Array of `Tag`

**Note**: Tags are generated from the notes content, so there are no create, update, or delete methods

### `/api/note/`

`GET /api/note/{id}/` - Returns the Note Content resource of the note with matching id, granted the connected user has access to it

**Result**: `Note`

`POST /api/note/` - Creates new note with given parameters. If parameters are not specified, values are not updated.

**Params**: `noteId` (number), `public` (bool), `readOnly` (bool), `sharedWith` (array of name), `content` (string) 

`UPDATE /api/note/{id}/` - Updates the given note with the given parameters

**Params**: `noteId` (number), `public` (bool), `readOnly` (bool), `sharedWith` (array of name)

`PATCH /api/note/{id}/` - Updates the note content according to the given diff

**Params**: `diff` (string)

`DELETE /api/note/{id}/` - Deletes the given note, granted the connected user owns the note
