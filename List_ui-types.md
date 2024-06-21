There are different list_ui types in ActiveScaffold, some may be useful for some column types only. The list ui types may use options from column’s options hash (conf.columns[:xxx].options = {...}), or an options hash set next to the type (conf.columns[:xxx].list_ui = :yyy, {...}).

When no list_ui is set, and no form_ui, or the form_ui is not available as list_ui (active_scaffold_column_<list_ui> helper), then `format_column_value` helper is used to format the value. 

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

Formats a date using I18n.l with `format: :year_month`, which uses the translation in `date.formats.year_month`, defined in ActiveScaffold locale files. It's the same as leaving list_ui empty, and set `format: :year_month` in Column#options hash, but it's useful to have it so using `form_ui = :month` doesn't require to set `:format` in Column#options hash.

### :percentage

It displays the value as a [jquery-ui slider](https://jqueryui.com/slider/), with the as_slider helper, which displays a `<span>` tag with class `as-slider` and `data-slider-` attributes with the slider options.

These options can be used, under `:slider` key:
* min_method: with the name of a method in the model to get the minimum value, then it's passed to slider in data-slider-min attribute.
* max_method: with the name of a method in the model to get the maximum value, then it's passed to slider in data-slider-max attribute.
* disabled: to render slider as readonly.
* any option accepted by jQueryUI slider.

```rb
conf.columns[:score].list_ui = :slider, {slider: {disabled: true, min: 0, max: 10}}
```

### :telephone

It renders as a link with `tel:` URL, the text of the link is formatted as a number with `number_to_phone` rails helper, unless `:format` option is set to false.

```rb
conf.columns[:phone].list_ui = :telephone, {format: false} # rails doesn't know how to format spanish phone numbers, only US phone numbers
```

### :text

It's used automatically in columns with text type, it displays text truncated to 50 chars in length, but it can be changed with `:truncate` in the ui options hash (or Column#options hash).

### :week

Formats a date using I18n.l with `format: :week`, which uses the translation in `date.formats.week`, defined in ActiveScaffold locale files. It's the same as leaving list_ui empty, and set `format: :week` in Column#options hash, but it's useful to have it so using `form_ui = :week` doesn't require to set `:format` in Column#options hash.