# Overview
This is a work-in-progress guide for when the app isn't working as expected. If you were referred here, you're probably looking for the Docker Update section. 

# Docker Update 
These steps are designed to make sure all Docker components are up to date. The standard `docker-compose up --build` command apparently doesn't pull new images, so old ones may stick around on your machine. These are important to update every so often as things do change over time. 

## Step 1. Ensure the app and all Docker dependencies are fully up-to-date. 
Manually check for updates in your Docker and Docker-Compose installations. Guides exist for this online and are OS-dependent. 

## Step 2. Update images
Run these commands to pull the latest images used in Poll Buddy. 
```
docker pull node:current
docker pull node:current-alpine
docker pull node:18-alpine
docker pull node:18
docker pull mongo:latest
docker pull mongo:4
docker pull nginx:latest
docker pull nginx:stable-alpine-perl
docker pull influxdb:1.8
docker pull grafana/grafana:latest
```

# Database Deletion
TODO: Steps to reset the MongoDB and InfluxDB databases. 

# Node Package Update
The frontend and backend both use Node, and both need to be updated separately. These steps should be performed on a new branch and pull requested after, not as a general troubleshooting step but instead as a periodic task to keep the app as up to date as possible. Follow these steps to do so:
1. Open up a terminal on a system with a local Node installation. Docker currently cannot be used for this, but hopefully that will change in the future.
2. `cd` into the `frontend` folder.
3. Run `npm outdated` to view all packages that are outdated.
4. For each package listed:
    1. Check the changelog out on the npm website to make sure there's no obvious breaking changes.
    2. Run `npm install packagename@latest` to update the package to the newest version.
5. (frontend only) Check https://github.com/facebook/create-react-app/blob/main/CHANGELOG.md against the version in `package.json` to see if there's a new version available, and follow the directions on that site to update if so. 
6. Run `npm outdated` again, and make sure it does not list any remaining packages. If it does, follow step 4 again. 
7. Run `npm audit` to check for any vulnerabilities. If none, great! If some, try `npm audit fix` or check Google for possible solutions. Some will not be possible to fix in the frontend due to the way `create-react-app` works, this is okay. Repeat this step until `found 0 vulnerabilities`, or as few as possible. 
8. Test that there are no obvious problems after updating by starting the app and making sure there are no new errors/warnings, and everything looks ok. 
9. `cd` into the `backend` folder.
10. Repeat steps 3, 4, 6, 7 and 8.
11. Test that both frontend and backend work together. 
12. Done!

## Notes
- Must be done with a local Node installation for the time being. Methods do not yet exist for this to be done in Docker at this time. 
- React update: https://github.com/facebook/create-react-app/blob/master/CHANGELOG.md

## Useful Commands
- `npm audit` - Shows what packages have vulnerabilities.
- `npm outdated` - Shows packages that either: the installed version doesn't match the latest valid version based on the semantic version in the package.json file (fix with npm install ?), or the installed/latest valid (?) version is different than the true latest version. 
- `npm install packagename@latest` - Installs the latest version of the specified package and updates the semantic version in package.json.