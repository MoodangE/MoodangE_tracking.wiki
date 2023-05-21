# **Web Page**

### Hosting Guide

1. Enter the project and press the web button that looks like </> below.
    
   <img width="600" alt="Untitled 15" src="https://github.com/MoodangE/MoodangE_tracking/assets/71388566/85ec13ca-d57f-4d47-abb5-52893d66e690">

    
2. We will also host it, so check it and click on the app registration (example project name: firebase)
    
   <img width="600" alt="Untitled 16" src="https://github.com/MoodangE/MoodangE_tracking/assets/71388566/e4b89b2e-793c-4ea1-80ea-82b30ffe72e9">

    
3. The code for the connection comes out.
    
    <img width="600" alt="Untitled 17" src="https://github.com/MoodangE/MoodangE_tracking/assets/71388566/ad021986-08d6-4afc-9bc1-00742430f4f4">

    
4. Pre-work completed via src/firebase.js when cloning moodangE_web
(Only key values located in the const firebaseConfig.env_example You can create and populate the .env file as shown in the example.)
    
    ```
    // .env file content

    REACT_APP_REACT_APP_API_KEY=****
    REACT_APP_REACT_APP_AUTH_DOMAIN=****
    REACT_APP_REACT_APP_PROJECT_ID=****
    REACT_APP_REACT_APP_STORAGE_BUCKET=****
    REACT_APP_REACT_APP_MESSAGING_SENDER_ID=****
    REACT_APP_REACT_APP_APP_ID=****
    REACT_APP_REACT_APP_DATABASE_URL=****
    ```
    
5. Install the package below.
    
    ```
    npm i firebase && npm i -g firebase-tools && npm -i -D @types/firebase
    ```
    
6. Log in to firebase.
    
    ```
    firebase login
    ```
    
7. Initialize the local project.
    
    ```
    firebase init
    
         ######## #### ########  ######## ########     ###     ######  ########
         ##        ##  ##     ## ##       ##     ##  ##   ##  ##       ##
         ######    ##  ########  ######   ########  #########  ######  ######
         ##        ##  ##    ##  ##       ##     ## ##     ##       ## ##
         ##       #### ##     ## ######## ########  ##     ##  ######  ########
    
    You're about to initialize a Firebase project in this directory:
    
    ```
    
8. Build and deploy projects manually
    
    ```
    npm run build
    firebase deploy
    ```
    
9. Check through the hosting address.
