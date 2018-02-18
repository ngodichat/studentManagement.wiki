This web app is developed using the following technologies:
1. Angular for the Client side
2. NodeJS for the Server side

To setup, follow these instructions:
1. Install NodeJS from the link: https://nodejs.org/en/download/
2. Using the following command to install necessary packages:
> npm install angular@latest  
> npm install -g @angular/cli@latest  
> npm install -g typescript@^2.6  
> npm install -g @angular/animations  
> ... //Install all necessary packages
3. After that, you can create a new project using the following command:
> ng new project_name


## Auto Generator  
https://github.com/ericmdantas/generator-ng-fullstack  

## IDE
2 options:
### I. USING SUBLIME TEXT
1. Download sublime text 3 from the following URL: https://www.sublimetext.com/3
2. Open Sublime text and hit Ctr + Shift + P then type "Install package"
3. Then type: "Typescript" and wait for the installation to complete then restart Sublime text.
4. Repeat step 2 and 3 to install Typescript autocomplete
5. From Sublime text find Preferences > Settings > Syntax Specific (User) then type:
```
{
  "tab_size": 2,
  "translate_tabs_to_spaces": true
}
```
6. Repeat step 2 and 3 to install tern_for_sublime to support ES6 (https://medium.com/@nicklee1/configuring-sublime-text-3-for-modern-es6-js-projects-6f3fd69e95de)
7. From Sublime text find Preferences > Package Settings > Tern > Setting (User) then type:
```
{
    "tern_argument_hints": true,
    "tern_argument_completion": true
}
```
8. Creat a file name .tern-project in the root folder of the project with the following content:
```
{
  "libs": [
    "browser"
  ],
  "plugins": {
     "node": {},
     "modules": {},
     "requirejs": {},
     "es_modules": {},
     "jasmine": {}
  }
}
```

### II. USING VS CODE (prefer option)
Download VS Code from the following URL: https://code.visualstudio.com/docs/?dv=win
Link to support creating custom snippets: https://codepen.io/mrmlnc/pen/GqrqPg


1. To start a new project, type the following command: "ng new hello-world" to create a new Angular project.
2. Open the cmd window in the hello-world folder
3. Type "_ng serve_" to start the server. If you want the angular page accessible from other devices, open the package.json file and change the "start" option from "_ng serve_" to "_ng serve --host 0.0.0.0_". Then instead of typing "_ng serve_" to start the app, type "_npm start_".
4. Now you can access the newly created app from the browser at the address: http://localhost:4200

## Structure of the project:
1. Folder e2e mean End to End. This is where we write end to end test or application. These tests are used to simulate the real users.
2. Node_modules to store all the 3rd party libraries that our applications may depend on. 
3. Src folder to store our actual source code of the app.
3.1. Within the Src folder is App folder. In this folder, we have at least a module and a component file.
3.2. Assets folder to store assests of the app such as images, sounds,...
3.3. Environment folder