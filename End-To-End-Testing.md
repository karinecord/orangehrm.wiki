<h3 align="center"> Quality assurance: Automated testing</h3>

> ![Badge](https://img.shields.io/static/v1?label=orangehrm&message=open-source-application&color=orange&style=for-the-badge&logo=orangehrm)
> ![Badge](https://img.shields.io/static/v1?label=cypress&message=framework&color=blue&style=for-the-badge&logo=cypress)
> ![Badge](https://img.shields.io/static/v1?label=gherkin&message=syntaxed-specs-with-cypress&color=blue&style=for-the-badge&logo=gherkin)
> ![Badge](https://img.shields.io/static/v1?label=ESLint&message=eslint-plugin-cypress&color=blue&style=for-the-badge&logo=eslint)
> ![Badge](https://img.shields.io/static/v1?label=Type-of-Testing&message=UI&color=green&style=for-the-badge&logo=e2e)
> ![Badge](https://img.shields.io/static/v1?label=Testing-technique&message=End-To-End&color=green&style=for-the-badge&logo=e2e)


### End To End Testing 
<p align="justify">Cypress Integration Cucumber/Gherkin</p>

### To Do List:

- I wrote the testing scenarios from *module* **"My Info"** with **user** type: **ESS.**

### How to run the application:
1. Clone the project from (https://github.com/karinecord/orangehrm) to a local repository;
2. Make sure of having OrangeHRM running. Check its wiki page  (https://github.com/orangehrm/orangehrm/wiki/How-to-Install-via-Docker-image).

### Setting up an ESS User:
These steps are necessary because my tests was made to run as user type ESS. You have to add the informations about job and salary as user admin because ESS only view it.

 1.  **OrangeHRM installed;** 
 2.  **After installed, access the application OragemHRM as type user "Admin";**
        > Now, add an employee, a job, a qualification, a location and a structure follow the passes below:
        ##### Access PIM → Employee List → Add – Fill in the fields below:
               _Full name_ → enable the field(create login details 
               _User name_ 
               _Password_ 
               _Confirm password_

        ##### Access Admin → Job – Fill in the information below:
                _Job Title_ → Software Engineer,
                _Job Grades_ → Grade 1, 
                _Employement Status_ → Full-Time Contract, 
                _Job Categories_ → Professionals         
 
     
        ##### Access Admin → Qualifications – Fill in the information below:
            _Skills_ → Content Creation, 
            _Education_ → Bacharelor's Degree,
            _Licenses_ → Certified Digital Marketing Professional (CDMP),
            _Languages_ → English, Memberships: ACCA
      
       ##### Access Admin → Organization – Fill in the information below:
       #####  - *Add Location*:
            _Name_: Canadian Regional HQ, 
            _Country_ → Canada, 
            _State/Province_ → Ottawa, 
            _Zip/Postal Code_ → 411, 
            _Phone_ → 1-876-267-6999
       #####  - *Add Structure*:
              + Administration
              + Engineering (Development, Quality Assurance,TechOps)
              + Sales & Marketing(Sales, Marketing)
              + Client Services (Technical Support )
              + Finance 
              + Human Resources
 3. **Go to PMI → Employee List and find your employee;**
  > ##### 1. Click on your employee;
  > ##### 2. Go to sidenav(Job and Salary) and fill in informations of according 
  > ##### - *For Job*:
      _Job Title_ → "Software Engineer",
      _Employment Status_ → "Full-Time Probation"
      _Job Category_ → "Professionals",
      _Joined Date_ → 2021-01-12
      _Sub Unit_ → Development
      _Location_ → Canadian Regional HQ
   
     Employment Contract
       _Start Date_ → 2021-01-12
       _End Date_ → 2022-01-31
 > ##### - *For Salary*:
     Edit Salary Component
      _Pay Grade_ → Grade 1,
      _Salary Component_ → Annual Basic Payment,
      _Pay Frequency_ → Monthly,
      _Currency_ → Canadian Dollar,
      _Amount_ → 20000,
      _Add Direct Deposit Details_ → Mark the check,
      _Account Number_ → 123,
      _Account Type_ → Savings,
      _Routing Number_ → 12
 and save;

 4. **Go to the project "E2E-TESTS" and find to folder: Integration → common → login.js**
  > ##### - Edit the user and password using it informations that you created for employee as Admin and put in the function:
    formLogin.doLogin('user, 'password') and save it;
  > ##### - Run the tests. **Look at "How to run the tests"**

## How to run the tests:
 
1. It will be necessary install NodeJS(version 10.15.1) and VSCode as an IDE for Javascript;
2. Open VSCode with project("e2e-tests") and use its terminal for type the code:
> npm install 
3. Execute the command below and it will open a dashboard displaying all testing of project.
> npm run cy:open → This command open test runner
> npm run cy:run → This command runner all tests
## Test strategy used:

> [Mind Map - Module My Info](https://miro.com/app/board/o9J_ldNK3GE=/)

## Risk identification during tests:
It was identificated a issue during automated end-to-end testing for see it click on the link [issues](https://github.com/karinecord/cypress-regression-test, https://github.com/cypress-io/cypress/issues/9031#issuecomment-719497063)  




