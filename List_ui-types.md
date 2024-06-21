There are different list_ui types in ActiveScaffold, some may be useful for some column types only. The list ui types may use options from column’s options hash (conf.columns[:xxx].options = {...}), or an options hash set next to the type (conf.columns[:xxx].list_ui = :yyy, {...}).

## Basic types

### :boolean

It displays True or False (translated), when the value is a Boolean. If the value is nil, and `include_blank` is set in the ui options (or column options if ui options are not defined), it will display that value, otherwise will display what is set for empty field in `config.list.empty_field_text`. When the value is not nil, it actually uses `format_column_value` helper to format the value.

```rb
conf.columns[:approved].list_ui = :boolean, {include_blank: 'Not Set'}
```

It's the default list_ui (because inherits from form_ui) for boolean type columns which can be null since v2.4+, previously default for all boolean type columns.

### :checkbox

It displays a disabled checkbox. If inplace edit is enabled, the checkbox won't be disabled, allowing to change the value in the list.

```rb
conf.columns[:approved].list_ui = :checkbox
conf.columns[:approved].inplace_edit = true
```

It's the default list_ui (because inherits from form_ui) for boolean type columns which can't be null since v2.4+.

### :fulltext

It's useful to change the default list_ui of columns with text type, to display the whole content.

### :month

### :percentage

### :telephone

### :text

It's used automatically in columns with text type, it displays text truncated to 50 chars in length, but it can be changed with `:truncate` in the ui options hash (or Column#options hash).

### :week