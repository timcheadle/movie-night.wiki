# Development Goal

This week we'll be implementing voting as well as adding some style to our UI with HTML/CSS.

# Voting

The last action we have to implement is voting for a movie. Under the hood we know that voting means creating a `Vote` object and linking it to an `Event` and `Movie`, but this not something we want the user to know about. In fact, making your user have to work around (or even be aware of) how your app works under the hood is typically a bad idea.

Instead, we want the app to feel absolutely intuitive, and the easiest way to accomplish that is to make sure our code is intuitive to ourselves.

When someone votes for a movie in real life, they're just adding a +1 to a counter. Let's make our app work the same way.

## Displaying votes

First, we want our events page to show the number of votes a movie has, so let's write a test to make that happen. Since we're testing all of our voting actions, let's create a new integration test.

```
rails g integration_test votes
```

```ruby
# test/integration/votes_test.rb

require "test_helper"

class VotesTest < ActionDispatch::IntegrationTest
  test "Event page shows how many votes each movie has" do
    january = events(:january)
    alien = movies(:alien)
    tron  = movies(:tron)

    visit event_path(january)

    assert find("li", text: alien.title).has_content?("Votes: #{alien.votes.count}")
    assert find("li", text: tron.title).has_content?("Votes: #{tron.votes.count}")
  end
end
```

Now we need to edit our view to actually show these votes.

`app/views/events/show.html.erb`

```
<h2>Suggested Movies</h2>
<% if @event.movies.any? %>
  <ul>
    <% @event.movies.select { |m| m.persisted? }.each do |movie| %>
      <li>
        <%= link_to movie.title, movie.url %>
        -- Votes: <%= movie.votes.count %>
        -- <%= link_to "Delete", event_movie_path(@event, movie), method: :delete, data: { confirm: "Are you sure you want to delete #{movie.title}?" } %>
      </li>
    <% end %>
  </ul>
<% end %>

```

Simple, right?

## Ditching `person` from Votes

Before we continue, let's simplify things by removing the `person` attribute from Votes. We are going to add a `User` model later which removes the need for `person` anyway, so let's just go ahead and remove it now by adding a new migration.

```
rails g migration remove_person_from_votes person:string

rake db:migrate
```

We also need to remove it from our `Vote` fixtures, model tests, and from the model itself.

## Adding votes

The next step is obviously voting for a movie. We're going to do that by creating a new `Vote` class, but not by using a form or anything like that. Instead, we're going to add a custom action to the movie controller.

Here's the integration test that describes what we want to happen. The user should just be able to click "Vote" next to the movie they like, and that vote should be stored in the DB and displayed on the view.

```ruby
  test "Event page allows you to vote for a movie" do
    january = events(:january)
    alien = movies(:alien)

    visit event_path(january)

    movie_row = find("li", text: alien.title)
    movie_row.click_link("Vote")

    assert_equal 3, alien.votes.count
    assert movie_row.has_content?("Votes: 3")
  end

```

Our test fails because it can't find a "Vote" link. Before we can fix that though, we need to know what it should link to.

We want to vote on a movie. Sounds like an action to take on a movie, right? That's exactly how we're going to implement it, as a custom action for `Movie` (just like create, destroy, etc.).

Let's add a route to support this:

```
# config/routes.rb

  resources :events do
    resources :movies, only: [:create, :destroy] do
      get 'vote', on: :member
    end
  end
```

What we're doing is adding a `movie#vote` action for each individual movie, accessed by a `GET` request. The URL for that route looks like this:

```
URI Pattern                         Controller#Action
/events/:event_id/movies/:id/vote   movies#vote
```

This route provides a `vote_event_movie_path` helper, so let's link to that in our view.

`app/views/events/show.html.erb`

```
<h2>Suggested Movies</h2>
<% if @event.movies.any? %>
  <ul>
    <% @event.movies.select { |m| m.persisted? }.each do |movie| %>
      <li>
        <%= link_to movie.title, movie.url %>
        -- Votes: <%= movie.votes.count %>
        -- <%= link_to "Vote", vote_event_movie_path(@event, movie) %>
        | <%= link_to "Delete", event_movie_path(@event, movie), method: :delete, data: { confirm: "Are you sure you want to delete #{movie.title}?" } %>
      </li>
    <% end %>
  </ul>
<% end %>
```

Now to support this action, we need to add it to our `MoviesController`. Inside the `vote` action, we're just going to create a new `Vote` object and associate it with the event and movie passed in as params.

```
# app/controllers/movies_controller.rb

  def vote
    @event = Event.find(params[:event_id])
    @movie = Movie.find(params[:id])

    Vote.create(event: @event, movie: @movie)
    redirect_to @event, notice: "Vote added for #{@movie.title}"
  end
```

All done. Try it out!