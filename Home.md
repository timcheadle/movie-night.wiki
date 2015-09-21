Welcome to the Next Level Rails app wiki!

# Homework

## End of Week 4:

- Finish implementation of the `Event`, `Movie`, and `Vote` models
- Make the following work as expected in the Rails console:

```
event = Event.create(location: "My House", occurs_at: 14.days.from_now)

event.movies << Movie.create(title: "Tron", url: "tron.com")
event.movies << Movie.create(title: "Ghostbusters", url: "ghostbusters.com")

event.movies.count  # should be 2

Vote.create(event: event, movie: event.movies.first, person: "Dude")
Vote.create(event: event, movie: event.movies.first, person: "Donny")
Vote.create(event: event, movie: event.movies.first, person: "Walter")

event.movies.first.votes.count  # should be 3
```

- Extra credit: Validate that every `Movie` has an `Event`, and make sure every `Vote` has a `Movie` and an `Event`
- Extra extra credit: Implement Event#winning_movie` to tabulate the votes