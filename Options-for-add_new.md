When used in `:select` form_ui, the value for `:add_new` may be a hash with different options:

* `:mode` which may be
  * `:subform` (default if no mode is set), the same as using `add_new: true`, will render a hidden subform.
  * `:popup` which will render a link to open a JS popup (with jquery ui dialog, or other JS library if `ActiveScaffold.open_popup` is overrided)
* `:types` for polymorphic belongs_to, it must be an array with the model names which will get the 'Create New' link when is selected in the foreign_type column.
* `:layout`, when using `:subform` mode, the layout for the subform can be set with this option, instead of using the layout set in subform.layout of the associated controller.
```rb
conf.columns[:skill_sub_discipline].form_ui = :select, {add_new: {mode: :popup, layout: :vertical}}
```
![layout example](https://github.com/activescaffold/active_scaffold/assets/20515/014de5de-6862-4dac-97d3-d11ba462fe16)
* `:hide_subgroups`, when using `:subform` mode, the column subgroups of the subform can be hidden. By default, subgroups are visible, with no link to hide, but with this option the subgroups will be hidden and there will be a link to show them.  
![subgroup hidden example](https://github.com/activescaffold/active_scaffold/assets/20515/0c7794de-e983-40bf-8f35-fac67426c570)
![subgroup visible example](https://github.com/activescaffold/active_scaffold/assets/20515/d1f01772-24ea-4f6f-8928-dfb6c66db7bf)
* `:add_new_text`, in both `:subform` and `:popup` modes, will have the text to display instead of 'Create New'. It may be a symbol to use translation in `:active_scaffold` scope, or a string to avoid translations.
* `:add_existing_text`, in `:subform` mode, will have the text to display instead of 'Add Existing', to hide the subform and show the field UI again. It may be a symbol to use translation in `:active_scaffold` scope, or a string to avoid translations.
* `:security_method`, in `:popup` mode.

## Helpers which can be overrided
`active_scaffold_new_record_url_options`, supporting class prefix, for `:popup` mode.

`active_scaffold_new_record_klass`, supporting class prefix, for both modes