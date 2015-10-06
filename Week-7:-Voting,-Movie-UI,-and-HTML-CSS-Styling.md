This week we're going to finish up the voting code, add a UI for movies, and start styling our site with HTML/CSS.

## Development Goal

- Voting model implemented and tested
- Movies displayed on the UI
    - Add new movies to an event
    - Delete movies
- Basic site styles with HTML/CSS/Bootstrap

## Vote Model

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