# Application Portfolio Manual Test Script

## A) First checks

1) Make sure the welcome page has all the styling applied.
2) Make sure the "About" and "Contact" pages are displayed correctly.
3) Make sure if "Login" page is redirected correctly and successfully.
4) Make sure that "Sign up" page is redirected correctly and successfully from both Login page and Welcome page.

## B) Un-Authenticated User
### B.i) Login & Signup 

1) Go to the Login page and click on `New User?` button.
1) Sign up for a user account.
2) While signing up for a new user account, Make sure that
   - Registration is unsuccessful if the password is empty.
   - Registration is unsuccessful if the password is less than 10 characters long.
   - Registration is unsuccessful if the email doesn't end with **_uc.edu, ucmail.uc.edu, mail.uc.edu_**.
   - Registration is unsuccessful if the first name/last name is empty.
   - Create a new user successfully.
   - After registration is successful, cross-check if an **`admin`** (Glen/Thomas/Sean) has received an email regarding your new signup.

### B.ii) Forgot Password
1) Go to the Login page. Click on the `Forgot your password?` button.
1) Cross-check if you received an email that re-directs to a password reset page.

### B.iii) Request new Software

1) Make sure that `Title`, `Description`, `Status`, `Request by`, `Software type` are mandatory fields.
2) The request software form should be submitted if the user hasn't passed the reCaptcha challenge.

## C) Authenticated User

### C.i) Role Verification

1) Login into the application using the account you created in step _B.i_
2) Scroll to the hamburger menu that is visible in the left top corner and click on it.
3) Verify the role of the account you logged in with the header of the expanded hamburger menu.
4) Make sure you have all options each specific to each individual role.

_Please refer to [Roles in Application Portfolio](https://github.com/uclibs/application_portfolio/wiki/Roles-in-Application-Portfolio) wiki page to know more about the roles and features associated with each role._

### C.ii) Dashboard

1) Make sure that you have the following hamburger menu options if logged in as an **Admin**.
   - Create Software Record
   - Create Vendor Record
   - Create Software Type
   - View all Software Records
   - View all Vendor Records
   - View all Software Types
   - Manage all Users
   - Import data
   - Export Software Records
   - Export Software Types
   - Export Vendor Records

2) Make sure that you have the following hamburger menu options if logged in as an **Manager**.
   - Create Software Record
   - Create Vendor Record
   - Create Software Type
   - View all Software Records
   - View all Vendor Records
   - View all Software Types

3) Make sure that you have the following hamburger menu options if logged in as an **Owner**.
   - Create Software Record
   - Create Vendor Record
   - Create Software Type
   - View all Software Records
   - View all Vendor Records
   - View all Software Types
   - Export Software Records
   - Export Software Types
   - Export Vendor Records

4) Make sure that you have the following hamburger menu options if logged in as a **Viewer**.
   - View all Software Records
   - View all Vendor Records
   - View all Software Types

5) Make sure that all the charts in the dashboard are reflecting the correct data.
6) You can verify the data by hovering onto each chart item.
7) Make sure that all chart item `View` buttons redirect the user to correct URL/paths.

### C.iii) Create Vendor Record
1) In the hamburger menu, click on the `Create Vendor Record` button.
2) Check if `Title` and `Description` are mandatory fields.
3) Create a Vendor Record.
4) After successful creation, you must be automatically redirected to the created Vendor Record.

### C.iv) Create Software Type
1) In the hamburger menu, click on the `Create Software Type` button.
2) Check if `Title` and `Description` are mandatory fields.
3) Create a Software Type.
4) After successful creation, you must be automatically redirected to the created Software Type.

### C.v) Create Software Record

1) Make sure that `Title`, `Description`, `Status`, `Created by`, `Software type`, `Vendor` are mandatory fields to create a software record.
2) Make sure that `Departments`, `Developers`, `Tech leads`, `Product Owners` are multi-valued fields.
2) Create a software record.
3) After a software record is created, make sure that the creation process re-directed successfully to the created software record page.

### C.vi) Edit Vendor Record
1) You must be either an `**Admin/Manager/Owner**` to edit any field in the application.
2) Go to the dashboard, in the hamburger menu, click on the `View all Vendor Records` button.
3) Click on the edit button on any Vendor Record.
4) Make the necessary changes to the Vendor Record.
5) Click on the `Update Vendor record` button to save.
6) After a successful update, you must be redirected automatically to the vendor record that you updated.

### C.vii) Edit Software Type
1) You must be either an `**Admin/Manager/Owner**` to edit any field in the application.
2) Go to the dashboard, in the hamburger menu, click on the `View all Software Type` button.
3) Click on the edit button on any Software Type.
4) Make the necessary changes to the Software Type.
5) Click on the `Update Software Type` button to save.
6) After a successful update, you must be redirected automatically to the vendor record that you updated.

### C.vi) Edit Software Record
1) You must be either an `**Admin/Manager/Owner**` to edit any field in the application.
2) Go to the dashboard, in the hamburger menu, click on the `View all Software Records` button.
3) Click on the edit button on any Software Record.
4) Make the necessary changes to the Software Record.
5) Click on the `Update Software Record` button to save.
6) After a successful update, you must be redirected automatically to the vendor record that you updated.

### C.vii) Delete Software Record
1) You must be either `**Admin/Manager**` to delete any record in the application.
2) Go to the dashboard. Click on the `Delete` icon on any of the Software Records that's visible. Check for the confirmation message that the software record is deleted.
3) Go to the dashboard, in the hamburger menu, click on the `View all Software Records` button.
4) Click on the `Delete` button on any of the software records. Wait for the confirmation message to appear.

### C.viii) Delete Vendor Record
1) You must be either `**Admin/Manager**` to delete any record in the application.
2) Go to the dashboard, in the hamburger menu, click on the `View all Vendor Records` button.
3) Click on the `Delete` button on any of the vendor records. Wait for the confirmation message to appear.

### C.ix) Delete Software Type
1) You must be either `**Admin/Manager**` to delete any record in the application.
2) Go to the dashboard, in the hamburger menu, click on the `View all Software Types` button.
3) Click on the `Delete` button on any of the software types. Wait for the confirmation message to appear.

### C.x) Search feature
1) Go to the dashboard.
2) On the header, you'll find a search bar. Enter a software record title and hit enter.
3) It should be redirected to a search results page that displays all the information regarding the query.


Yet to document
----------------

User Management

User Profile

Import Data

Export Data




