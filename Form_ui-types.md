There are different form_ui types in ActiveScaffold, some may be useful for some column types only.

@:boolean@ renders a select box with @true@ and @false@ options (default for boolean type columns which can be null since v2.4+, previously default for all boolean type columns), and @- select -@ option (or the label set in options[:include_blank]) if the column can be null.

@:calendar_date_select@ (this requires the "calendar date select":http://code.google.com/p/calendardateselect/ plugin, again plugin specifics can be passed via the Column#options hash, when plugin is installed is used for date and datetime columns by default)

@:checkbox@ renders a checkbox (default for boolean type columns which can't be null since v2.4+)

@:chosen@ renders a select using "chosen":https://github.com/tsechingho/chosen-rails library. Accepts the same options as :select form_ui, except :draggable_lists. You need to add chosen to Gemfile, assets will be added by ActiveScaffold.

@:country@ (accepts @:priority@ in the Column#options hash)

@:date_picker@ (this requires the jquery datepicker, again datepicker specific options can be passed via the Column#options hash, when jquery-ui-rails is installed is used for date and datetime columns by default). To format input use locale: date.formats.default

@:datetime_picker@ same as date_picker, but with time controls. Format input with locale time.formats.picker

@:draggable@ same as @:select@ with @:draggable_lists@ option, see explanation below.

@:paperclip@ (this requires the "paperclip":http://github.com/thoughtbot/paperclip gem; when gem is installed, it is used for paperclip columns by default)

@:password@ 

@:record_select@ for associations only, renders a text box to search.

It supports the option @:add_new@ for singular associations, to add a hidden subform to create a new record, with a link to hide the record select and display the subform.

@:select@ for associations renders a select box (singular associations) or a collection of checkboxes (plural associations), for other columns renders a select box.
Valid options:
* For every column:
** :refresh_link adds a refresh link which triggers render_field request, just as changing an option does when update_columns is enabled. It can be a Hash with :text option to change the label of the link (although the default CSS hide text and show an icon), and html options for the link.
* For associations:
** :label_method with method name (as symbol) to use instead of :to_label

* For singular associations:
** a hash with html options, all keys will be added as tag attributes
** a hash with options for the select rails method:
```rb
config.columns[:role].options = {:include_blank => 'some text'}
```
** the :optgroup in options hash will be used to build a grouped options
** :add_new to add a hidden subform to create a new record, and a link to hide select and display the subform

* For plural associations:
** :draggable_lists to show two lists, one with available options and the other with selected options; users select them with drag and drop instead of checkboxes.
```rb
config.columns[:roles].options = {:draggable_lists => true}
```

* For other columns:
** a hash with:
*** options hash or nested array under options key
```rb
config.columns[:name].options = {:options => [['some text', 'some value'], ['another text', 'another value']]}
```
*** options array under options key, array elements will be used as values and texts, symbols will be translated to use as texts:
```ruby
config.columns[:name].options = {:options => [:some_value, :another_value]}
```
```yaml
#translation
en:
  activerecord:
    attributes:
      model_name:
        some_value: "Some translated value"
        another_value: "Another translated value"
```
```html
<option value="some_value">Some translated value</option>
<option value="another_value">Another translated value</option>
```
*** html options hash under html_options key
```rb
config.columns[:name].options = {:html_options => {:onchange => 'some javascript code'}}
```
*** options for the select rails method
```rb
config.columns[:name].options = {:include_blank => 'some text'}
```

@:radio@ You can define options the same way as @:select@

It supports the option @:add_new@, to add a hidden subform to create a new record, when the radio button to create new is selected.


@:text_editor@ (this requires the tinymce-rails gem for rails >= 3.1 or tiny_mce for rails < 3.1)

* The default TinyMCE configuration can be modified via the @:tinymce@ Column#options hash. Any "configuration options":http://www.tinymce.com/wiki.php/Configuration that can be passed via the Javascript @tinyMCE.init({ ... })@ may be passed as options
```rb
active_scaffold :product do |conf|
  conf.columns[:description_html].form_ui = :text_editor
  conf.columns[:description_html].options = {
    :tinymce => { 
      :theme => '<theme_name>',
      :editor_css => '/product_editor.css'
    }
  }
end
```

@:textarea@ (accepts @:cols@, @:rows@ and @:size@ in the Column#options hash)

@:usa_state@ (accepts @:priority@ in the Column#options hash)

Since 3.3.0 version, there are available some of the HTML5 form controls:

@:email@ renders text input field, in which modern browsers will accept only well-formed email addresses (old browsers will treat it as simple text input).

@:url@ renders text input field, in which modern browsers will accept only well-formed URLs.

@:telephone@ renders text input field, in which modern browsers will accept only well-formed phone numbers.

@:number@ in modern browsers will be rendered as spinbox control, that allows only numbers. If there is numericality validators in model for that column, the @max@, @min@ and @step@ attributes will be set automatically, according to them (They can be overriden or manually set in the Column#options hash). In old browsers will be treated as usual text input.

@:slider@ is same as @:number@, but will be rendered as a slider control.

Some examples and screenshots available on "appropriate pull request page":https://github.com/activescaffold/active_scaffold/pull/173 .
