Ytour Codding Convention:

Server side C#:
1.	Properties should always begin with upper Case
2.	Class names should always begin with upper Case
3.	Private variables should always begin with lower case (don't use _ to mark privates)
4.	BL mappings should be under a logic name space (same as the module it's used for)
5.	4 Indent chars.
6.	Function summery is mandatory
7.	Don't commit commented lines – clean up your code before committing
Client side JS:
1.	JS variables and properties should begin with lower Case and then camel case. With one exception – Breeze mapped properties should stay the same as server side upper case 
2.	Directory layout: 
•	Modules
o	Module Name
o	JS
	Directives
	Services
	Factories
	Filters
	Controllers
	Consts
o	Templates
	Partials
o	CSS
	Images
3.	Controllers must use $scope.model (don't put stuff  directly under the scope)
4.	Controllers should have a little logic as possible all the heavy lifting should be done by a service
5.	Function summery is mandatory
6.	4 Indent chars
7.	Don’t put blank lines at the begin block and end block
8.	Don't commit commented lines – clean up your code before committing


Client side CSS:
1.	Class names should always start with lower case (don't use snake case for CSS class names
2.	Make sure you name space your CSS if it's not common
3.	Don't commit commented lines – clean up your code before committing


Client side HTML:
1.	Element attributes are always snake-case
2.	Break lines if the line is too long
3.	Don't use inline CSS in the HTML file (it's allowed only on elements)
4.	Don't commit commented lines – clean up your code before committing


