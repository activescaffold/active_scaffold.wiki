h2. action_group <small><em>global local</em></small>

Set this property so link is included in a group of links.

h2. formats 

Active scaffold supports html, js, json, yaml, and xml formats by default.  If you need to add another mime type for the delete action you can do it here.  The format is then added to the default formats.

h2. link <small><em>global local</em></small>

The action link used to tie the Create action to the List table.  Most likely, you'll use this to change the label for your link.

```rb
config.create.link.label = "Add a new user"
```

See [[API: Action Link]] for additional parameters for this link.

h2. refresh_list <small><em>global local</em></small>

Enable this property to refresh list after successful deletion with AJAX.
