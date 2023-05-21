![postgres - vexillology_contests](https://github.com/heshammourad/vexillology-contests/assets/21203724/cf1f3d10-a87a-4919-933d-f31a804a45b8)

# Tables
## contest_categories
One-to-many relationship between contests and categories
* **contest_id**
* **category** - string name of category

## contest_entries
Many-to-many relationship between contests and entries
* **contest_id**
* **entry_id**
* **rank** - used to populate the ranking from the winners thread; is not be needed for local voting
* **category** - string name of category; FK in contest_categories

## contests
* **id** - reddit voting thread slug, if available for voting threads; otherwise generated MMMYY string
* **name**
* **date** - month/year of contest
* **env_level** - used to show contests in staging/local back when I had one database, now this whole schema is replicated for staging/local, so the field isn't as useful
* **year_end** - year end contests get some different treatment the `/contests` and `/hallOfFame` pages
* **winners_thread_id** - used to link to and read the winners data, will not be needed for local voting
* **valid_reddit_id** - I wasn't able to find some ancient reddit threads when building the hall of fame, so this indicates we shouldn't link to reddit
* **vote_start**
* **vote_end** - these two fields for the local voting
* **subtext** - this is for the bullet points HTML that we display during voting, might use CMS in the future and get rid of this
* **local_voting** - new voting or not; used for properly display results after voting is over
* **submission_start** - the start of the submission window for local submissions
* **submission_end** - the end of the submission window for local submissions
* **prompt** - the prompt for the contest in Reddit markdown

## entries
* **id** - imgur slug
* **width**
* **height** - use imgur APIs to save the width and height and use them to implement lazy loading, so we don't try to load 50+ images all at once
* **user**
* **description**
* **name** - these three fields were only populated for the winners, but for local voting I copied all the data into here
* **removed** - there's only a single flag with this checked, so I can't remember what this is for
* **submission_time** - timestamp of submission for local submissions
* **modified_by** - the last moderator to modify the status of the entry
* **rejection_reason** - the reason if the status was set to `rejected`
* **submission_status** - enum of `pending`, `approved`, and `rejected`
* **url** - Firebase URL of image

## experiments
Used to enable/disable experimental features
* **name**
* **active** - whether the feature described by the experiment should be active

## users
* **username** - reddit username
* **contest_reminders** - whether the user has signed up for contest reminders
* **moderator** - whether the user has access to moderator functionality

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