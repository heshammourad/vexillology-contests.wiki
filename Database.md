![postgres - vexillology_contests](https://github.com/heshammourad/vexillology-contests/assets/21203724/1c7a9041-2173-4cae-b936-f7cf7d44a035)

# Tables
## contests
* **id** - reddit voting thread slug, if available
* **name**
* **date**
* **env_level** - used to show contests in staging/local back when I had one database, now this whole schema is replicated for staging/local, so the field isn't as useful
* **year_end** - year end contests get some different treatment the `/contests` and `/hallOfFame` pages
* **winners_thread_id** - used to link to and read the winners data, will not be needed for local voting
* **valid_reddit_id** - I wasn't able to find some ancient reddit threads when building the hall of fame, so this indicates we shouldn't link to reddit
* **vote_start**
* **vote_end** - these two fields for the local voting
* **subtext** - this is for the bullet points HTML that we display during voting, might use CMS in the future and get rid of this
* **local_voting** - new voting or not; used for properly display results after voting is over

## contest_categories
* **contest_id**
* **category** - string name of category

## contest_entries
* **contest_id**
* **entry_id**
* **rank** - used to populate the ranking from the winners thread, will not be needed for local voting
* **category** - string name of category; FK in contest_categories

## entries
* **id** - imgur slug
* **width**
* **height** - use imgur APIs to save the width and height and use them to implement lazy loading, so we don't try to load 50+ images all at once
* **user**
* **description**
* **name** - these three fields were only populated for the winners, but for local voting I copied all the data into here
* **removed** - there's only a single flag with this checked, so I can't remember what this is for

## users
* **username** - reddit username
* **contest_reminders** - whether the user has signed up for contest reminders

## votes
* **contest_id**
* **entry_id**
* **username** - voter's reddit username
* **rating**
* **last_modified** - this is currently time_created, need to update the trigger so it updates the date properly

# Views
## hall_of_fame
This pulls entry and contest data for flag winners used to populate the [hall of fame page](https://www.vexillologycontests.com/hallOfFame). It has been updated to pull the data from the local voting contests as well.

## contests_summary
This view has the rank of each locally voted entry, and applies the necessary tiebreaks. Used to populate the rank after voting is over.