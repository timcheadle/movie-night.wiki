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

Let's look at the new routes:

```console
$ rake routes
```

See all of those new user actions? Devise offers a lot.
