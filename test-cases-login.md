# Test Cases - Login Feature

## TC001 - Login with valid credentials

**Precondition:**  
User is already registered

**Steps:**  
1. Go to https://the-internet.herokuapp.com/login  
2. Enter username "tomsmith"  
3. Enter password "SuperSecretPassword!"  
4. Click on the login button  

**Expected Result:**  
- A success message "You logged into a secure area!" is displayed  
- The user is redirected to the secure page  

**Priority:** High  

---

## TC002 - Login with invalid password

**Precondition:**  
User is already registered  

**Steps:**  
1. Go to https://the-internet.herokuapp.com/login  
2. Enter valid username "tomsmith"  
3. Enter invalid password "SuperPassword"  
4. Click on the login button  

**Expected Result:**  
- An error message "Your password is invalid!" is displayed  
- The user remains on the login page  

**Priority:** High  

---

## TC003 - Login with empty username

**Precondition:**  
User is already registered  

**Steps:**  
1. Go to https://the-internet.herokuapp.com/login  
2. Leave the username field empty  
3. Enter valid password "SuperSecretPassword!"  
4. Click on the login button  

**Expected Result:**  
- An error message "Your username is invalid!" is displayed  
- The user remains on the login page  

**Priority:** High  

---

## TC004 - Login with spaces in username

**Precondition:**  
User is already registered  

**Steps:**  
1. Go to https://the-internet.herokuapp.com/login  
2. Enter username " tomsmith " (with spaces)  
3. Enter valid password "SuperSecretPassword!"  
4. Click on the login button  

**Expected Result:**  
- An error message is displayed OR spaces are trimmed and login is successful  
(Behavior depends on application implementation)

**Priority:** Medium  

---

## TC005 - SQL Injection attempt in username field

**Precondition:**  
Application is accessible  

**Steps:**  
1. Go to https://the-internet.herokuapp.com/login  
2. Enter "' OR '1'='1" in the username field  
3. Enter any password  
4. Click on the login button  

**Expected Result:**  
- Access is denied  
- An error message is displayed  
- No SQL error is shown to the user  

**Priority:** High  