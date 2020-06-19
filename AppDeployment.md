The following deployment steps are involved in a new release of the Streetwise app:

1. Complete functionality testing on stage
1. Run load testing on stage
1. Update version in README
1. Merge any outstanding PRs to master
1. Update the Git Tag
1. Back up the database
1. Push the release on Heroku from master
1. Check that the migration has completed
   - `manage.py deploy` command
   - If not, you need to migrate the database manually
1. Purge the CloudFlare cache.
1. Download any updates to the campaign data
   - `get_campaign_data.sh`
1. Run the images command to upload any new data
   - `./manage.py images --src data/ch-data-safety.csv`
1. Test the production app
1. Back up the database again
1. Shut down unused test environments or dynos

## Scripts

We have a few scripts in the `data` folder for various actions:

**get_campaign_data.sh**

Sets the permissions (ACLs) and downloads latest image database from our bucket.

**get_local_votes.sh**

Collects vote results using `curl` from your local instance.

**get_votes.sh** <url> <apikey>

Collects results from a remote instance.

**set_acls.sh**

Ensures that the images in the buckets are set to public.

## Backups

You can find (and make) backups of the database in the Heroku apps Resources section. For restoring a backup of the data from production to stage, this handy command is available:

`heroku pg:backups:restore streetwise-app::b008 DATABASE_URL --app streetwise-stage`
