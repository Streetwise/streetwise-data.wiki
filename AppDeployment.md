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
1. If not, you need to migrate the database manually
1. Download any updates to the campaign data
   - `get_campaign_data.sh`
1. Run the images command to upload any new data
   - `./manage.py images --src data/ch-data-safety.csv`
1. Test the production app
1. Back up the database again
1. Shut down unused test environments or dynos