In this project we use the general laravel `User` object to authenticate both customers and employees. Below is a guide on how to implement the authenticaton system.
### ⚠️ NOTICE
> Currently there is no way to check what type of employee an authenticated user is, this will be implemented when we combine the authentication system with the permission system.
## Accessing the Authenticated User
You can access the authenticated user by either using the `Auth` facade or the `auth()` helper function.
#### Using the Auth Facade:
```php
use Illuminate\Support\Facades\Auth;
$user = Auth::user();
```
#### Using the auth() Helper Function:
```php
$user = auth()->user();
```
## Retrieving User Information
Once you have the authenticated user object, you can retrieve user information like this:
#### For items that are in the user table:
```php
$user = Auth::user();

$first_name = $user->first_name;
$last_name = $user->last_name;
$email = $user->email;
$birth_date = $user->birth_date;
$phone_number = $user->phone_number;
```
#### For items that are not in the user table:
```php
$user = Auth::user();

$street = $user->address->street;
$house_number = $user->address->house_number;
$bus_number = $user->address->bus_number;

$city = $user->address->city->name;
$postcode = $user->address->city->postcode;

$country_name = $user->address->city->country_name;
```
## Checking if a User is Authenticated
#### In back end code
You can check if a user is authenticated using the `check` method.
```php
if (Auth::check()) { // check if the user is logged in
    // Run the code you want to run    
}
```

#### In routes
If you need a whole route to be only accessible if a user is logged you you should use the `auth` middleware, here is an example:
```php
Route::middleware("auth")->group(function () {
    Route::get('/courier/route', [CourierController::class, "route"])->name('courier.route');
    Route::get('/courier/packages', [CourierController::class, "packages"])->name('courier.packages');
});
```
Or if you want to check if the user is not logged in use the `guest` middleware
```php
Route::get('/login', function () {
    return view('auth.login');
})->middleware("guest")->name('auth.login');
```

#### In html (blade)
If there is certain html code you only want to be visible if the user is logged in you can use the `@auth` & `@endauth` tags
```blade
@auth
    <form action="{{ route('auth.logout') }}" method="POST" class="mb-6">
        @csrf
        <button type="submit" class=" text-white py-2 px-4 rounded-md">Sign Out</button>
    </form>
@endauth
```

If you want to do the opposite and check if the user is not logged in use `@guest` & `@endguest`
```blade
@guest
    <a href="{{ route('auth.login') }}">Login</a>
    <br>
    <a href="{{ route('auth.register') }}">Register</a>
    <br>
@endguest
```

A guide for checking if the user is a customer or an employee will be added to this document very soon.