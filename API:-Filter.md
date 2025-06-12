Filters work like special action links to index action, adding conditions to the list. A filter support different options, and there is always one active option on each filter. Each filter has a unique name, and it's used as the parameter to send when selecting a filter option, using the filter option's name as the value.

A filter will have a default option, which is the first added option but it can be changed.

## []

Returns an option from the filter by its name.

## add, aliased as <<

Adds a filter option, requires the filter option's name and optionally a hash with options for the filter option.

```ruby
filter.add :latest, label: 'List Latest Revs', conditions: {is_latest: 1}
```

## css_class

## default_option

The default option for the filter, which is the first option if none is specified. It can be changed providing the option's name.

```ruby
conf.list.filters.add :filter do |filter|
  filter.add :all, label: 'List All Revs'
  filter.add :latest, label: 'List Latest Revs', conditions: {is_latest: 1}
  filter.default_option = :latest
end
```

## delete

Deletes an option from the filter by its name.

## description

## label

## security_method

## type

## weight