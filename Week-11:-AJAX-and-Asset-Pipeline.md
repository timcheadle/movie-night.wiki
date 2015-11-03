# Development Goal

This week we're going to learn how to make our app use AJAX and send data without reloading the page. We'll also learn all about the Rails Asset Pipeline and why it does what it does.

# What is AJAX?

AJAX stands for [Asynchronous Javascript and XML](https://en.wikipedia.org/wiki/Ajax_(programming)). In English, that means your browser can send requests in the background and update the page without requiring reloads. Not only does this mean faster applications, but the user experience can be much improved as well.

The XML part of the name comes from the fact that it uses the `XMLHttpRequest` Javascript object under the hood. You don't actually have to send XML. In fact, usually you're just returning HTML or, more often, Javascript or [JSON](https://en.wikipedia.org/wiki/JSON).

# Rails and AJAX

Good news! You don't have to do much to make Rails play nice with AJAX. Rails comes with a Javascript library called `jquery_ujs` that allows us to easily add AJAX support to our application. Thoughtbot has a [fantastic outline of jQuery UJS](https://robots.thoughtbot.com/a-tour-of-rails-jquery-ujs) in case you'd like to explore more.

In short, we're going to make our `Event` page support voting on movies using AJAX. This will feel more like the web apps you're used to and less like a bunch of static views.

# Voting via AJAX

The first step to supporting AJAX is to change the way our `GET` request for votes is submitted. This step is easy enough; just add `remote: true` to our link.

```html+erb
<td><%= link_to "Vote", vote_event_movie_path(@event, movie), remote: true %></td>
```

This tells Rails to add a `data-remote="true"` attribute to our link HTML, as follows:

```html
<td>
  <a data-remote="true" href="/events/1/movies/2/vote">Vote</a>
</td>
```

The `jquery_ujs` sees this data attribute and transforms that link, telling the browser to send the request via AJAX, asking our Rails server for Javascript instead of HTML. If you look at the logs for this request, you'll see these lines:

```
Started GET "/events/1/movies/1/vote" for 127.0.0.1 at 2015-11-03 15:45:47 -0500
Processing by MoviesController#vote as JS
  Parameters: {"event_id"=>"1", "id"=>"1"}
```

Notice the "as JS" bit on the second line? That's Rails telling you that the request is for Javascript. Now we need to tell our controller to handler that request.

## Handling Javascript requests

In our controller, we're currently only returning HTML (as rendered by our ERB templates). Instead, we want to return HTML if that's necessary, or Javascript if the browser requests Javsacript. That's done with the `respond_to` function.

```ruby
# app/controllers/movies_controller.rb

  def vote
    @event = Event.find(params[:event_id])
    @movie = Movie.find(params[:id])

    @movie.vote(current_user)
    
    respond_to do |format|
      format.html { redirect_to @event, notice: "Voted for #{@movie.title}" }
      format.js
    end
  end
```

As you can see, `respond_to` passes in a `format`, and we can then handle requests for different formats in different ways. Our existing handler for HTML redirects to the `Event` page, so let's keep that one.

We also added a call to `format.js` without any arguments. When written this way, it tells Rails to render the Javascript view for the `Movies#vote` controller action. That view doesn't exist; we have to make it.

## Adding a Javascript view

Just like we can have HTML views (e.g. `index.html.erb`), we can also have Javascript views. They can even use ERB so we can insert Ruby code. Let's create a new one for our `vote` action, called `vote.js.erb`.

Since we're returning Javascript, we want the view to execute JS code that updates the number of votes for the movie we're voting for. We'll use jQuery to replace that table cell with the new data.

```js
$('.movie-list tr[data-movie-id="<%= @movie.id %>"] .vote-count').html("<%= @movie.votes.count %>");
```

Notice that we're telling jQuery to look in the `.movie-list` table for a specific table row, the `tr` with `data-movie-id` set to the movie's ID. We then replace the `.vote-count` element's HTML with the new vote count.

Of course, we need to add those attributes and classes to our `Event#show` page, so let's do that.

```html+erb
<% @event.movies.select { |m| m.persisted? }.each do |movie| %>
  <tr data-movie-id="<%= movie.id %>">
    <td><%= link_to movie.title, movie.url %></td>
    <td class="vote-count"><%= movie.votes.count %></td>
    <td><%= link_to "Vote", vote_event_movie_path(@event, movie), remote: true %></td>
    <td><%= link_to "Delete", event_movie_path(@event, movie), method: :delete, data: { confirm: "Are you sure you want to delete #{movie.title}?" } %></td>
  </tr>
<% end %>
```

All done! Try it out.

## Updating the Vote History table

Oops! We forgot to update our vote history table! As it stands now, it only shows up when we refresh the page. That's a party foul. Let's fix it.

The first step is to turn the vote history table into a partial. Create the following file:

`app/views/events/_vote_history.html.erb`

```html+erb
<% if @event.votes.count > 0 %>
  <h3>Vote History</h3>

  <div class="row">
    <div class="col-md-6">
      <table class="table vote-list">
        <thead>
          <tr>
            <th>User</th>
            <th>Movie</th>
            <th>Vote Date</th>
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

  <hr>
<% end %>
```

Then, replace those lines in `app/views/events/show.html.erb` and put these instead:

```html+erb
<div class="vote-history">
  <%= render 'vote_history' %>
</div>
```

Now that we have vote_history rendering as a partial, we can also use it in the Javascript we're returning when we vote. Essentially we'll tell Rails to render that partial, and tell the browser to replace the `.vote-history` div with that new HTML.

`app/views/movies/vote.js.erb`

```js
$('.movie-list tr[data-movie-id="<%= @movie.id %>"] .vote-count').html("<%= @movie.votes.count %>");

$('.vote-history').html("<%= escape_javascript( render partial: 'events/vote_history' ) %>");
```

Notice that we need to call `escape_javascript()` on our partial. This takes care of escaping all of the quotes, entities, etc. in our HTML so we can use it as a string inside Javascript.

All done! Go try voting and see if the vote history table updates.