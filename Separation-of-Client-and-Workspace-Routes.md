📖 Overview

This update introduces a clear separation between the client-side and the workspace (admin) side of the application.
The goal is to improve structure, security, and maintainability by assigning different route groups for clients and internal users.

🚀 Changes Made

    The default client pages are now available at / (root route).

    All workspace/admin pages are now grouped under the /workspace prefix.

    Different roles (like admin, courier, pickup, hr, etc.) have access to specific workspace pages.

    Middleware protection added to secure workspace routes.

🛠 Implementation Details
Client Routes (/)

    Public-facing pages for clients are still accessible at the root level (/).

    Example:

    `Route::get('/', function () {`
        `return view('real-homepage');`
    `})->name('index');`

Workspace Routes (/workspace)

    All workspace-related routes are grouped under a workspace prefix and protected with auth middleware.

    Example:

    `Route::middleware('auth')`
        `->prefix('workspace')`
        `->name('workspace.')`
        `->group(function () {`
            `Route::get('/courier', [CourierController::class, 'index'])->name('courier');`
            `// Other workspace routes...`
        `});`

🔒 Access Control

    Workspace pages are protected with auth middleware.

    Additional permissions and roles are enforced within workspace routes using role-based middleware.

    Only users with roles like admin, courier, pickup, etc. can access workspace pages.

    business and guest roles are excluded from workspace access.

🎯 Purpose of Separation

    Security: Only authenticated and authorized users can access workspace.

    Clarity: Client and admin logic are separated for better maintainability.

    Scalability: Easier to expand both sides independently in the future.

📝 Notes

    Always use route('workspace.*') for workspace links to keep naming consistent.

    Navigation components now dynamically show links based on user roles and current route group.

    Middleware and guards must be checked when adding new workspace features.