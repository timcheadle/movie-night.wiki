This week we're covering routes, controllers, and views. We've already built a basic data model and associated tests, so it's time to construct an application on top of that.

## Development Goal

To have a fully tested and functional UI for users to create/edit/delete events.

## Setup

We'll be using a gem called [Capybara](https://github.com/jnicklas/capybara) to simulate users clicking in a browser and filling out forms. First, install the gem in your `Gemfile`:

```
group :test do
  gem 'capybara'
  gem 'minitest-reporters'
  gem 'shoulda'
end
```

Now add these lines to `test/test_helper.rb` to include Capybara in your test setup:

```
require "capybara/rails"

class ActionDispatch::IntegrationTest
  include Capybara::DSL
end
```

## Testing

Once again, we begin our work by writing a test. Now that we're talking about creating a UI for users to interact with events, we need to write tests that simulate that interaction.

Rails guides are again useful here: http://guides.rubyonrails.org/testing.html

Integration tests make sure every part of our application is working, from routing to controllers to views. You can generate one with Rails:

```
$ rails g integration_test events
      invoke  test_unit
      create    test/integration/events_test.rb
```

Next, we write a simple test to make sure the user can list all of the events (and any associated info). To make this work, we load fixture data for Events, visit the right path, and then assert that the page has the content we're looking for.

`test/integration/event_test.rb`:

```
require 'test_helper'

class EventsTest < ActionDispatch::IntegrationTest
  test 'Index page shows all events' do
    january = events(:january)
    february = events(:february)

    visit events_path

    assert page.has_content?('Events')

    assert page.has_content?(january.location)
    assert page.has_content?(january.occurs_at)

    assert page.has_content?(february.location)
    assert page.has_content?(february.occurs_at)
  end
end
```

## Routes

The tests fail because `events_path` doesn't exist. Of course it doesn't, because we never defined a route. Once you define a route in `config/routes.rb`, Rails provides the `events_path` method.

`config/routes.rb`:

```
Rails.application.routes.draw do
  resources :events
  
  # ...
end
```

This `resources` call gives us all of the routes we need for index, add, edit, delete, etc. To see the routes in your app, just use `rake`:

```
$ rake routes
rake routes
    Prefix Verb   URI Pattern                Controller#Action
    events GET    /events(.:format)          events#index
           POST   /events(.:format)          events#create
 new_event GET    /events/new(.:format)      events#new
edit_event GET    /events/:id/edit(.:format) events#edit
     event GET    /events/:id(.:format)      events#show
           PATCH  /events/:id(.:format)      events#update
           PUT    /events/:id(.:format)      events#update
           DELETE /events/:id(.:format)      events#destroy
```

Notice how these routes correspond with the HTTP verbs we learned in Week 1. Routing in Rails is really powerful and really flexible. We'll just stick with the basics for now.

Read more about routes: http://guides.rubyonrails.org/routing.html

## Controllers

Now our test fails because it can't find the `EventsController`:

```
ActionController::RoutingError: uninitialized constant EventsController
```

This just means we need to build one. We could use a scaffold, but we're here to learn how these things work! Instead we can just generate the controller by itself. When you generate a controller, you can also tell it which actions you want to support. In this case, we want all of the actions provided by our route above.

**Note:** We use the `--skip-routes` option, as we already defined our route above.

```
$ rails g controller Events index show new edit create update destroy --skip-routes
      create  app/controllers/events_controller.rb
      invoke  erb
      create    app/views/events
      create    app/views/events/index.html.erb
      create    app/views/events/show.html.erb
      create    app/views/events/new.html.erb
      create    app/views/events/edit.html.erb
      create    app/views/events/create.html.erb
      create    app/views/events/update.html.erb
      create    app/views/events/destroy.html.erb
      invoke  test_unit
      create    test/controllers/events_controller_test.rb
      invoke  helper
      create    app/helpers/events_helper.rb
      invoke    test_unit
      invoke  assets
      invoke    coffee
      create      app/assets/javascripts/events.coffee
      invoke    scss
      create      app/assets/stylesheets/events.scss
```

Wow, that's a lot of files. It generated our controller, related views, a test for the controller itself, a helper file, a coffeescript, and a stylesheet.

Let's look inside our controller in `app/controllers/events_controller.rb` and add the `index` action:

```
class EventsController < ApplicationController
  def index
    @events = Event.all
  end

  def show
  end

  def new
  end

  def edit
  end

  def create
  end

  def update
  end

  def destroy
  end
end
```

This simple controller action grabs every `Event` object from our database and passes it along to the view as the `@events` variable.

## Views

For now, we're going to implement some really simple views without much style. (That's another class.)

Let's just loop through our events and display relevant information about them in `app/views/events/index.html.erb`:

```
<h1>Events</h1>

<table>
  <thead>
    <tr>
      <th>Location</th>
      <th>Date/Time</th>
    </tr>
  </thead>
  <tbody>
    <% @events.each do |event| %>
      <tr>
        <td><%= event.location %></td>
        <td><%= event.occurs_at %></td>
      </tr>
    <% end %>
  </tbody>
</table>
```

Now your tests should all pass!

## Showing an Event

### Test

Let's write a test to make sure events show as we expect.

`test/integration/event_test.rb`:

```
  test 'Can show an individual event' do
    january = events(:january)

    visit events_path

    click_link january.location

    assert has_content?('Event')

    assert page.has_content?(january.location)
    assert page.has_content?(january.occurs_at)
  end
```

Now, our test fails because we don't have a controller action or views defined for `show`. 

### Controller

Let's start with the controller.

When someone requests an Event, they're going to a url like `/events/2`, which just means to return the Event with `id == 2`. This comes into your controller via the `params[]` hash, so we need to look up the correct Event.

`app/controllers/events_controller.rb` :

```
  def show
    @event = Event.find(params[:id])
  end
```

### View

Now our test fails because we don't have a view defined. Let's add the following simple HTML into our `show` view.

`app/views/events/show.html.erb`:

```
<h1>Event</h1>

<p><strong>Location:</strong> <%= @event.location %></p>
<p><strong>Date/Time:</strong> <%= @event.occurs_at %></p>

<%= link_to 'Back to all Events', events_path %>
```

Your tests should all pass now!

## Creating an Event

First, let's write a test to make sure we can create events. This involves visiting the events index, clicking a link to create an event, filling out a form, and checking if the resulting page shows the content we just submitted. Cool, right?

`test/integration/event_test.rb`:

```
  test 'Can create events' do
    event_time = 10.days.from_now

    visit events_path

    click_link('Create Event')

    fill_in 'Location', with: 'Industry'
    fill_in 'Date/Time', with: event_time

    click_button 'Create Event'

    assert page.has_content?('Industry')
    assert page.has_content?(event_time)
  end
```

Next, we need to write the controller actions that make this happen. To create an event, a user needs to do two things:

1. `GET` the Event's `new` form page
2. `POST` the form to the Event's `create' action

Here's what our controller looks like for `new`. Notice that it's creating a new `Event` object to pass to the form view, but isn't saving it to the database yet. This is so the form knows how to render itself (more on that in another class):

`app/controllers/events_controller.rb`:

```
  def new
    @event = Event.new
  end
```

Next, our `create` event will take input from the form and try to save it to a new `Event` object. In order to do this, it will need to access the `params` hash. Due to security concerns, we have to use Rails' "strong parameters" whitelisting to tell our controller which parameters to access. We get around this by not only defining our `create` action, but by defining a private method to filter the `params` list.

`app/controllers/events_controller.rb`:

```
  def create
    @event = Event.new(event_params)

    if @event.save
      redirect_to @event, notice: 'Event created successfully'
    else
      render :new
    end
  end

  private
  
    def event_params
      params.require(:event).permit(:location, :occurs_at)
    end
```

Now you should have passing tests. Try it yourself by running `rails s`!

---

# Homework

Your homework is to wrap up the UI actions for `Event`, meaning we can update and delete them too.

## Updating an Event

Here's the test to update an event. It's pretty similar to creating events, except we're working with an existing event. See if you can implement the controller and view(s) to make this pass!

```
  test 'Can update events' do
    event_time = 20.days.from_now

    january = events(:january)

    visit events_path

    click_link january.location
    click_link 'Edit Event'

    fill_in 'Location', with: 'New Place'
    fill_in 'Date/Time', with: event_time

    click_button 'Update Event'

    assert page.has_content?('New Place')
    assert page.has_content?(event_time)
  end
```

## Deleting an Event

And finally, we want to test that we can delete events. See if you can make this pass! Notice that in this test we're testing `current_path` to make sure it sends the user where we want them to be.

```
  test 'Can delete events' do
    january = events(:january)

    visit events_path

    click_link january.location
    click_link 'Delete Event'

    assert_equal events_path, current_path

    refute page.has_content?(january.location)
    refute page.has_content?(january.occurs_at)
  end
```