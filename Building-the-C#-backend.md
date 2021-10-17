# Overview
Momentum mod's API contains some of the core functionality to creating the games leader board and score tracking. It helps users have favorite maps and even stores/retrieves maps for users while in game. For this reason we have made the decision to move from a nodejs API to a C# Webapp API. This will give us more tools (like a typed language) but overall means we need to re-write the backend.
You'll need to be able to generate secret keys both on your dev environment and from places like Steam and Discord for the build to function correctly. You'll also need to have the database already set up ([[See here if you haven't already | Creating a PostgreSQL datatable ]]).
# Pre-requisites  
- C# IDE (If you're stuck use Visual Studio)
- Docker
- docker-compose
- PostgreSQL database set up
- Repo cloned!
- SSH-Keygen and OpenSSL (Or other SHA key gen tools)
# Building the rewrite
When building the rewrite for your dev environment you'll first need to set up your app.settings and app.development.settings files.
they should look like this: 
``` JSON
{
  "Jwt": {
    "Issuer": "localhost",
    "Key": "asdf...",
    "ExpireTime": 90,
    "RefreshExpireTime": 2,
    "InGameExpireTime": 420
  },
  "SteamApiKey": "asdf...",
  "Twitter": {
    "ApiKey": "ya....",
    "Secret": "asdf.."
  },
  "Twitch": {
    "ClientId": "asdf..",
    "ClientSecret": "asdf..."
  },
  "Discord": {
    "ClientId": "235...",
    "ClientSecret": "asdf.."
  },
  "ConnectionStrings": {
    "Marten": "host=localhost;database=momentum;password=password123;username=userhere"
  }
}  
```
We're going to be filling all the secret keys with our personal development ones. Steam, Twitter, Twitch and Discord you'll all need to get from their respective sites. For the JWT key, we'll need to generate ourselves. Using your SHA key gen tools generate a secret key. If you don't know how to see bellow.

## Creating a SHA key for JWT
``` bash
# Run the following in a elevated command prompt
ssh-keygen -t rsa -b 4096 -m PEM -f jwtRS256.key
# Don't add passphrase
openssl rsa -in jwtRS256.key -pubout -outform PEM -out jwtRS256.key.pub
cat jwtRS256.key
cat jwtRS256.key.pub
```

Take the output of `cat jwtRS256.key`, make sure its all on a single line and put that as your JWT secret key. 

## Getting your PostgreSQL connection string
[[When we set up our PostgreSQL instance | Creating a PostgreSQL datatable ]], we should have created a user and password to access it. We can use that user/password to have our application access the database too. If you'd prefer you can also create a new user that only the application uses. Make sure it has access to the `momentum` data table.
``` JSON
{
 "ConnectionStrings": {
    "Marten": "host=localhost;database=momentum;password=password123;username=userhere"
	}
}
```
