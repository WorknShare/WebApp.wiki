Middlewares are located in `app/Http/Middleware`.  


### ChangedPasswordMiddleware ###

This middleware checks if the employee has to change his password and redirects to the password change prompt page if needed. **This middleware must be run after the `auth:admin` middleware!**  

**Name: ** `password`  
**Usage: ** `$this->middleware('password');`  

### BackofficeAccessMiddleware ###

This middleware checks the employee's role and returns a 403 error if the user doesn't have the required role. Roles are hierarchical, meaning that the first role has the permissions of the second one and all the next. Permissions are decreasing with the role number increasing, therefore, the role with most permissions is 1. **This middleware must be run after the `auth:admin` middleware!**  

**Name: ** `access`  
**Parameter: ** role number  
**Usage: ** `$this->middleware('access:1');`

### PlanValidity ###

This middleware checks the client's plan, removes it if it expired and shares a message to views if the plan is about to expire. (less than 7 days valid remaining). **This middleware should be run after `auth:web` and before `plan.access`. 

**Name: ** `plan.valid`
**Usage: ** `$this->middleware('plan.valid');`
**Shared data: ** 
`$planWarning`: the text representing the remaining time  
`$userPlan`: the Plan model

**Example usage of the expiration message: **  

```html
@if(!empty($planWarning))
  	<div class="alert alert-warning"><i class="fa fa-warning"></i> Your plan expires <b>{{ $planWarning }}</b>. <a href="{{ route('plan.payment', $userPlan->id_plan) }}">Renew my plan</a>.</div>
@endif
```


### PlanAccess ###

This middleware checks if the client has the given permission. **This middleware should be run after `auth:web` and `plan.valid`.**

**Name: ** `plan.access`  
**Parameter: ** permission (`reserve` or `order_meal`)   
**Usage: ** `$this->middleware('plan.access:reserve');` or `$this->middleware('plan.access:order_meal');