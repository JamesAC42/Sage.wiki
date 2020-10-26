# Sage Wiki for Contributors

## What is Sage?

Sage is a web platform for creating interactive, real time dashboards and data visualizations. Users provide Sage with REST endpoints from which the software will gather the data. Users are given an interactive space to design custom dashboards that make their data easy to digest and share. Sage publishes the dashboards and handles keeping the data up-to-date. 

## Stack

### Front End

- [React.js](https://reactjs.org/docs/getting-started.html) - UI framework
- [React Redux](https://react-redux.js.org/introduction/quick-start) - State management
- [Sass](https://sass-lang.com/guide) - Style sheets

### Back end

- [Node.js](https://nodejs.dev/learn) - Web and data server
- [Express.js](https://expressjs.com/en/starter/installing.html) - Routing
- [Redis](https://redis.io/documentation) - Cache
- [PostgreSQL](https://www.postgresql.org/) - Relational database

## Structure

- Sage consists of a front-end application, a web server, and a data server.
- The front-end application is what the user interacts with to manage their account and create/ view dashboards.
- The web server handles client requests. It reads and writes information to the database and the cache.
- The data server handles retrieving data from the endpoints associated with each dashboard. It writes to the cache.

![Flowchart illustrating architecture of the application](https://i.imgur.com/uHLDXG1.png)

## Development setup

- In order to contribute to this project, you will need the proper environment setup.

1. Things to install:
- git
- node.js
- npm
- redis
- PostgreSQL
2. Fork the repository and clone your fork to your machine.
3. Open your terminal and navigate to the root folder of Sage
4. Run `npm install` in the root
5. `cd` into the client folder and run `npm install` again
6. Run your PostgreSQL server and create a database called `sage`
7. Create the tables in your PostgreSQL database using the SQL in `tables.sql`
8. Create a file in the root folder called `auth.json`
9. Copy and paste the following inside the file, replacing `[username]` and `[password]` with the username and password you created when installing PostgreSQL

```
{
    "username": [username],
    "password": [password]
}
```

10. You are now ready to run the application

## Running the application

1. Make sure both the redis server and the PostgreSQL server are running
2. Open two instances of your preferred terminal. In one, navigate to the root folder of Sage. In the other, navigate to the client folder of Sage.
3. In the root, run `npm run dev`. This will start the web server
4. In the client, run `npm start`. This will start the react development server.
5. Open `localhost:3000` in a browser and you should see the application.

## Making contributions

- After you make changes and are ready to commit them

1. `git add .` - will stage all changes for commit. Alternatively, replace `.` with the name of the individual file/ folder you want to include. You can also use `git status` to see current changes.
2. `git commit -m "Brief description of the commit"` - Commits the changes
3. `git push origin master` - Will push all commits you've made up to this point.
4. Create a pull request to merge your changes.

- If you want to get the latest version of the project to your local fork, do this:

1. First make sure you have the remote location for both your own fork and the main repo. Run `git remote -v` to check. There should be both an `origin` source and an `upstream` source. The origin should point to your fork, while upstream should point to the main `https://github.com/JamesAC42/Sage.git`. If upstream does not exist, run `git remote add upstream https://github.com/JamesAC42/Sage.git` to add it.
2. Switch to your master branch if you aren't already on it, `git checkout master`
3. Run `git fetch upstream` to get the latest from the upstream source.
4. Run `git merge upstream/master` to merge the latest to your fork