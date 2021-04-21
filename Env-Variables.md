# Environment Variables
To use PolyMap, you have to set some Environment Variables.
### Vercel
Simply go to your project and click Settings > Environment Variables
### Self deployed
To set the env variables, simply rename the example.env to .env.local and change the values

## Documentation
```
# The SQL database connection string
DB_CON={"host":"localhost","user":"root","password":"SeCuR3_P42Sw0Rd","database":"map"}"

# The Discord application to use to provide the OAuth login
DISCORD={"clientID":"0000000000000000000000","clientSecret":"ABCDEFGHIJKLMNOPQRSTUVWXYZ"}

# The 'Admin Accounts', who are allowed to edit every region
ALLOW_EVERYTHING=["your@email.com","alice@example.com","bob@example.com"]

# The Algolia search information (please mind the difference between the search api key and the admin one)
NEXT_PUBLIC_ALGOLIA_APPID=your_appid
NEXT_PUBLIC_ALGOLIA_APIKEY_SEARCH=your_search_api_key
NEXT_PUBLIC_ALGOLIA_INDEXNAME=your_index
ALGOLIA_APIKEY_ADMIN=your_admin_api_key


# OPTIONAL

# Learn more about Matomo here: https://matomo.org/
NEXT_PUBLIC_MATOMO_ENABLE=false
NEXT_PUBLIC_MATOMO_CON={"url":"https://your.matomo.instance","siteid":1}
```