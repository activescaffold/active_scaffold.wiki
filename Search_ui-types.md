There are different search_ui types in ActiveScaffold, used in field search form, some may be useful for some column types only. The search ui types may use options from column's options hash (`conf.columns[:xxx].options = {...}`), or an options hash set next to the type (`conf.columns[:xxx].search_ui = :yyy, {...}`). If no search_ui is set, it will use the value from form_ui, using the options set with form_ui assignment, or column's options hash if no options were set with the form_ui.

## Basic types

### :boolean

It renders a select box with `true` and `false` options. It will have `- select-` option to avoid adding search on the column. If the column can be null, will have `Null` option (or the label set in options[:include_blank]).

![image](https://github.com/activescaffold/active_scaffold/assets/20515/97263d05-388d-4d67-bf26-98f99b04784a)

![image](https://github.com/activescaffold/active_scaffold/assets/20515/62349273-6ed0-4e5d-81a2-25a153ae1cfd)

```rb
conf.columns[:approved].form_ui = :boolean, {include_blank: 'Not Set'}
```

![image](https://github.com/activescaffold/active_scaffold/assets/20515/466c9c8d-ed86-4d8f-a642-57e39ab887f8)

### :checkbox

It renders the same as `:boolean` in the search form, as a checkbox doesn't allow to choose if searching by that column or not.

### :decimal

It renders a select box with comparator operators, returned by `active_scaffold_search_range_comparator_options` helper: `=`, `>=`, `<=`, `>`, `<`, `!=`, `between`. It will include `Null` and `Not Null` if the column can be null.

![image](https://github.com/activescaffold/active_scaffold/assets/20515/a7521666-a035-43e9-9f62-d9c5ff596326)

The helper `active_scaffold_search_range_comparator_options` can be overrided to change the operators available, as explained for `:string` search ui.

When the operator `between` is selected, 2 fields are displayed to find values between 2 strings. When `null` or `not null` operators are selected, no number field is displayed. The number fields will have step attribute set to `any`, to accept decimal, but it can be changed in the options hash when setting search_ui or `column.options`, and `min` and `max` options are supported too.

It's aliased as `:float` too.

### :integer

It renders a select box with comparator operators, returned by `active_scaffold_search_range_comparator_options` helper: `=`, `>=`, `<=`, `>`, `<`, `!=`, `between`. It will include `Null` and `Not Null` if the column can be null.

![image](https://github.com/activescaffold/active_scaffold/assets/20515/a7521666-a035-43e9-9f62-d9c5ff596326)

The helper `active_scaffold_search_range_comparator_options` can be overrided to change the operators available, as explained for `:string` search ui.

When the operator `between` is selected, 2 fields are displayed to find values between 2 strings. When `null` or `not null` operators are selected, no number field is displayed. The number fields will have step attribute set to `1`, to accept only integers, but it can be changed in the options hash when setting search_ui or `column.options`, and `min` and `max` options are supported too.

### :null

It renders a select box with `Null` and `Not Null` options to search if the column is null or not.

```rb
conf.columns[:birthday].search_ui = :null
```

![image](https://github.com/activescaffold/active_scaffold/assets/20515/01514970-024e-46d6-ac97-13f55fb98fa1)

### :string

String columns will use this search_ui by default, if form_ui and search_ui is nil. If the form_ui is changed, and want to use the default search_ui for string columns, set `search_ui` to `:string`.

It renders a select box with comparator operators, returned by `active_scaffold_search_range_comparator_options` helper: `contains`, `begins with`, `ends with`, `doesn't contain`, `doesn't begin with`, `doesn't end with`, `=`, `>=`, `<=`, `>`, `<`, `!=`, `between`. It will include `Null` and `Not Null` if the column can be null.

![image](https://github.com/activescaffold/active_scaffold/assets/20515/43fd8d86-5dd3-4161-bc8b-6611dbd80604)

The helper `active_scaffold_search_range_comparator_options` can be overrided to change the operators available:

```ruby
  def active_scaffold_search_range_comparator_options(column, ui_options: column.options)
    if active_scaffold_search_range_string?(column)
      valid = ActiveScaffold::Finder::STRING_COMPARATORS.values + ['=', '!=']
      super.select { |_, op| op.in? valid }
    else
      super
    end
  end
```

When the operator `between` is selected, 2 fields are displayed to find values between 2 strings. When `null` or `not null` operators are selected, no text field is displayed.