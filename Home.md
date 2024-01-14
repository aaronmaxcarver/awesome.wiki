**Welcome to the awesome wiki! :sunglasses: :notebook_with_decorative_cover:** (_homage to [https://github.com/sindresorhus/awesome](https://github.com/sindresorhus/awesome)_)

## Wiki Contents
* [(0/Home) Learning to build cloud software products](https://github.com/aaronmaxcarver/awesome/wiki)
* [(1) The Electricity Metaphor](https://github.com/aaronmaxcarver/awesome/wiki/(1)-The-Electricity-Metaphor)
* [(2) Startups](https://github.com/aaronmaxcarver/awesome/wiki/(2)-Startups)
* [(3) Building Products](https://github.com/aaronmaxcarver/awesome/wiki/(3)-Building-Products)
* [(4) Building Cloud Software](https://github.com/aaronmaxcarver/awesome/wiki/(4)-Building-Cloud-Software)
* [(5) Theory and practice of the development of "Programming Systems Products"](https://github.com/aaronmaxcarver/awesome/wiki/(5)-Wisdom-and-Theory-for-building-Programming-Systems-Products)
* [(6) Top Three Factors for choosing a Co-Founder](https://github.com/aaronmaxcarver/awesome/wiki/(6)-Top-Three-Factors-for-choosing-a-Co%E2%80%90Founder)

---
# Learning to build cloud software products

## Do CS50
* [CS50](https://cs50.harvard.edu/x)

## Build your own software projects after CS50

### A nice starter language
* JavaScript 
  * Courses (pick any one of these)
    * [Academind's JavaScript - The Complete Guide](https://www.udemy.com/course/javascript-the-complete-guide-2020-beginner-advanced/)
    * [Stephen Grider's Modern JavaScript Bootcamp](https://www.udemy.com/course/javascript-beginners-complete-tutorial/)
    * [Brad Traversy's Modern JavaScript course](https://www.udemy.com/course/modern-javascript-from-the-beginning/)
  * Also
    * Nice notes and practice questions - [W3 School JavaScript](https://www.w3schools.com/js/default.asp)
  * References
    * Complete (and awesome) documentation of JavaScript in the browser - [MDN](https://developer.mozilla.org/en-US/), e.g. for [how to push onto an array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/push)

### A nice starter stack
* **Frontend**
  * React via [Create React App](https://create-react-app.dev/)
      * Super quick intros - [Mosh](https://www.youtube.com/watch?v=SqcY0GlETPk) and [Web Dev Simplified](https://www.youtube.com/watch?v=Rh3tobg7hEo)
      * Quick intro - [Net Ninja's Full Modern React Tutorial](https://youtube.com/playlist?list=PL4cUxeGkcC9gZD-Tvwfod2gaISzfRiP9d)
      * Read the [React Docs](https://react.dev/) and build the tic-tac-toe example app
      * Longer intro - pick either of:
        * [Academind's React- The Complete Guide](https://www.udemy.com/course/react-the-complete-guide-incl-redux/)
        * [Stephen Grider's Modern React with Redux](https://www.udemy.com/course/react-redux/)
      * [Optional] Go deep course - [Kent C. Dodds' Epic React](https://epicreact.dev/)
  * [Tailwind CSS](https://tailwindcss.com/)
    * [Net Ninja's Tailwind CSS Tutorial](https://youtube.com/playlist?list=PL4cUxeGkcC9gpXORlEHjc5bgnIi5HEGhw)
  * At some point, switch from Create React App to [Vite](https://vitejs.dev/)
  * At some point, start using TypeScript ([Net Ninja Tutorial Playlist](https://www.youtube.com/playlist?list=PL4cUxeGkcC9gNhFQgS4edYLqP7LkZcFMN))
* **Backend - Server**
  * [Node.js](https://nodejs.org/en) + [Express](https://expressjs.com/)
    * [Net Ninja's Node.js Crash Course Tutorial](https://youtube.com/playlist?list=PL4cUxeGkcC9jsz4LDYc6kv3ymONOKxwBU)
    * [Academind's NodeJS - The Complete Guide](https://www.udemy.com/course/nodejs-the-complete-guide/)
  * If you want to use Python instead of JavaScript for the backend, use [FastAPI](https://fastapi.tiangolo.com/). Just go use the FastAPI docs, they're amazing.
  * Docker - see this [page](https://github.com/aaronmaxcarver/awesome/wiki/Docker-%E2%80%90-Images-and-Containers)
* **Backend - Database**
  * [PostgreSQL](https://www.postgresql.org/)
    * [pgadmin](https://www.pgadmin.org/download/) - a GUI for interacting with a postgres database
    * [Stephen Grider's SQL and PostgreSQL: The Complete Developer's Guide](https://www.udemy.com/course/sql-and-postgresql/)
  * [MongoDB](https://www.mongodb.com/) ([NoSQL](https://www.mongodb.com/nosql-explained))
    * [MongoDB Compass](https://www.mongodb.com/products/compass) - a GUI for interacting with a MongoDB database
    * [Net Ninja's Complete MongoDB Tutorial](https://www.youtube.com/playlist?list=PL4cUxeGkcC9h77dJ-QJlwGlZlTd4ecZOA)

### Git
* At some point, you'll want to use version control. When that happens, learn about Git and GitHub. Choose either of these:
  * [Academind's Git & GitHub Bootcamp](https://www.udemy.com/course/git-github-practical-guide/)
  * [Colt Steele's Git & GitHub Bootcamp](https://www.udemy.com/course/git-and-github-bootcamp/)
* The [Pro Git Book](https://git-scm.com/book/en/v2) is a complete reference handbook for Git

### Full-stack
* One gets to choose the components of a stack when doing "full stack" development
* Typically a frontend framework, backend framework, and database comprise the major components 
* Developers sometimes use acronyms to describe their stacks, though these are neither parallel nor exhaustive descriptions. For example, it's common to also use a PostgreSQL database with a stack but to leave the "P" out of the acronym (e.g. because "MERNP" sounds dumb)
* Some common [stack acronyms](https://gist.github.com/Potherca/9552ff58fbbb026cec425fc528457e40) are:
  * "FARM" - **F**ast**A**PI, **R**eact, **M**ongoDB (thus a Python server and a NoSQL Database)
  * "MERN" - **M**ongoDB, **E**xpress, **R**eact, **N**ode.js (thus a JavaScript server and a NoSQL database)
  * "MEAN" - **M**ongoDB, **E**xpress, **A**ngular, **N**ode.js
  * "LAMP" - **L**inux, **A**pache, **M**ySQL, **P**HP (old school stack used in projects like v1 of thefacebook.com)
* Some recommendations:
  * ~3 hours - [Net Ninja MERN Stack Crash Course Tutorial](https://www.youtube.com/playlist?list=PL4cUxeGkcC9iJ_KkrkBZWZRHVwnzLIoUE)
  * ~20 hours - [The MERN Fullstack Guide by Academind](https://www.udemy.com/course/react-nodejs-express-mongodb-the-mern-fullstack-guide/learn)

### Deploying to the cloud
* All things AWS... (section to be written)

### Books to read
* **For JavaScript:** At some point (probably after you've used JavaScript for dozens of hours with lots of successes and failures), a single cover-to-cover read of [JavaScript: The Definitive Guide](https://www.amazon.com/JavaScript-Definitive-Most-Used-Programming-Language-dp-1491952024/dp/1491952024) is recommended. Double-check that you're buying whatever the newest version is.
* **For Wisdom:** [The Mythical Man-Month](https://www.amazon.com/Mythical-Man-Month-Software-Engineering-Anniversary/dp/0201835959/ref=sr_1_1?keywords=mythical+man+month&qid=1638923195&sr=8-1)
* **For Theory:** [Designing Data-Intensive Applications](https://www.amazon.com/Designing-Data-Intensive-Applications-Reliable-Maintainable/dp/1449373321/ref=sr_1_3?crid=40FWN4GTBT0M&keywords=building+data+intensive+applications&qid=1638923766&sprefix=buildind+data+inten%2Caps%2C207&sr=8-3)
* **For thinking through examples of designing web software systems:** [System Design Interview](https://www.amazon.com/System-Design-Interview-insiders-Second/dp/B08CMF2CQF/ref=sr_1_1?crid=33XDLLA5COZ9A&keywords=system+design+interview&qid=1638923546&sprefix=system+design+in%2Caps%2C206&sr=8-1)
