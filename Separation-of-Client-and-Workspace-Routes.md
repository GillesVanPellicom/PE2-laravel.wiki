# 📖 Overview

This update introduces a **clear separation between client-side and workspace (admin) side** of the application, along with **role-based redirection** and **dynamic access control**. This change aims to improve **structure**, **security**, and **maintainability** by assigning different route groups for clients and internal users, while ensuring dynamic homepage redirection based on user roles and permissions.

# 🚀 Changes Made

- The **default client homepage** is now available at `/` (root route).
- All **workspace/admin pages** are grouped under the `/workspace` prefix.
  
![Dropdown](https://github.com/user-attachments/assets/f98c3604-5173-40cb-b3bd-21ab3c699f12)

- **Role-based redirection**: Users are redirected to workspace pages based on their roles (e.g., courier, HR, pickup).
- **Workspace routes** are protected with authentication and role-based access control.
- **Dynamic homepage redirection** depending on user permissions.
  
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
