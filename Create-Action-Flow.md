For new action, these methods are called in the following order:

1. `create_authorized_filter` called as before_action
   1. `create_authorized?` (or the method defined in conf.create.link.security_method if it's changed) is called to check the permisison. If this method returns false, `create_authorized_filter` will raise ActiveScaffold::ActionNotAllowed.
2. `new`
   1. `do_new` which uses `new_model` to setup the record used to render the create form. It will set the values from constraints if controller is embedded, and set the parent association if it's nested.
   2. `respond_to_action`, which will call the corresponding response method for new action and the requested format

`do_new` or `new_model` can be overrided, for example to set some default attributes in the form, `do_new` is only used in new action, while `new_model` is called from other actions too, such as create when form is submitted, field_search to render the form, to render create form when `always_show_create` is enabled, when changing a field in create form refreshes other field.

For the create action, when form is submitted, these methods are called in the following order:

1. `create_authorized_filter` called as before_action
   1. `create_authorized?` (or the method defined in conf.create.link.security_method if it's changed) is called to check the permisison. If this method returns false, `create_authorized_filter` will raise ActiveScaffold::ActionNotAllowed.
2. `create`
   1. `do_create` which accepts options hash, so it can be overrided and call super with the hash. `:attributes` key can be set in the options hash to use other attributes than params[:record].
      1. `new_model` will be called to create the record which will be saved. It must return an instance of the model, where the submitted values for active_scaffold_config.create.columns will be set.
      2. It will set the values from constraints if controller is embedded, and set the parent association if it's nested.
      3. `before_create_save` will be called, an empty model which can be overrided to set other values before creating the record.
      4. It will run validations in the model and its associations which have been set from the submitted params.
      5. `create_save` will be called, unless `:skip_save` is set in the options hash.
         1. It will do nothing if validation failed.
         2. It will save the record and its associations which have been set.
         3. `after_create_save` will be called, an empty model which can be overrided to do something after creating a record. 
   2. `respond_to_action`, which will call the corresponding response method for create action and the requested format

