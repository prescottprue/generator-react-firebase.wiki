Pick a project name. Everywhere that we use “firething”, replace that with your project name.

## Create Firebase Project
1. Create a new project in the Firebase panel using your project name
1. Get necessary config for project:

#### App Config
1. Go to `Authentication` Tab
1. Click "Web Setup" in the top right corner

#### Cloud Messaging Config
1. Go to `Project Settings > Cloud Messaging`
1. `messagingSenderId` is part of app config
1. For `publicVapidKey`: click "Generate Key Pair"

![Cloud Messaging](https://user-images.githubusercontent.com/2992224/46180304-7d5c5c80-c274-11e8-93a4-4e340f7ec81d.png)

## Enable Services

Confirm the following services are enabled for your Firebase project:

1. Enable Google Sign In Method under Auth tab
1. Enable Firestore Database (test mode) and Real Time Database

## Start Local Project
1. Create a project folder then enter the new folder by running: `mkdir myProject && cd myProject`
1. Now call the generator we installed through yeoman: `yo react-firebase`
1. Answer the prompts:
    * *Github Username* - Your Github Username (leaving it blank will default to "testuser")
    * *Firebase projectId* - Project Id from Firebase config
    * *Firebase apiKey* - API Key from Firebase config
    * *Include redux for local state-management?* - Yes (default)
    * *Use Firestore?* - Yes (default)
    * *Other Features To Include* - All features (default)
    * *What provider which you like to use for CI?* - Gitlab (default)
    * *What service are you deploying to?* - Firebase (default)
1. Install dependencies: `npm i && npm i --prefix functions`
1. Start dev server: `npm start`
