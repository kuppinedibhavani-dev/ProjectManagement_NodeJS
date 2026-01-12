Understanding Project Management in NodeJS

Q1.Package Managers:
1.1.What is a Package Manager?
A package manager is a tool that helps developers install, update, manage, and remove libraries (packages) required for a project. These libraries are reusable code written by others to solve common problems.
   Example:
     =>Instead of writing authentication logic from scratch, we can install an existing package.
          *npm install express


1.2.Why Do We Need Package Managers in Backend Development?
A.Package managers are needed because backend applications depend on many external libraries.
  =>They help to:
    1.Save development time
    2.Manage dependencies automatically
    3.Ensure correct versions of libraries
    4.Make projects easy to share and run on other systems

1.3.Problems Faced If Package Managers Are Not Used
 A.If package managers are not used:
    =>Developers must manually download libraries
    =>Version conflicts occur easily
    =>Difficult to track dependencies
    =>Project setup becomes slow and error-prone
    =>Team collaboration becomes hard


Q2. NPM (Node Package Manager)
2.1.What is NPM?
A. =>NPM (Node Package Manager) is the default package manager for Node.js.
  =>It is used to install and manage JavaScript packages for backend and frontend projects.

2.2.Why Is NPM Important for Node.js Applications?
A.NPM is important because:
    =>Node.js applications rely heavily on external modules
    =>It provides access to millions of open-source packages
    =>It manages dependencies efficiently
    =>It standardizes project structure

2.3.How NPM Helps in Managing Dependencies
A.NPM:
    =>Installs required packages using npm install
    =>Stores dependency information in package.json
    =>Locks exact versions using package-lock.json
    =>Automatically installs dependencies when running:
       .npm install


Q3. Backend Project Initialization
A.Command Used to Initialize a Backend (Node.js) Project
    =>The command used is:
        .npm init

     =>Explanation of npm init and npm init -y
          .npm init

    =>Starts an interactive process
    =>Asks questions like project name, version, description, author
    =>Creates a package.json file based on user input
         .npm init -y
    =>Skips all questions
    =>Automatically creates package.json with default values
    =>Faster and commonly used by developers



Q4.Files and Folders Created After Project Initialization
A.package.json
   =>Heart of a Node.js project
   =>Stores project metadata
   =>Lists dependencies and scripts
Importance:
   =>Required to install dependencies
   =>Helps others understand and run the project
      
node_modules:
=>Contains all installed packages
=>Automatically created when dependencies are installed

Importance:
  =>Required for the application to run
  =>Can be regenerated anytime using npm install

package-lock.json:
   =>Records exact versions of installed dependencies
   =>Ensures same dependency versions across all systems

Importance:
   =>Prevents “it works on my machine” issues
   =>Improves consistency and security
