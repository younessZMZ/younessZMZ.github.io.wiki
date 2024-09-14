# Deploy to Heroku
## 1. Create a GitHub repository:
a. Go to GitHub (https://github.com/) and log in to your account.

b. Click the "+" icon in the top-right corner and select "New repository".

c. Name your repository (e.g., "resume-matcher-fastapi").

d. Choose whether to make it public or private.

e. Don't initialize with a README, .gitignore, or license as you already have your project files.

f. Click "Create repository".

## 2. Push your local project to GitHub:
a. Make sure your project contains Profile file, if not, create a file named Procfile and put this content inside of it:
```web: uvicorn main:app --host=0.0.0.0 --port=${PORT:-5000}```

Open a terminal in your project directory and run the following commands:
```
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/your-username/resume-matcher-fastapi.git
git push -u origin main
```

## 3. Create a Heroku app:
a. Log in to your Heroku account (https://dashboard.heroku.com/).

b. Click "New" and then "Create new app".

c. Choose a unique name for your app and select your region.

d. Click "Create app".

## 4. Connect your Heroku app to GitHub:
a. In your Heroku app dashboard, go to the "Deploy" tab.

b. In the "Deployment method" section, click "GitHub".

c. Connect your GitHub account if you haven't already.

d. Search for your repository and click "Connect".

## 5. Enable automatic deploys:
a. Scroll down to the "Automatic deploys" section.

b. Choose the branch you want to deploy (usually "main").

c. Click "Enable Automatic Deploys".

## 6. Configure your Heroku app:
a. Go to the "Settings" tab in your Heroku app dashboard.

b. In the "Buildpacks" section, click "Add buildpack".

c. Select "Python" and save changes.


# Problems and Fixes:
During deployment, heroku logs may raise this error if the format of Procfile isn't good:
**Push failed: cannot parse Procfile.**
To fix it, delete Procfile, and create a new one editing it with Notpade++ and write the content manually to avoid including any special characters.