## Interface – Admin Dashboard
 
**Authors:** Ivan G.
 
> *(Admin features will be implemented as a stretch goal outside of this semester's project.)*
 
This page describes the administrative interface.
 
**Page Elements:**
- Account information display
- Navigation links to the Assignment page (for managing course/user assignments) and the Read Along page
- Links to manage courses and users (students, advisors, admins)
- System settings access

**Behavior:**
The admin interacts directly with the MySQL database to modify internal school data such as course records and user accounts. All data modifications are applied immediately to the live database.
 
**Navigation:**
Accessed after successful login by a user with the admin role. The role navigation bar at the top of the application renders the Admin button only when the logged-in user holds the admin role.