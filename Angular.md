The content of this page is written based on the book "Switching to Angular 3rd edition"
Useful links:
https://www.youtube.com/watch?v=k5E2AVpwsko  
About the structure of Angular: https://angular.io/guide/architecture

On the internet, often AngularJS and Angular 1 are used interchangeably to refer to the AngularJS framework. This misconception makes AngularJS experts confused about the Angular versioning. In fact, Angular and AngularJS refers to different framework. AngularJS is the predecessor of Angular.

The main focus of Angular framework is to provide a solid foundation for the development of the UI of our applications.

Being able to extend the valid HTML, Angular's templates with custom elements allow us to use a declarative Domain Specific Language (DSL) to express the structure of the UI and its bindings to the model.


Hot Module Replacement: when a source file is updated, the webpack will auto compile and refresh the browser.

The content includes 3 parts:
1. Essentials
	- Fundamentals of Typescript and OOP
	- Angular fundamentals
	- Displaying data and handling events
	- Components
	- Directives
	- Template-driven forms
	- Reactive forms
	- Consuming HTTP services
	- Routing and Navigation
	- Authentication and authorization
	- Deployment
	- Building realtime, serverless applications with Firebase
2. Advanced Topics:
	- Animations
	- Angular materials
	- Redux 
	- Unit testing
	- Integration testing
3. Final project


Fundamentals of TypeScript and OOP:
- TypeScript is the super of JavaScript
- It is strong typing that means when we declare a variable we need to declare its data type.
- It has object oriented features like class, constructor, interface,.. that JavaScript doesn't have.
- It needs to be transpile to Javascript so browser can understand
- In typescript we can declare a variable in 2 different ways:	
	+ using the 'var' keyword or using the 'let' keyword. The problem with using the 'var' keyword is that unlike other programming language like C, C++, Java, when we use 'var' to declare a variable, it will be available to the nearest function. For example:
	```
	function doSth(){
		for(var i=0; i<5; i++){
			console.log(i);
		}

		console.log("Final:" + i);// this will print 5 in JavaScript but it is not what we want. If we using 'let' instead of 'var' it will issue an error at compile time
	}
	```
- We can use type annotation to set the data type to the variable if we don't know the initial value of the variable by using the syntax: let x:number (or boolean, string, any, number[])

## Components
- To create a new component for the project, the best way is to use the cli command: 
> ng g c component_name.

## Directives: 
	+ We use directives to manipulate the DOM
	+ There are 2 types of directives: structural and attribute. The structural directives are used to modify the structure of the DOM while the attribute directives are used to modify the attributes of DOM elements
	+ ngIf is used to change the structure of the DOM
		+ instead of repeating multple ngIf, we can use ng-template with the hashtag to create the branches. For example:
		```
		<div *ngIf="text.length>0; then withText else noText">
		</div>
		<ng-template #withText>
			Text length is {{text.length}}
		</ng-template>
		<ng-template #noText>
			There is no text entered
		</ng-template>
		```
- Property binding:
	+ We can bind the property of the component to the attribute of the DOM element. For example:
		```
		<h2 [textContent]='title'></h2> // title is the propery of component; textContent is the attribute of the DOM, not HTML
		<img [src]='imgUrl'/> // this is the prefer way of the same declare: <img src={{imgUrl}} /> //{{}} is string interpolation technique and should be used to inject string only
		```
	+ To bind with the attribute of the HTML element instead of DOM element (since some attributes are available in HTML but not in DOM and vice versa, for example the "colspan" is a valid attribute in HTML but not in DOM), we must add 'attr.' before the attribute name. For example:
		```
		<td>
			<tr [attr.colspan]='colSpan'> </tr>
		</td>
		```
- Adding boostraps to Angular app:
	+ Install boostrap using npm: npm install bootstrap --save    // the flag --save is used to add bootstrap as dependencies in package.json. The benefit of adding this to package.json is when other user pull the source code from the repo and use npm install, it will look into the package.json to install only necessary packages.

- Style binding
	+ To find all the properties then search GG for "DOM style object properties"
	+ Example: <button [style.backgroundColor]='isActive? 'blue' : 'white'></button>
- Event binding:
	+ Example: <button (click)="onSave()"></button>
	+ We see that: instead of using square brackets, we use parentheses
	+ To get the event object, we will set the $event as the parameter of the method.
	+ Event Bubbling: is when the event keeps bubbling to the father of the DOM tree. For example, if the button is wrapped in a div, the event will be fired in the button, then bubble up to the div. To stop the Event bubbling, we call "$event.stopPropagation();"

- Event filtering:
	+ instead of catching the keyCode of the $event, we can add the filter right from the event. For example: <button (keyup.enter) = "onKeyEnter()"></button>

- Template variables
	+ We can set a name for an element using # symbol
	+ For example: <input #email (keyup.enter)="onEnter(email.value)"></input>

## Routing
- We can use Router to navigate in our application
- 3 steps to implementing navigation:
	+ configure the routes
	+ add a router outlet
	+ add links
- Configure the routes:
	+ Import RouterModule in app.module.ts file:
	> import { RouterModule} from "@angular/router";  
	``` 
	imports: [RouterModule.forRoot([
		{ 
			path: '',
			component: HomeComponent	
		}
		{
			path: 'students',
			component: StudentListComponent
		}
		{
			path: '**',
			component: NotFoundComponent
		}
	])]
	```
- Router Outlet:  
	+ add the following lines of code into app.component.html:  
	> <router-outlet></router-outlet>


## Consuming HTTP services
- We might need a lite-weight server to serve the data for the Angular app.  
- Open: http://jsonplaceholder.typicode.com to get a fake back-end http server  
- To user http services, we need to import HttpClientModule from "@angular/common/http" in the app.module.ts file
- We use the following command to get the data:  
```
  ...
  studentDataUrl = "assets/data.json";

  constructor(private http: HttpClient) {
    this.getStudentData().subscribe(data => {
      console.log(data);
    });
  }

  getStudentData() {
    return this.http.get(this.studentDataUrl);
  }
  ...
```