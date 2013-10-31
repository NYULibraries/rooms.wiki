Where you are in the world will affect how you apply to certain policies like "you can only make one reservation per day." This especially becomes an issue when a system is comparing when you made the reservation to what it considers the current time. A server-side application knows nothing about the user's location, except maybe some complex and lossy information through IPs. So of course it uses its own local time, or a preset timezone.

This can become an issue when, as described above, the app needs to know if the current user has performed an action "today." Well if I made a reservation for a room in California at 11pm on Nov 1st, which is 2am Nov 2nd in New York where my application sits, I will not be able to make a reservation for all of Nov 2nd. Though I believe I made my reservation on Nov 1st and according to the policy should be able to make another reservation I can't and am stumped and annoyed at this crummy application.

Let me discuss a little about how this application deals with timezone issues like these.

## What isn't a timezone issue

Before I dive into timezones, know what is _not_ a timezone issue. 

These rooms all exist at physical locations and need to be physically in use at these locations to be booked, so if I'm in Lagos or Shanghai or Boise, if I book a room in New York for 5pm, that is 5pm in New York. Everyone trying to book that room after no matter where they are will see that the 5pm time slot is unavailable. 

Also I cannot book a room that is in the past. Now this makes sense enough if I'm in New York and it's 11am and I want to book a room for 10:30am in New York... no don't be silly. But if I am in Sofia at 11am and I want to book a room for London at 10:30am, unfortunately I am limited by what this application considers my local time and 10:30am is in the past. Given that teleportation is still in alpha testing this will only logically become an issue for someone booking rooms for others across timezones. If this becomes desired functionality each room will have to be assigned a timezone and add much to the level of complexity. No there yet...

### Ignore timezone for reservation start to end range

Because of the above described problem all start and end dates are stored timezone neutral, that is 5pm is just 5pm, no matter what.

## Get the client-side timezone

Now that we know what are issues and what aren't, let's look at the solution.

[Temporal](https://github.com/jejacks0n/temporal) is a nifty lightweight JavaScript library that detects the client's timezone and sets a cookie containing this information so that the server can see it.

See the gem README itself for instructions installing, but once installed I just added this line to the my CoffeeScript:

	detected_zone = Temporal.detect()
	
And this automatically sets a cookie called `timezone` containing the timezone name in a way Ruby understands. This allowed me to add the following to my `application_controller.rb`:

	before_filter :set_timezone  
	after_filter :set_timezone

	def set_timezone
		Time.zone = cookies[:timezone] || 'Eastern Time (US & Canada)'
	end

So we default the user to Eastern Time when there is no JavaScript or before the JavaScript has been loaded, which is always the case initially. The problem this causes is that when an international user first visits the page they may see a "past" reservation as "current," but on reload or on the very next action (which covers making reservations) the app knows the user's timezone and applies the policies accordingly.

## In views

Because we now know the user's timezone the view helpers for displaying the default time have been changed from `Time.now` to `Time.zone.now`. This change is also in the `is_in_past?` method which determines if a timezone is the past and displays it as unavailable.

## In the model

In the `reservation.rb` model there are a few timezone specific functions.

### Add timezones to database

I've implemented a `before_save` action which sets the timezone the reservation was created and deleted in. This is just to help clarify what might've happened to admins trying to troubleshoot confused users.

	def populate_timezones
		if new_record?
		  self.created_at_timezone ||= Time.zone.name
		else
		  if self.deleted?
		    self.deleted_at_timezone ||= Time.zone.name
		  end
		end
	end

It merely sets the `created_at_timezone` attribute to the current timezone if it's a new record and sets the `deleted_at_timezone` similarly if the record was deleted.

### Reservations scopes scoped for timezone

When trying to scope a user's reservations for display as "past" or "current" we need to take into account the timezone:

	scope :current, lambda { where("end_dt > ?", Time.zone.now.strftime("%Y-%m-%d %H:%M")) }
	scope :past, lambda { where("end_dt <= ?", Time.zone.now.strftime("%Y-%m-%d %H:%M")) }
	scope :one_week, lambda { where("start_dt > ?", (Time.zone.now - 1.week).strftime("%Y-%m-%d %H:%M")) }
	scope :one_month, lambda { where("start_dt > ?", (Time.zone.now - 1.month).strftime("%Y-%m-%d %H:%M")) }

### Indexing a created_at_day field in ElasticSearch

When indexing a reservation into ElasticSearch we set a `created_at_day` attribute which is primed for comparing to the date the next reservation is created to make sure more than one reservation is not created on the same day:

	mapping do 
	...
		indexes :created_at_day, :as => 'created_at.in_time_zone.strftime("%Y-%m-%d")', :index => :not_analyzed, :type => 'date'
	...
	end

Because of this indexed field we can ask the simple question:

	def made_today?
		reservation_on_day?("created_at_day", Time.zone.now.strftime('%Y-%m-%d'))
	end

### Finding existing reservations

Reservation ranges should be timezone neutral and are in ElasticSearch because we've massaged that data to leave out timezone. However when `Time.zone=` is called in Rails all date and time functions become timezone sensitive so that the start date of a reservation as parsed by a `DateTime.new` call will become something like `2013-01-01 11:00:00 -0400`. So when I'm trying to compare this date to my existing ElasticSearch date I need to perform a simple function to neutralize that:

	start_dt = self.start_dt.to_datetime.change(:offset => "+0000")
	end_dt = self.end_dt.to_datetime.change(:offset => "+0000")

Fine, not pretty, but fine.

### Finding existing reservations for creating scheduled closure

When I create a scheduled closure (or block according to the model) I need to find all the conflicting reservations so I can delete them. As an admin I can create a block from Oct 1-Nov 1 even though it's now Oct 15. I don't want to waste time finding reservations that are in the past so I make sure to include this filter:

	existing_reservations = Reservation.tire.search :load => { :include => 'user' }  do 
	...
		filter :range, :end_dt => { :gte => Time.zone.now.to_datetime.change(:offset => "+0000") } if is_block
	...
	end



