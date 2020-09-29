Voter demographics
* To access the voter demographics the user needs to have permission to access the production database.
* This data is stored in the Sessions table, which is currently not exposed by any API

The relevant query for getting this data is as follows:

```
select
count(*) as count,
response->>'age' as age,
response->>'gen' as gen,
response->>'can' as can
from sessions
where response is not null
group by(response->>'age', response->>'gen', response->>'can')
order by count desc;
```

The production database access code is stored as configuration variable in the Heroku account for streetwise.