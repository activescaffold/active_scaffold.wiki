In general using Record Select allows users to easily "search" for records to create associations.   RecordSelect works well when the number of records tho chose from is 50 or more, and a typical select (drop down) UI element becomes difficult to use.

An example.  Lets say you wanted to create work-assignments. Work assignments belong to a user, and a task.  In a system with ~1000 users and ~500 taks, using drop downs to find the user and the task is slow.  Would rather be able to search for the user and task by name, and have the system "find" matches.

To setup record select is very easy.

Step 1.  Add the record select gem to your Gemfile
```
git 'https://github.com/scambra/recordselect/', branch: 'master' do
  gem 'recordselect'
end
```
Step 2.  Add the record_select configuration to the controller providing the link (associated record)
```
class UsersController < ApplicationController

  record_select :search_on => [:name, :samAccountName],
                :order_by => 'last_name ASC, first_name ASC',
                label: proc { |r| "#{r.name} | #{r.samAccountName}" }
```
Step 3.  Specify that the column in the controller using the link

```
class WorkAssignmentsController < ApplicationController

  before_action :check_resource_permissions

  active_scaffold :"work_assignment" do |conf|
    conf.columns[:user].form_ui = :record_select
  end
```

* :include => ... config option described in recordselect's google-wiki only works to eager loading some associations, but won't be used when counting. So if you want to use association's attributes for looking up stuff you have to overwrite the controller method <code>record_select_include</code>, which returns an array of associations to be included.
