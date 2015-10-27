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

# Adding User tracking to Votes

Now that we have users, we should add user tracking to votes. Though silent votes may be preferred in the real world, this is a utopia where everything is transparent. We want to see who voted on the terrible movies.

## The Integration Tests

Let's add a simple integration test. We want the `Event` page to show us who voted on what. This implies that all of the user tracking is in place, setting up everything we have to build. Isn't testing great?

```ruby
# test/integration/votes_test.rb

  test "Event page shows who voted on movies" do
    find(".vote-list tr", text: @lebowski.title).click_link("Vote")

    user_row = find(".vote-list tr", text: @lebowski.title)
    assert user_row.has_content?(@user.name)
    assert user_row.has_content?(Date.today)
  end
```

Of course this fails becauase `Vote` doesn't actually name a `user` method attached. Let's fix that.

## The Associations

We need to associate `User` with `Vote`. Let's (of course) set up tests to make sure that association exists.

```
# test/models/vote_test.rb

class VoteTest < ActiveSupport::TestCase
  # ...

  should belong_to(:event)
  should belong_to(:movie)
  should belong_to(:user)

  should validate_presence_of(:event)
  should validate_presence_of(:movie)
  should validate_presence_of(:user)
end
```

And here's our new `UserTest`:

```ruby
# test/models/user_test.rb

require 'test_helper'

class UserTest < ActiveSupport::TestCase
  def setup
    @user = users(:alice)
  end

  test 'has a valid fixture' do
    assert @user.valid?
  end

  should validate_presence_of(:name)
  should validate_presence_of(:email)

  should have_many(:votes)
end
```

Now that we have tests in place, let's actually add the migration. That is first accomplished through a simple migration.

```console
$ rails g migration add_user_ref_to_votes user:references
```

That outputs the following:

```ruby
class AddUserRefToVotes < ActiveRecord::Migration
  def change
    add_reference :votes, :user, index: true, foreign_key: true
  end
end
```

Now migrate your database and add the corresponding associations to the models:

```ruby
# app/models/vote.rb

class Vote < ActiveRecord::Base
  belongs_to :event
  belongs_to :movie
  belongs_to :user

  validates :event, presence: true
  validates :movie, presence: true
  validates :user, presence: true
end
```

```ruby
# app/models/user.rb

class User < ActiveRecord::Base
  # Include default devise modules. Others available are:
  # :confirmable, :lockable, :timeoutable and :omniauthable
  devise :database_authenticatable, :registerable,
         :recoverable, :rememberable, :trackable, :validatable

  validates :name, presence: true

  has_many :votes
end
```

Lastly, we need to update our fixtures to reflect this association. Just add a user to your existing votes.

```yaml
# test/fixtures/votes.yml

# Read about fixtures at http://api.rubyonrails.org/classes/ActiveRecord/FixtureSet.html

alien_one:
  event: january
  movie: alien
  user: alice

alien_two:
  event: january
  movie: alien
  user: bob

tron_one:
  event: january
  movie: tron
  user: alice
```

## The UI

We want to show a simple table on our event page that displays vote history. Because our `@event` object already knows about all of its votes, that's super easy.

`app/views/events/show.html.erb`:

```erb
<% if @event.votes.count > 0 %>
  <hr>

  <h3>Vote History</h3>

  <div class="row">
    <div class="col-md-6">
      <table class="table vote-list">
        <thead>
          <tr>
            <th>User</th>
            <th>Movie</th>
            <th>Vote date</th>
          </tr>
        </thead>
        <tbody>
          <% @event.votes.sort { |a, b| b.created_at <=> a.created_at }.each do |vote| %>
            <tr>
              <td><%= vote.user.name %></td>
              <td><%= vote.movie.title %></td>
              <td><%= vote.created_at %></td>
            </tr>
          <% end %>
        </tbody>
      </table>
    </div>
  </div>
<% end %>
```

## The Movie Model

Remember when we added a custom `vote` method to our `Movie` model? Well now that users are involved, we have some updating to do. Votes need users attached now. The easiest solution is to just pass in a `User` when we call `Movie#vote`. Since this is custom behavior, we definitely want to test it.

```ruby
# test/models/movie_test.rb

  test 'should allow voting' do
    user = users(:alice)

    vote = @movie.vote(user)

    assert_equal @movie.votes.count, 3
    assert_equal user, vote.user
  end
```

Now let's update the `Movie` model to actually do this.

```ruby
# app/models/movie.rb

class Movie < ActiveRecord::Base
  # ...
  
  def vote(user)
    Vote.create(movie: self, event: event, user: user)
  end
end
```

## The Controller

Lastly, we need to update our Movie controller to pass in a user when votes are created.

```
# app/controllers/movies_controller.rb

  def vote
    @event = Event.find(params[:event_id])
    @movie = Movie.find(params[:id])

    @movie.vote(current_user)
    redirect_to @event, notice: "Voted for #{@movie.title}"
  end
```

Devise gives us a `current_user` helper to use in our controllers and views. How nice of them!

Also, you may wonder why we aren't checking whether or not users are logged in. If a user isn't logged in, `current_user` returns `nil`. Well, remember how we're using `authenticate_user!` in our controller? They'll never even get to vote unless they're logged in. No need to check twice.