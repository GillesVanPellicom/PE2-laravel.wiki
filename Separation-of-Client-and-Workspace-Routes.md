# 📖 Overview

This update introduces a **clear separation between client-side and workspace (admin) side** of the application, along with **role-based redirection** and **dynamic access control**. This change aims to improve **structure**, **security**, and **maintainability** by assigning different route groups for clients and internal users, while ensuring dynamic homepage redirection based on user roles and permissions.

# 🚀 Changes Made

- The **default client homepage** is now available at `/` (root route).
- All **workspace/admin pages** are grouped under the `/workspace` prefix.
  
![Dropdown](https://github.com/user-attachments/assets/f98c3604-5173-40cb-b3bd-21ab3c699f12)

- **Role-based redirection**: Users are redirected to workspace pages based on their roles (e.g., courier, HR, pickup).
- **Workspace routes** are protected with authentication and role-based access control.
- **Dynamic homepage redirection** depending on user permissions.

# 🆕 Added Role: **Business Client**

## Overview

As part of this update, we’ve introduced a new role: **Business Client**. This role is specifically designed for business users who need access to company-specific data but do not require access to internal workspace features. The **Business Client** role is focused on providing relevant data while ensuring security and proper access control.

## Business Client Role

- **Access**: The **Business Client** role allows users to view company-related information and reports that are specific to their business relationship.
  
- **Permission Control**: Business clients can only access a subset of routes explicitly granted to them. This includes things like the company dashboard and company-specific data.
  
- **Authorization**: Access to the business client pages is granted via permission-based middleware, ensuring that users with the `business.client` role have exclusive access to these pages.

![Dropdown](https://github.com/user-attachments/assets/1a0f8926-f072-40ea-a3cb-13a813bf1f87)

## Company Dashboard (`/company-dashboard`)

### Overview

The **Company Dashboard** page is introduced as a key resource for business clients. This page will provide insights and reports relevant to their business activities, such as:

- **Company Overview**: A summary of important business metrics and performance indicators.
- **Reports**: Business clients can view various reports, like delivery performance or company statistics.
- **Company Data**: Access real-time data regarding their company’s logistics, performance, and operations.

### Access Control

- **Permissions**: The access to the **Company Dashboard** is protected by the `permission:business.client` middleware. Only users with this permission can access the `/company-dashboard` page.

- **Route Example**: The route for the **Company Dashboard** is protected by the middleware, ensuring only authorized users can access it.

    Example route definition:

    ```php
    Route::middleware('auth')
        ->group(function () {
            // Business Client Dashboard route
            Route::get('/company-dashboard', [PackageController::class::class, 'companyDashboard'])
                ->middleware(['permission:business_client.view'])
                ->name('packages.company-dashboard');
        });
    ```

    - The `permission:business.client` middleware ensures that only **Business Client** users can access the **/company-dashboard** route.

## Redirection System

### Purpose of Redirection

The redirection system ensures that users are directed to the appropriate page after they log in, based on their assigned roles and permissions. This system dynamically checks the user’s role and provides a customized experience, directing them to their respective pages.

### Overview of Redirection Logic

1. **Guest/User**: Users without specific roles (like a business client) are redirected to the **home page** (`/`), or another default page that does not require authentication.

2. **Authenticated Users**: After authentication, the user is redirected based on their role and permissions. Each role has its own redirection path:
   - user roles (like courier, HR, etc.) are redirected to their respective dashboards within the **workspace**.

### Example Redirection Logic

Here’s how the redirection system can be implemented in the routes:

```php
Route::middleware('auth')
    ->group(function () {
        Route::get('/', function () {
            $user = auth()->user();

            // Redirect to admin dashboard if the user is an admin
            if (auth()->user()->hasPermissionTo('*')) {
                return redirect()->route('real-homepage');
            }

            // Redirect to the workspace based on the role
            if (auth()->user()->hasAnyPermission(['courier.route', 'scan.deliver', 'courier.packages', 'scan'])) {
                return redirect()->route('workspace.courier.scan');
            }

            if (auth()->user()->hasAnyPermission(['HR.checkall', 'HR.create', 'HR.assign', 'employee'])) {
                return redirect()->route('workspace.employees.index');
            }
            .....

            // Default fallback
            return redirect()->route('welcome');
        });
    });
 ```
# 🛠 Implementation Details

## Client Routes (`/`)

- Public-facing pages are still accessible at the **root** (`/`).
  
- Example: The home page is accessible directly through `/`.

## Workspace Routes (`/workspace`)

- Internal routes are grouped under the `/workspace` prefix and protected by authentication middleware.

- **Access control**: Only users with specific roles and permissions can access different workspace sections (e.g., courier, HR, etc.).

- **Role-based Redirection**: After login, users are redirected to different parts of the workspace based on their roles. 

    - Example: A courier might be redirected to the `/workspace/courier` page, while an HR user would be redirected to `/workspace/employees`.

    - Permissions are dynamically checked using middleware like `permission:courier.route` to ensure that users only access routes they are authorized for.

## Workspace Route Structure

- All workspace routes are grouped under the `/workspace` prefix, making it easier to manage and organize them.

    - For example, `/workspace/courier` would be accessible to users with the `courier` role, and `/workspace/employees` would be available to HR users.

    - Specific routes are protected by both authentication (`auth`) and permission-based middleware to ensure that users with the appropriate roles and permissions can access the correct sections.

## Dynamic Navigation

- Navigation menus and links are now dynamically generated based on the user’s role, ensuring that users only see the links they are authorized to access.

## Purpose of Separation

- **Security**: Only authenticated users with the correct roles and permissions can access workspace routes, providing a higher level of security.
  
- **Clarity**: The separation between client-side and workspace routes improves the structure and clarity of the application, making it easier to manage and maintain.

- **Scalability**: The system is now easier to scale. New roles, permissions, or workspace sections can be added independently from the client-side, facilitating future growth.

# 🔒 Access Control

- **Authentication**: Workspace pages are protected with `auth` middleware to ensure only logged-in users can access them.

- **Role-based Permissions**: Additional middleware checks are used to ensure users can only access specific routes based on their role (e.g., HR, courier, employee).
  
- **Exclusion of certain roles**: Roles like `business` and `guest` are excluded from workspace access.

# 📝 Notes

- Use `route('workspace.*')` for workspace links to ensure consistent naming.
  
- Navigation components dynamically show links based on user roles and current route group.

- Always ensure middleware and guards are checked when adding new workspace features to avoid unauthorized access.
