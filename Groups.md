
Group Component
The Group component is responsible for managing and displaying groups, including adding or removing users from groups, showing users in a group, and deleting groups. This documentation provides an overview of the component's structure, functionality, and usage.

Usage
jsx
Copy code
import Group from './path-to-Group';

function App() {
  return (
    <div>
      <Group />
    </div>
  );
}
Dependencies
react-router-dom: Used for navigation.
API functions (getGroups, getUsers, fetchGroupUsers, getUserRoleUnique): Used for fetching group and user data from the backend.
State
groups: Holds an array of group objects.
isLoadingGroups: Indicates whether group data is still loading.
users: Holds an array of user objects.
userRole: Stores the role of the authenticated user.
isLoadingUsers: Indicates whether user data is still loading.
usersInGroups: Object mapping group IDs to arrays of users in each group.
Functions
fetchData: Fetches group and user data from the API.
addUserToGroup: Adds a user to a group.
removeUserFromGroup: Removes a user from a group.
deleteGroup: Deletes a group.
handleUserSelect: Handles the selection of a user for a group.
handleAddUser: Handles the addition of a user to a group.
handleDeleteGroup: Handles the deletion of a group.
fetchUserGroups: Fetches user-group relationships.
getUsersForGroup: Fetches users belonging to a specific group.
handleUsersInGroup: Handles the display of users in a group.
Effects
useEffect: Fetches initial data when the component mounts.
useEffect (inside handleUsersInGroup): Updates the state with users in the current group when triggered.
Rendering
Renders a list of groups, each with options to show users, add users, and delete the group.
Admins have additional options to select users and add them to groups.
Navigation
Includes navigation links to other pages (/course and /newGroup).
Note
Ensure that the component is used within a React Router context and the necessary dependencies are correctly installed and available in the project. The API functions should be implemented to interact with the backend.

This component provides a comprehensive interface for managing groups, making it a crucial part of the application's user management system.