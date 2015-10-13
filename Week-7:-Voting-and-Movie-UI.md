This week we're going to finish up the voting code and add a UI for movies.

# Development Goal

- Voting model implemented and tested
- Movies displayed on the UI
    - Add new movies to an event
    - Delete movies
- Basic site styles with HTML/CSS/Bootstrap

# Vote Model

We may have covered this in previous classes, but here's how we've implemented our voting model. First, we start with testing the model, as per usual.

This tests our vote fixture, makes sure the model is associated to Events and Movies via `belongs_to`, and makes sure that all required fields are present.

```ruby
# test/models/vote_test.rb

require 'test_helper'

class VoteTest < ActiveSupport::TestCase
  def setup
    @vote = votes(:alien_one)
  end

  test 'has a valid fixture' do
    assert @vote.valid?
  end

  should belong_to(:event)
  should belong_to(:movie)

  should validate_presence_of(:person)
  should validate_presence_of(:event)
  should validate_presence_of(:movie)
end
```

Next, we need to implement the `Vote` model to support this. It's a pretty simple model that allows us to link a vote to a movie. We also link the vote to an event to make it easier to calculate the winning movie for a given event (more on that later).

```ruby
# app/model/vote.rb

class Vote < ActiveRecord::Base
  belongs_to :event
  belongs_to :movie

  validates :person, presence: true
  validates :event, presence: true
  validates :movie, presence: true
end
```

### Voting for a movie

To enable users to vote for a movie, we need to add a custom `vote` method to our `Movie` model. First, we write the test for how we want things to work. As you can see, we want people to `vote` on a Movie and provide the name of who is casting the vote.

```ruby
# test/models/movie_test.rb

  test 'should allow voting' do
    @movie.vote('Tim')
    @movie.vote('Faye')

    assert_equal @movie.votes.count, 4
  end
```

**Note:** In this test, I'm making sure I add two votes. However, I already have 2 votes for `@movie` set up in `test/fixtures/votes.yml`, so I'm checking that the total goes to 4. Your setup may be different.

Now we just need to implement this in our `Movie` model. Adding custom methods to our models like this can prove very powerful in a Rails app, as it allows us to manipulate our data in a human-friendly way.

```ruby
# app/models/movie.rb

  def vote(person)
    Vote.create(movie: self, event: event, person: person)
  end
```

This method takes a `person` parameter, creates a `Vote` model for that person, and associates it with the given `Movie` it was called on and that movie's `Event`.

### Calculating votes for an event

Now that we can vote for movies, we should also be able to calculate the winning movie for a movie night. The algorithm is pretty simple:

1. For every movie in a movie night, figure out how many votes each one has
2. Sort by the number of votes; the movie with the highest number of votes wins
3. If there is a tie, the first one in the database wins

Here's a basic ruby version of this:

```ruby
winning_movie = nil

event.movies.each do |movie|
  if winning_movie.nil? || movie.votes.size > winning_movie.votes.size
    winning_movie = movie
  end
end

winning_movie
```

However, this is not the most efficient way. Our database is very powerful and can handle queries like this for us. Relational databases are purpose built for stuff like this, so let's use ActiveRecord to our advantage.

Just like the `vote` method above, we're going to add a `winning_movie` method to our `Event` model to calculate the winning movie for a given movie night.

First, let's write our test. Since we have everything set up using fixtures (an event with movies, and a movie with a winning number of votes), our test is super simple:

```ruby
# test/models/event_test.rb

  test 'event has a winning movie' do
    assert_equal @event.winning_movie, movies(:alien)
  end
```

**Note:** The name of your winning movie fixture might not be `:alien`, so update it as necessary.

Now, we need to add the ActiveRecord code to tabulate the votes.

```ruby
# app/models/event.rb

  def winning_movie
    Vote.where(movie: movies).select(:movie_id).group(:movie_id).order('count(id) desc').first.movie
  end
```

This is some fairly complex SQL mapped into ActiveRecord's query language. In short, it's counting the number of votes each movie has, sorting that descending, and picking the first one (the one with the highest number), then returning the `Movie` associated with those votes.

##### Extra credit

Our test doesn't test what happens in a tie. Can you add that test?

---

# Movie UI

Now we're going to add a UI for movies. We want to be able to go an event page and suggest a movie and maybe delete our suggestion. However, we're going to stick the movie form right on the event page instead of making a scaffold. Let's get started!


## Showing Movies

Of course, the most basic thing we want our app to do is show which movies have been suggested for an event. Let's create a test to show how that should work.

```
rails g integration_test movies
```

Our test just grabs the `Movie` fixture data and makes sure each movie shows up on the `event#show` page.

Notice that we're visiting `event_path(january)` instead of `events_path`. When we use a singular route helper function, we have to pass a specific `Event` to it so it knows which ID to put in the URL.

```ruby
# test/integration/movies_test.rb

require 'test_helper'

class MoviesTest < ActionDispatch::IntegrationTest
  test 'Event page shows all movies' do
    january = events(:january)
    alien = movies(:alien)
    tron  = movies(:tron)

    visit event_path(january)

    assert page.has_link?(alien.title, href: alien.url)
    assert page.has_link?(tron.title, href: tron.url)
  end
end
```

Of course, our test fails because we haven't edited the `event#show` view. Let's do that. Simply loop through the event's movies and print the titles.

`app/views/events/show.html.erb:`

```erb
<h2>Suggested Movies</h2>
<% if @event.movies.any? %>
  <ul>
    <% @event.movies.select { |m| m.persisted? }.each do |movie| %>
      <li>
        <%= link_to movie.title, movie.url %>
        (<%= link_to "Delete", event_movie_path(@event, movie), method: :delete, data: { confirm: "Are you sure you want to delete #{movie.title}?" } %>)
      </li>
    <% end %>
  </ul>
<% end %>
```

## Adding a Movie

We want to make sure we can add a movie directly from the event page and have it show up when we submit the form. Adding another test for this outlines the desired behavior.

```ruby
# test/integration/movies_test.rb

  test "Event page allows you to suggest a movie" do
    january = events(:january)

    visit event_path(january)

    within("#new_movie") do
      fill_in "Title", with: "Star Wars"
      fill_in "URL", with: "http://example.com"
      click_button "Suggest Movie"
    end

    assert page.has_link?("Star Wars", href: "http://example.com")
  end
```

Notice the new `within("#new_movie")` syntax. What we're telling Capybara is that we only want to fill in those form values inside of the `#new_movie` CSS selector (inside the form with `id="new_movie"`). This makes sure we are filling out the form we want and not just any form with those fields. This isn't totally necessary since our view will be simple, but it's nice to know how to do.

Now we need to add this form to our `event#show` view. Did you know that one model's views can have forms for other models? That opens up a lot of possitbilities.

`app/views/events/show.html.erb:`

```erb
<h2>Add a Movie</h2>
<%= form_for(@movie, url: event_movies_path(@event)) do |f| %>
  <%= f.label :title %>
  <%= f.text_field :title %>

  <%= f.label :url %>
  <%= f.text_field :url %>

  <%= f.submit 'Suggest Movie' %>
<% end %>
```

Normally we'd just add `form_for(@movie)`, but in this case we want to add a movie that's associated with this `Event`. Movies don't just live by themselves in our app; they are always children of an event. Now our test fails because `event_movies_path` is not found. What's this?

Whenever you have a `something_path` method not found, it's usually a sign that the routes aren't defined. In this case, we're going to make movies a "nested resource" of events.

```ruby
# config/routes.rb

  resources :events do
    resources :movies, only: [:create, :destroy]
  end
```

Now that we have our route in place, we need to create a `MoviesController` to handle the requests.

Because we have nested routes, our URL for `movie#create` looks like this:

```
/events/:event_id/movies/
```

Notice that we have the `event_id` as a URL parameter. This allows us to create a new movie and associate it with the event. We don't have to ask the user which event to bind it to, as the URL tells us. Cool, right?

Also notice that if the form fails to save a movie (because of validation issues), it renders `events/show` even though we're in the movie controller. We're doing this because we want to show the form on the event page, even when it fails. Rails allows us to render views from other directories.

```ruby
class MoviesController < ApplicationController
  def create
    @event = Event.find(params[:event_id])
    @movie = @event.movies.build(movie_params)

    if @movie.save
      redirect_to @event, notice: 'Movie created successfully'
    else
      render 'events/show'
    end
  end
  
  private
  
    def movie_params
      params.require(:movie).permit(:event_id, :title, :url)
    end
end
```

Now we're all good, right? Not so fast.

## Form errors

We haven't handled what happens when the user makes a mistake. Let's write a test that submits the Movie form without actually filling out the fields.

```ruby
# test/integration/movies_test.rb

  test "Event page doesn't allow you suggest an invalid movie" do
    january = events(:january)

    visit event_path(january)

    within("#new_movie") do
      click_button "Suggest Movie"
    end

    assert page.has_content?("Title can't be blank")
    assert page.has_content?("URL can't be blank")
  end
```

When a user makes a mistake, we want to make sure the errors show up as intended. Let's change our view now to make sure this actually happens (and makes our test pass).

`app/views/events/show.html.erb:`

```erb
<h2>Add a Movie</h2>
<% if @movie.errors.any? %>
  <ul class="error-list">
    <% @movie.errors.full_messages.each do |msg| %>
      <li><%= msg %></li>
    <% end %>
  </ul>
<% end %>

<%= form_for(@movie, url: event_movies_path(@event)) do |f| %>
  <%= f.label :title %>
  <%= f.text_field :title %>

  <%= f.label :url %>
  <%= f.text_field :url %>

  <%= f.submit 'Suggest Movie' %>
<% end %>
```

## Fixing locales

Our test probably fails now because it can't find the form field "URL" to fill in. This is because Rails doesn't know it should capitalize all of the letters; it prints it as "Url". Let's fix that by changing our locales.

Locales are a way to translate your app into other languages. However, they also help translate English strings into what we want them to be.

```yaml
# config/locales/en.yml

en:
  activerecord:
    attributes:
      movie:
        url:
          one: "URL"
          other: "URLs"
```

## Deleting movies

Now that we can add movies, let's also have a way to delete them. Here's a simple test to see how that should work.

```ruby
# test/integration/movies_tes.rb

  test "Event page allows you delete a movie" do
    january = events(:january)
    alien = movies(:alien)

    visit event_path(january)

    find("li", text: alien.title).click_link("Delete")

    refute page.has_link?(alien.title)
  end
```

Now let's add a controller action for delete (Rails calls it `destroy`):

```ruby
# app/controllers/movies_controller.rb

  def destroy
    @event = Event.find(params[:event_id])
    @movie = Movie.find(params[:id])

    @movie.destroy
    redirect_to @event, notice: 'Movie deleted successfully'
  end
```

Now we just need to edit our `event/show` view to add a Delete link.

`app/views/events/show.html.erb:`

```erb
<h2>Suggested Movies</h2>
<% if @event.movies.any? %>
  <ul>
    <% @event.movies.select { |m| m.persisted? }.each do |movie| %>
      <li>
        <%= link_to movie.title, movie.url %>
        (<%= link_to "Delete", event_movie_path(@event, movie), method: :delete, data: { confirm: "Are you sure you want to delete #{movie.title}?" } %>)
      </li>
    <% end %>
  </ul>
<% end %>
```

Notice that we have to `select` in our loop to make sure we're only showing the movies where `persisted?` returns true. This ensures that we are only showing movies that have been successfully saved to the database.

Why do we need this? If we didn't have it and the user submitted an invalid movie in the form, the loop would try to show that invalid (but still in memory) movie. However, that unsaved `Movie` object doesn't have an `id` attribute yet, and causes our `event_movie_path(@event, movie)` call to fail.