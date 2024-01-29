
PrivateText Component
The PrivateText component is a higher-order component that encapsulates the routes and authentication logic for your application. It utilizes the AuthContext to manage user authentication state and provides private routes that are accessible only when the user is authenticated.

Usage
jsx
Copy code
import { useEffect, useContext } from "react";
import { Routes, Route, BrowserRouter as Router } from 'react-router-dom';
import FwdApp from "../FwdApp/FwdApp";
import NewCourse from "../Course/NewCourse";
import User from "../../components/User/User";
import Course from "../Course/Course";
import Group from "../Group/Group";
import NewGroup from "../Group/NewGroup";
import NavigationBar from "../../navbar";
import Health from "../Health/Health";
import DisplayHealth from "../Clinical Form/Clinical_form";
import RecordsComponent from "../Records/Records";
import { AuthContext, AuthProvider } from "./AuthContext";
import Administration from "../Administration/Administration";
import Subject from "../Subject/Subject";
import Signup from "../../components/User/Signup";

const PrivateText = () => {
    const { currentUser, setCurrentUser, authenticated, setAuthenticated } = useContext(AuthContext);

    const checkTokenValidity = async () => {
        const token = localStorage.getItem('token');

        if (!token) {
            setAuthenticated(false);
            setCurrentUser(null);
            return;
        }

        try {
            const response = await fetch("http://localhost:3009/", {
                method: "GET",
                headers: {
                    "content-type": "application/json",
                    'Authorization': `Bearer ${token}`
                }
            });

            if (response.ok) {
                const data = await response.json();
                setAuthenticated(true);
                setCurrentUser(data.user);
            } else {
                setAuthenticated(false);
                setCurrentUser(null);
                if (response.status === 401) {
                    const refreshedToken = await refreshAccessToken();
                    if (refreshedToken) {
                        localStorage.setItem('token', refreshedToken);
                        setAuthenticated(true);
                        checkTokenValidity();
                    } else {
                        console.error(Error);
                    }
                }
            }
        } catch (error) {
            console.log("Error:", error);
            setAuthenticated(false);
            setCurrentUser(null);
        }
    };

    const refreshAccessToken = async () => {
        const refreshToken = localStorage.getItem('refreshToken');

        if (!refreshToken) {
            return null;
        }

        try {
            const response = await fetch("http://localhost:3009/refresh_token", {
                method: "POST",
                headers: {
                    "content-type": "application/json",
                    'Authorization': `Bearer ${refreshToken}`
                }
            });

            if (response.ok) {
                const data = await response.json();
                return data.access_token;
            } else {
                return null;
            }
        } catch (error) {
            console.log("Error refreshing token:", error);
            return null;
        }
    };

    useEffect(() => {
        checkTokenValidity();
    }, []);

    return (
        <AuthProvider>
            <Router>
                <Routes>
                    <Route
                        path="/*"
                        element={
                            <>
                                <NavigationBar></NavigationBar>
                                <Routes>
                                    <Route path="/home" element={<FwdApp />} />
                                    <Route path="/course" element={<Course authenticated={authenticated} />} />
                                    <Route path="/newCourse" element={<NewCourse authenticated={authenticated} />} />
                                    <Route path="/group" element={<Group currentUser={currentUser} authenticated={authenticated} />} />
                                    <Route path="/newGroup" element={<NewGroup />} />
                                    <Route path="/health" element={<Health authenticated={authenticated} />} />
                                    <Route path="/healthyform" element={<DisplayHealth authenticated={authenticated} currentUser={currentUser} />} />
                                    <Route path="/records" element={<RecordsComponent authenticated={authenticated} currentUser={currentUser} />} />
                                    <Route path="/administration" element={<Administration authenticated={authenticated} />} />
                                    <Route path="/subject" element={<Subject authenticated={authenticated} />} />
                                    <Route path="/signup" element={<Signup authenticated={authenticated} />} />
                                </Routes>
                            </>
                        }
                    />
                    <Route path="/login" element={<User />} />
                </Routes>
            </Router>
        </AuthProvider>
    );
};

export default PrivateText;
PrivateText Component
The PrivateText component serves as the main entry point for the authenticated sections of your application. It handles the routing and checks the validity of the user's token for authentication.

Dependencies
React (useState, useEffect, useContext)
react-router-dom (Routes, Route, BrowserRouter)
Components (FwdApp, NewCourse, User, Course, Group, NewGroup, NavigationBar, Health, DisplayHealth, RecordsComponent, AuthProvider, Administration, Subject, Signup)
Functionality
checkTokenValidity: Checks the validity of the user's token by making an API request. If the token is valid, it updates the authentication status and current user information.
refreshAccessToken: Attempts to refresh the access token using the refresh token stored locally.
useEffect: Calls checkTokenValidity on component mount to ensure authentication status is up-to-date.
Usage
Wraps the application with the AuthProvider to provide authentication context.
Utilizes react-router-dom for routing with private routes that are only accessible when the user is authenticated.
Note
Make sure to wrap the entire application with the PrivateText component to enable authentication throughout your app.