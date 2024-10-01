**BehaviorSubject**:

In AuthService, we create a BehaviorSubject called currentUserSubject initialized to null. This will hold the current user's information and allow us to notify subscribers of any changes.

**Observable**:

The currentUser$ observable is created from the currentUserSubject, allowing other components to subscribe to it and react to user changes.

**Subscribers**:

In UserInfoComponent, we subscribe to currentUser$. Whenever login() or logout() is called in the AuthService, all subscribers to currentUser$ receive the new value immediately.
When the user logs in, the user property in UserInfoComponent is updated with the user data.
When the user logs out, null is emitted, and the user property will also be updated to null.