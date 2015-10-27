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

<!-- rest of the file below -->
```

# Adding custom fields to Devise

We want users to show their real names when they're voting, not just their email address. However, to add a name field to Devise requires that we fiddle around a bit with how Devise actually works.

First, we want to add the `name` field to our `User` model. This is a pretty simple migration:

```console
$ rails generate migration add_name_to_users name:string

$ rake db:migrate
```

Now we want to make sure users have a name when they sign up. This is as simple as adding a validation to the `User` model:

```ruby
# app/models/user.rb

class User < ActiveRecord::Base
  # Include default devise modules. Others available are:
  # :confirmable, :lockable, :timeoutable and :omniauthable
  devise :invitable, :database_authenticatable, :registerable,
         :recoverable, :rememberable, :trackable, :validatable

  validates :name, presence: true
end
```


Next, we need to customize the sign up form. Normally this form (and all Devise forms) are hidden away in the gem, but we can copy them into our product so we can hack on them.

```console
$ rails generate devise:views
```

Now we can go make sure our sign up form looks like this:

`app/views/devise/registrations/new.html.erb`

```erb
<h2>Sign up</h2>

<%= form_for(resource, as: resource_name, url: registration_path(resource_name)) do |f| %>
  <%= devise_error_messages! %>

  <div class="field">
    <%= f.label :name %><br />
    <%= f.name_field :name, autofocus: true %>
  </div>

  <div class="field">
    <%= f.label :email %><br />
    <%= f.email_field :email %>
  </div>

  <div class="field">
    <%= f.label :password %>
    <% if @validatable %>
    <em>(<%= @minimum_password_length %> characters minimum)</em>
    <% end %><br />
    <%= f.password_field :password, autocomplete: "off" %>
  </div>

  <div class="field">
    <%= f.label :password_confirmation %><br />
    <%= f.password_field :password_confirmation, autocomplete: "off" %>
  </div>

  <div class="actions">
    <%= f.submit "Sign up" %>
  </div>
<% end %>

<%= render "devise/shared/links" %>
```

This form looks great, but will fail because `name` isn't allowed by default in the Devise controller's [strong parameters](http://api.rubyonrails.org/classes/ActionController/StrongParameters.html). Since the controller is also hidden away in the Devise gem, we need to implement our own and override it. Thankfully, Ruby classes make this pretty trivial. Create this controller yourself:

```ruby
# app/controllers/registrations_controller.rb

class RegistrationsController < Devise::RegistrationsController
  private

    def sign_up_params
      params.require(:user).permit(:name, :email, :password, :password_confirmation)
    end

    def account_update_params
      params.require(:user).permit(:name, :email, :password, :password_confirmation, :current_password)
    end
end
```

Notice that we added `:name` to the list of params. Next, we need to tell Devise to use our controller instead of its own. This is done in our routes:

```ruby
# config/routes.rb

# replace `devise_for :users` with this:
devise_for :users, :controllers => { registrations: 'registrations' }
```

Now we're good to go with names! Let's make one final change to our layout to make sure we show the person's name:

`app/views/layouts/application.html.erb`

```erb
<a href="#" class="dropdown-toggle" data-toggle="dropdown" role="button" aria-haspopup="true" aria-expanded="false">
  <%= current_user.name %>
  <span class="caret"></span>
</a>
```