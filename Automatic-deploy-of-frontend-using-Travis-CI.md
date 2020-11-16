# We were unable to verify that our automatic deploy of the frontend was successful, as we had reached our build quota 7 days before sprint 3 was due. 

Our strategy for the automatic deploy was to have Travis deploy the backend, and then run [deploy_frontend.sh](https://github.com/McGill-ECSE321-Fall2020/project-group-13/blob/master/deploy_frontend.sh). Deploying the backend would have authenticated the Travis shell and it would have been able to git push to the Heroku repository, which would have deployed the frontend.

### More details about automatic deploy:
Our use of the **_git subtree push --prefix project-group-13-frontend/ heroku master_** command came from the fact that nodeJs apps (like the one we created using VueJS) requires the push to be at the top level of the project, where the package.json file is located.

![TravisCI build quota reached](https://scontent-lga3-1.xx.fbcdn.net/v/t1.15752-0/p280x280/125206663_3785533018164839_3016361491213582796_n.png?_nc_cat=104&ccb=2&_nc_sid=ae9488&_nc_ohc=SCuPXcOzo_sAX8KQvWC&_nc_ht=scontent-lga3-1.xx&oh=1f92b5f08923020127fabc5ea4cb23f4&oe=5FD67142)