# Developing Ave
## Getting Started
To begin, you're first going to need all the dependencies to run Ave. Thankfully, due to Ave being built in NodeJS, that's fairly straightforward. (This assumes that the source has already been downloaded / cloned somewhere. All commands are to be run within the source folder.)

1. Install Node.JS from <http://nodejs.org>.
2. In command line:
  1. Run `npm install`
  2. Run `npm start`

This will launch Ave, after installing all the required dependencies.

At this point, you're free to make your changes and submit pull requests!

> As of Ave 0.4, the following steps will also be required prior to running `npm start`:

> 1. Go to https://firebase.google.com and sign in with your Google account.
> 2. Create a new (free) Firebase project (name it whatever you wish).
> 3. In the Firebase project's Authentication section, the following sign-in methods should be enabled:
>   - Anonymous
>   - Email / Password
> 4. In the Ave development environment, create a new file (in the root directory) called `config.json`.
> 5. Using the following template, replace text in <>s with your Firebase project's API details:

> ```
{
    "apiKey": "<API_KEY>",
    "authDomain": "<PROJECT_ID>.firebaseapp.com",
    "databaseURL": "https://<DATABASE_NAME>.firebaseio.com",
    "storageBucket": "<BUCKET>.appspot.com"
}
```

> (In most cases, `<DATABASE_NAME>` and `<BUCKET>` will be the same as the `<PROJECT_ID>`.)