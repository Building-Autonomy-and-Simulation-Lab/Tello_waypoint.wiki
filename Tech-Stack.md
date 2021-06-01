This page is an overview of the technologies/libraries we use for our application and the role they play in helping our application function. Additionally, there will be links to learning material/documentation for each technology in case you have not been exposed to the technology in the past.

If there is a learning resource that really helped you feel free to add it to the docs! Future developers will surely appreciate it.

## Front End

For the frontend, we use C# Winforms to help with building user interfaces (UIs), building the logic for determining what UI to show to a user, and pulling responses from Tello to display for the users. We also use OpenGL to render out the real-time 3D coordinates of Tello.

### C# Winforms

Looking at the code base and working through tutorials will be much more informative and give you a sense of how to best use C# Winforms. If you're unfamiliar with C# Winforms, work through some of the recommend learning resources below:

- [C# Winforms' Official Getting Started Docs](https://docs.microsoft.com/en-us/visualstudio/get-started/csharp/?view=vs-2019)
- [C# Winforms' Official Tutorial](https://docs.microsoft.com/en-us/visualstudio/get-started/csharp/?view=vs-2019)
- [Introduction to C# Winforms](https://www.youtube.com/watch?v=zfz49gjnjcY)

### OpenGL

## Back End

For the backend, our codebase inherits the logic of communicating with Tello Drone via a codebase named TelloLib by Kragrathea. The detail implementation of this logic can be found under TelloLib folder in our Tello_GUI solution. 

