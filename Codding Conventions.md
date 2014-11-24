# Ytour Codding Convention:

## Server side C#:
* Properties should always begin with upper Case
* Class names should always begin with upper Case
* Private variables should always begin with lower case (don't use _ to mark privates)
* BL mappings should be under a logic name space (same as the module it's used for)
* Use 4 Indent chars
* Function summery is mandatory
* Don't commit commented lines – clean up your code before committing

## Client side JS\AngularJS:
* JS variables and properties should begin with lower Case and then camel case. With one exception – Breeze mapped properties should stay the same as server side upper case 
* Controllers must use $scope.model (don't put stuff  directly under the scope)
* Controllers should have a little logic as possible all the heavy lifting should be done by a service
* Function summery is mandatory
* use 4 Indent chars
* Don’t put blank lines at the begin block and end block
* Don't commit commented lines – clean up your code before committing

## Directory layout
* Modules
    * ModuleName
        * JS
            * Controllers
            * Directives
            * Filters
            * Services
            * Consts
        * Templates
            * Partials
        * CSS
            * Images

## Client side CSS:
* Class names should always start with lower case (don't use snake case for CSS class names
* Make sure you name space your CSS if it's not common
* Don't commit commented lines – clean up your code before committing


## Client side HTML:
* Element attributes are always snake-case
* Break lines if the line is too long
* Don't use inline CSS in the HTML file (it's allowed only on elements)
* Don't commit commented lines – clean up your code before committing


