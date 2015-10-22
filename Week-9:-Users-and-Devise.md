# Development Goal

This week we're going to add users with [Devise](https://github.com/plataformatec/devise). Users will be able to log in, vote on movies, and have their votes associated with their account.

# Setup

> Note: You can find the most up to date install instructions at https://github.com/plataformatec/devise

First, we'll need to install devise. Just add the following line to your `Gemfile` and run `bundle install` afterwards

```ruby
gem 'devise'
```

Next, we need to generate the Devise initializer which has all of our Devise settings.

```console
$ rails generate devise:install
```

Devise will send email (for password resets, etc.), and we want to be able to see those emails without actually sending them over the Internet. Thankfully, there's a super handy tool called [Mailcatcher](http://mailcatcher.me/) to test email in your development environment. Unlike other Gems, we aren't going to put this in our `Gemfile` since it will have some conflicts with your app. Instead, just install the gem manually and start the service:

```console
$ gem install mailcatcher

$ mailcatcher
```

Finally, we need to tell Devise to use our new mailcatcher service to send emails in development. Go add/edit the following settings:

```ruby
# config/environments/development.rb

config.action_mailer.delivery_method = :smtp
config.action_mailer.smtp_settings = { :address => "localhost", :port => 1025 }
```

# Creating Users

We're going to use a `User` model to keep track of login accounts, since that's what Devise uses by default and is the most common. Since we want it packed with all of Devise's goodies, let's use the Devise generator to create the model.

```console
$ rails generate devise User
```

This not only gives us a new model, but also generates a migration to add users to the database and routes for all of the new Devise actions.

Be sure to migrate your database to pick up these changes.

Let's look at the new routes:

```console
$ rake routes
```

See all of those new user actions? Devise offers a lot. Let's dig in.

# Devise Basics

Devise allows us to do the following things out of the box:

- Sign up with email and password
- Log in with email and password
- Request a password reset
- Track the last time someone logged in
- Limit access to controller actions to logged in users
- Get the currently logged in user inside of controllers and views

... and much more.

## Signing up & Logging In

You can test signup here:

http://localhost:3000/users/sign_up

> Note: I usually use `test@example.com` and `password`, as they're easy to remember, pass the 8 character password limit, and don't email anyone accidentally.

Once you have an account, you can test login here:

http://movie-night.dev/users/sign_in

Pretty cool right? Now it's time to customize things.

## Making users log in to do things

We want users to log in before they can view events. That means we'll have to tell our `EventsController` to consult Devise first before actions are taken. Thankfully, that's a fairly easy one-line change:

```ruby
# app/controllers/events_controller.rb

class EventsController < ApplicationController
  before_action :authenticate_user!
  
  # ...
end
```

We will probably want to take the same step in our `MovieController`, as we don't want guests to do anything with Movies either.

```ruby
# app/controllers/movies_controller.rb

class MoviesController < ApplicationController
  before_action :authenticate_user!
  
  # ...
end
```

## Adding sign in / sign out navigation

We need to give users a way to sign in and out, otherwise it's a bit hard to use the app. Let's add that to our layout, since that's something we want on every page:

`app/views/layouts/application.html.erb`

```erb
  <body>
    <!-- Static navbar -->
    <nav class="navbar navbar-default navbar-static-top">
      <div class="container">
        <div class="navbar-header">
          <button type="button" class="navbar-toggle collapsed" data-toggle="collapse" data-target="#navbar" aria-expanded="false" aria-controls="navbar">
            <span class="sr-only">Toggle navigation</span>
            <span class="icon-bar"></span>
            <span class="icon-bar"></span>
            <span class="icon-bar"></span>
          </button>
          <a class="navbar-brand" href="#">Movie Night</a>
        </div>
        <div id="navbar" class="navbar-collapse collapse">
          <ul class="nav navbar-nav navbar-right">
            <% if user_signed_in? %>
              <li><%= link_to "Events", events_path %></li>
              <li class="dropdown">
                <a href="#" class="dropdown-toggle" data-toggle="dropdown" role="button" aria-haspopup="true" aria-expanded="false">
                  <%= current_user.email %>
                  <span class="caret"></span>
                </a>

                <ul class="dropdown-menu">
                  <li><%= link_to 'Sign out', destroy_user_session_path, method: :delete %></li>
                </ul>
              </li>
            <% else %>
              <li><%= link_to 'Sign up', new_user_registration_path %></li>
              <li><%= link_to 'Log in', new_user_session_path %></li>
            <% end %>
          </ul>
        </div><!--/.nav-collapse -->
      </div>
    </nav>

<!-- rest of the file below --->
```