# Development Goal

This week we're going to learn how to test with Devise and how to link users to votes.

# Fixing our tests to match the UI

I noticed that all of the UI changes we made actually broke our tests. One of the most common culprits was that we changed the way we displayed dates, but we never updated our tests to match. Instead of adding `.to_formatted_s(:long_ordinal)` to all of our tests, let's just fix the way Rails displays dates by default.

Again, this is an easy change in our locales file.

```yaml
# config/locales/en.yml

en:
  date:
    formats:
      default: "%B %e, %Y"
  time:
    formats:
      default: "%B %e, %Y"
```

# Testing with Devise

Last week we updated our controllers to force users to log in. While this is a great feature, we need to update our tests to log a user in as well.

One option is to add a helper to actually visit the login form, fill out the email and password, and click "Log in" every time we visit a path in our integration tests. This is the strategy outlined on the [Devise README](https://github.com/plataformatec/devise#test-helpers), but I think we can do better.

Instead, let's add some helpers to automatically log a user in. Thankfully, Devise (and it's parent platform, [Warden](https://github.com/hassox/warden)), make this fairly easy. It's also a good example of how to add test helpers available in all of your integration tests.

```ruby
# test/test_helper.rb

class ActionDispatch::IntegrationTest
  include Capybara::DSL
  include Warden::Test::Helpers
  Warden.test_mode!

  def sign_in(user)
    login_as(user, scope: :user)
  end

  def sign_out
    logout(:user)
  end
end
```

Since all of our integration test classes inherit from `ActionDispatch::IntegrationTest`, they'll automatically pick up the new `sign_in` and `sign_out` methods.

Let's put those to use in our `EventsTest`.

```ruby
# test/integration/events_test.rb

class EventsTest < ActionDispatch::IntegrationTest
  def setup
    @user = users(:alice)
    sign_in(@user)

    @january = events(:january)
    @february = events(:february)

    visit events_path
  end
  
  def teardown
    Warden.test_reset!
  end

  # ...
end
```

We're taking advantage of the fact that Warden can automatically sign us in and out and keep track of everything in our session. No need to manually fill out forms, resulting in much faster tests. The `Warden.test_reset!` just cleans everything up after each test.

Of course we need to copy this to our other integration tests as well.

## User fixtures

The one outstanding bug is that we need to define `User` fixtures. We can't just give them a `password` field, as Rails doesn't actually store the raw password in the database.

Instead, Rails (and Devise) encrypt the password in the database. When a user enters a password in the login form, and it too is encrypted. Only then is it compared to the database; if the encrypted passwords match, the user is allowed in.

To work around this, we need to provide an already encrypted password in our fixtures. Since Rails supports ERB-like syntax in YAML files, that's pretty easy to do.

```yaml
# test/fixtures/users.yml

alice:
  name: Alice
  email: alice@example.com
  encrypted_password: <%= Devise.bcrypt(User, 'password') %>

bob:
  name: Bob
  email: bob@example.com
  encrypted_password: <%= Devise.bcrypt(User, 'password') %>
```