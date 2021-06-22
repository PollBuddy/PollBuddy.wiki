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
docker pull mongo:latest
docker pull nginx:latest
docker pull influxdb:1.8
docker pull grafana/grafana:latest
```

# Database Deletion
TODO: Steps to reset the MongoDB and InfluxDB databases. 

# Node Package Update
TODO: Steps to update Node packages. 

## Notes
- Must be done with a local Node installation for the time being. Methods do not yet exist for this to be done in Docker at this time. 
- React update: https://github.com/facebook/create-react-app/blob/master/CHANGELOG.md

## Useful Commands
- `npm audit` - Shows what packages have vulnerabilities.
- `npm outdated` - Shows packages that either: the installed version doesn't match the latest valid version based on the semantic version in the package.json file (fix with npm install ?), or the installed/latest valid (?) version is different than the true latest version. 
- `npm install packagename@latest` - Installs the latest version of the specified package and updates the semantic version in package.json.