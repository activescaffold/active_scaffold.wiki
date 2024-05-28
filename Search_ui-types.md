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

### :null

It renders a select box with `Null` and `Not Null` options to search if the column is null or not.

```rb
conf.columns[:birthday].search_ui = :null
```

![image](https://github.com/activescaffold/active_scaffold/assets/20515/01514970-024e-46d6-ac97-13f55fb98fa1)
