NewGroup Component
The NewGroup component is responsible for creating a new group by providing a form for users to input the group name and quantity. Upon successful creation, it redirects the user to the /group page.

Usage
jsx
Copy code
import NewGroup from './path-to-NewGroup';

function App() {
  return (
    <div>
      <NewGroup />
    </div>
  );
}
State
grupoData: Holds an object with the group's name and quantity.
Functions
handleChange: Handles changes in the input fields and updates the state accordingly.
handleCreateCourse: Submits the form data to create a new group and redirects to the /group page upon success.
Dependencies
react-router-dom: Used for navigation.
Form Fields
Group Name:

Type: text
Name: name
Placeholder: Group Name
Value: grupoData.name
OnChange: handleChange
Group Quantity:

Type: textarea
Name: quantity
Placeholder: Group Quantity
Value: grupoData.quantity
OnChange: handleChange
Form Submission
When the user clicks the "Create Group" button, the handleCreateCourse function is triggered.
It makes a POST request to the API to create a new group with the provided data.
If the request is successful, it logs the created group data and redirects to the /group page.
If there is an error, it logs the error data and the server response.
Note
Ensure that the component is used within a React Router context.
The API URL should point to the correct endpoint for creating groups on the backend.
Make sure that the necessary dependencies are correctly installed and available in the project.
This component provides a straightforward form for creating new groups and contributes to the application's group management system.