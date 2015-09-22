# Week 5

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

```
require 'test_helper'

class EventsTest < ActionDispatch::IntegrationTest
  test 'Index page shows all events' do
    january = events(:january)
    february = events(:february)

    visit events_path
    assert page.has_content?('Events')
    assert page.has_content?(january.location)
    assert page.has_content?(february.location)
  end
end
```

## Routes

The tests fail because `events_path` doesn't exist. Of course it doesn't, because we never defined a route. Once you define a route in `config/routes.rb`, Rails provides the `events_path` method.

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

