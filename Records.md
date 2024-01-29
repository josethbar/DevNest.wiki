Records Component (RecordsComponent)
The RecordsComponent is a React user interface component used to display medical records and provide functionalities such as search and filling out new forms.

Usage
jsx
Copy code
import RecordsComponent from './path-to-RecordsComponent';

function App() {
  return (
    <div>
      <RecordsComponent />
    </div>
  );
}
Props
The component does not accept external props.

States
records: An array that stores medical records obtained from the API.
isLoadingRecords: A boolean indicating whether records are being loaded.
error: An error message in case there is an issue fetching records.
filteredRecords: An array that stores records after applying search and role filters.
userDataFromLocalStorage: Stores user data obtained from local storage.
userRole: The current user's role.
users: An array that stores user information.
searchTerm: The search term used to filter records.
Methods
filterRecords(role, term): Filters records based on the role and search term.
formNavigate(): Navigates to the new form filling page.
getUserName(userId): Gets the full name of a user based on their ID.
Effects
useEffect: Fetches medical records and user role on component mount.
useEffect: Filters records whenever records, role, or search term change.
useEffect: Fetches user information on component mount.
Rendering
The component renders a user interface that includes:

Information about the current user.
A search field to search by username or suffering.
A button to fill out a new form.
A list of filtered medical records based on role and search term.
Styles
An external stylesheet (Records.css) is used to provide visual styles to the component.

This component makes use of react-router-dom for navigation and requires an authentication context (AuthContext) to function correctly.

Note: Ensure that the used components and auxiliary functions like getMedicalRecord, getUserRoleUnique, and getUsers are correctly implemented and available in the component's scope.