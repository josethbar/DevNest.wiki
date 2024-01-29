he Administration component is a React-based user interface designed for managing user roles and states. It provides functionality for updating roles and states for each user, fetching user information, and creating new users.

Usage
jsx
Copy code
import Administration from './path-to-Administration';

function AdminPage() {
  return (
    <div>
      <Administration />
    </div>
  );
}
States
users: An array that stores user information obtained from the API.
error: A variable to store error messages in case of API or authentication issues.
userRoles: An array that stores available user roles.
selectedRoles: An object that keeps track of selected roles for each user.
selectedStates: An object that keeps track of selected states for each user.
newUserData: An object that stores information for creating a new user.
Dependencies
react-router-dom: Used for navigation.
fwd (API Functions): Used for fetching and updating user information.
Effects
Data Fetching Effect:
Fetches user information and user roles on component mount.
Populates initial role and state values for each user.
Methods
handleUpdateRole(userId, newRole): Handles updating the user role through API calls and local state updates.
handleUpdateState(userId, newState): Handles updating the user state through API calls and local state updates.
getUserRoleById(userId): Retrieves the user role based on the user's ID.
getUserStateById(user): Retrieves the user state based on the user's information.
handleClick(): Navigates to the signup page to create a new user.
Rendering
The component renders a user interface that includes:

A table displaying user information including name, email, age, role, and state.
Dropdowns for selecting and updating user roles and states.
A button for creating a new user.
Styles
The component utilizes an external stylesheet (Administration.css) for styling.

Navigation
Redirects to the login page (/login) if the user is not authenticated.
Navigates to the signup page (/signup) when the "Crear nuevo usuario" button is clicked.
API Requests
GET User Information:

Fetches user information from the server on component mount.
GET User Roles:

Fetches available user roles from the server on component mount.
POST Update User Role:

Updates the user role through a POST request to the server.
POST Update User State:

Updates the user state through a POST request to the server.
Loading Indicator
Displays a loading indicator while user information is being fetched.

Note: Ensure that the component is used within a React Router context, and the necessary dependencies are correctly installed and available in the project. The API functions used should also be properly implemented and accessible.