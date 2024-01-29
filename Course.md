The Course component is a React-based user interface designed for managing courses, including viewing, editing, and deleting existing courses, as well as creating new courses.

Usage
jsx
Copy code
import Course from './path-to-Course';

function CoursePage() {
  return (
    <div>
      <Course />
    </div>
  );
}
States
courses: An array that stores course information obtained from the API.
isLoading: A boolean flag indicating whether data is still being loaded.
editCourseId: The ID of the course currently being edited.
userRole: The role of the authenticated user.
userId: The ID of the authenticated user.
users: An array that stores user information obtained from the API.
formData: An object that stores form data for creating or editing a course.
groups: An array that stores available groups for course assignment.
selectedCourse: The currently selected course for group assignment.
selectedGroup: The currently selected group for course assignment.
error: A variable to store error messages in case of API or authentication issues.
successMessage: A variable to store success messages after successful API requests.
Dependencies
react-router-dom: Used for navigation.
fwd (API Functions): Used for fetching and updating course information.
Effects
Data Fetching Effect:
Fetches course information from the server on component mount.
Methods
fetchData(): Fetches course data from the API.
fetchUsers(): Fetches user data from the API.
handleDeleteCourse(id): Handles the deletion of a course through API calls.
handleEditCourse(course): Handles the initiation of course editing.
handleSaveEdit(): Handles saving the edited course through API calls.
handleInputChange(e): Handles changes in the form input fields.
handleCourseChange(e): Handles changes in the selected course for group assignment.
handleGroupChange(e): Handles changes in the selected group for course assignment.
assignGroupCourse(selectedCourse, selectedGroup): Assigns a group to a course through API calls.
Rendering
The component renders a user interface that includes:

A list of courses with options to view details, edit, and delete.
A form for creating new courses.
Options for assigning groups to courses.
Loading indicators during data fetching.
Navigation
Redirects to the login page (/login) if the user is not authenticated.
Navigates to the new course creation page (/newCourse) when the "Crear curso" button is clicked.