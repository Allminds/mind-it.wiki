Heroku Deployment

Heroku Login Credentials:
username: rupalig@thoughtworks.com
password: heroku212535

Mongolab Credentials:
username: mindit
email: rupalig@thoughtworks.com
password: heroku212535
db name: mindmaps
Users: 
name- mindit
 password- mindit

Install Heroku toolbelt.

Deployment steps(Through terminal):
1. heroku login
2. git init
3. git add .
4. git commit -am “Your commit message”
5. heroku buildpacks:set https://github.com/AdmitHub/meteor-buildpack-horse.git //If not set already
6. heroku addons:create mongolab
7. heroku config:set MONGO_URL=mongodb://mindit:mindit@ds027308.mongolab.com:27308/mindmaps //Use this only if the url is not set in your heroku account
8. heroku config:set ROOT_URL=http://minditxyz.herokuapp.com
9. heroku config:add ROOT_URL=http://www.mindit.xyz 
10. git remote add heroku git@heroku.com:minditxyz.git
11. git push heroku master

Deployment steps (Through git repository)
1. Select the app
2. Go to the “Deploy” tab
3. Go to the “GitHub” tab
4. Connect app to the GitHub account
5. Check “Automatic Deploys”

Heroku deploys the app on ever push resulting a green build. However, it does not run tests hence we need to use CI.

To add staging environment :-

From Heroku Ui:-
Create a new app.
Add MongoLab add-on in Resources tab.
Connect Github repo from Deploy tab
Add ROOT_URL config variable from Settings tab to  https://<appname>-staging.herokuapp.com/

From command line :-
heroku login
heroku create --remote <appname>-staging
git remote add <appname>-staging https://git.heroku.com/test-staging.git
git push <appname>-staging master



How to deploy to heroku staging:-
You need to do a manual deployment to staging.
Steps:-
Login to heroku
Click on minditxyz app from dashboard.
Go in mindit-staging.
Click on the Deploy tab.
Select which branch to deploy from Manual deployment section, and click on Deploy Branch button.
You can have a look at logs to ensure that the deployment is done.
