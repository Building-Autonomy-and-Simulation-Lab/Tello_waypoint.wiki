This page is an overview of the technologies/libraries we use for our application and the role they play in helping our application function. Additionally, there will be links to learning material/documentation for each technology in case you have not been exposed to the technology in the past.

If there is a learning resource that really helped you feel free to add it to the docs! Future developers will surely appreciate it.

## Front End

### React.js

The core of the application has been built on React.js and the very helpful open-source boilerplate tool, `create-react-app`.

To briefly explain, React.js helps with building user interfaces (UIs), building the logic for determining what UI to show to a user, and pulling data to populate the UI.

Looking at the code base and working through tutorials will be much more informative and give you a sense of how to best use React. If you're unfamiliar with React, work through some of the recommend learning resources below:

- [React's Official Getting Started Docs](https://reactjs.org/docs/getting-started.html)
- [React's Official Tutorial](https://reactjs.org/tutorial/tutorial.html)
- [Fullstack Open: Introduction to React](https://fullstackopen.com/en/part1)
- [Build an Expense Tracker in React](https://www.youtube.com/watch?v=XuFDcZABiDQ&feature=youtu.be)

## Back End

For the backend, our codebase relies on Google Firebase to do much of the heavy lifting. By using Google Firebase, and its accompanying React libraries, we're able to focus on our business logic without having to worry too much about the exact workings of various other services. The following section highlights the Google Firebase services we're using, and how we are using them.

### Google Authentication

Our users are required to create and have a Google account to use the application. As a result, we can rely on Google's authentication and login system without having to write the logic and manage security ourselves. This is _huge_, as security and user management can quickly become a headache without dedicated engineers who keep up with the cybersecurity space and industry best practices.
