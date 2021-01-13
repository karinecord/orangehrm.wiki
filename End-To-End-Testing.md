<h3 align="center"> Quality assurance: Automated testing</h3>

> ![Badge](https://img.shields.io/static/v1?label=orangehrm&message=open-source-application&color=orange&style=for-the-badge&logo=orangehrm)
> ![Badge](https://img.shields.io/static/v1?label=cypress&message=framework&color=blue&style=for-the-badge&logo=cypress)
> ![Badge](https://img.shields.io/static/v1?label=gherkin&message=syntaxed-specs-with-cypress&color=blue&style=for-the-badge&logo=gherkin)
> ![Badge](https://img.shields.io/static/v1?label=ESLint&message=eslint-plugin-cypress&color=blue&style=for-the-badge&logo=eslint)
> ![Badge](https://img.shields.io/static/v1?label=Type-of-Testing&message=UI&color=green&style=for-the-badge&logo=e2e)
> ![Badge](https://img.shields.io/static/v1?label=Testing-technique&message=End-To-End&color=green&style=for-the-badge&logo=e2e)
> ![Badge](https://img.shields.io/static/v1?label=Status&message=done&color=green&style=for-the-badge&logo=status)


### End To End Testing :small_red_triangle:
<p align="justify">Cypress Integration Cucumber/Gherkin</p>

### To Do List :checkered_flag:

- :trophy: [X]  I wrote the testing scenarios from *module* **"My Info"** with **user** type: **ESS.**

> Status do Projeto: Done  :heavy_check_mark:

### How to run the application: :dash:
1. Clone the project from (https://github.com/karinecord/orangehrm) to a local repository;
2. Install the application by docker image for access the link click on (https://github.com/orangehrm/orangehrm/wiki/How-to-Install-via-Docker-image).

### Checklist :memo:
:information_source: **These steps are necessary because my tests was made to run as user type ESS. You have to add the informations about job and salary as user admin because ESS only view it.**

 1. - [x] **OrangeHRM installed;** 
 2. - [x] **Access OragemHRM as type user "Admin";**
         > ##### *Add an employee* :heavy_check_mark:
         > ##### *1. Access PIM → Employee List → Add – Fill in the fields below:*
              {Full name, enable the field(create login details {User name, Password, Confirm password};
         > ##### *Add a job*  :heavy_check_mark:
         > #####  2. *Access Admin → Job – Fill in the information below:*
                {Job Title: Software Engineer, Job Grades: Grade 1, Employement Status: Full-Time Contract, Job Categories: Professionals, Job Categories: Professionals}

        >  ##### *Add a qualifications* :heavy_check_mark:
        >  ##### *3. Access Admin → Qualifications – Fill in the information below:*
           {Skills: Content Creation, Education: Bacharelor's Degree, Licenses: Certified Digital Marketing Professional (CDMP),
           Languages: English, Memberships: ACCA}
       > ##### *Add a location and a structure* :heavy_check_mark:
       > ##### 4. *Access Admin → Organization – Fill in the information below:*
       > #####  - *Add Location* :heavy_check_mark:
           {Name: Canadian Regional HQ, Country: Canada, State/Province: Ottawa, Zip/Postal Code: 411, Phone: 1-876-267-6999
       > #####  - *Add Structure* :heavy_check_mark:
              + Administration
              + Engineering (Development, Quality Assurance,TechOps)
              + Sales & Marketing(Sales, Marketing)
              + Client Services (Technical Support )
              + Finance 
              + Human Resources
 3. - [x] **Go to PMI → Employee List and find your employee;**
  > ##### 1. Click on your employee;
  > ##### 2. Go to sidenav(Job and Salary) and fill in informations of according (Look at step 3, 5) and save;
  :warning: **Note: Step 4: Test will add it automatic you need won't add manually;**

 4. - [x] **Go to tests and find to folder: Integration → common → login.js**
  > ##### - Edit the user and password using it informations that you created for employee as Admin and put in the function:
    formLogin.doLogin('user, 'password') and save it;
  > ##### - Run the tests. **Look at "How to run the tests"**

### How to run the tests: :dash:
1. It will be necessary install NodeJS and VSCode as an IDE for Javascript;
2. Open VSCode with project and use its terminal for type the code:
> npm i cypress :warning:
3. Execute the command below and it will open a dashboard displaying all testing of project.
> cypress: npm run cypress:open :warning:

## Test strategy used :books:

> [Mind Map - Module My Info](https://miro.com/app/board/o9J_ldNK3GE=/) :heavy_check_mark:

## Risk identification during tests :warning:
It was identificated a issue during automated end-to-end testing for see it click on the link [issues](https://github.com/karinecord/cypress-regression-test, https://github.com/cypress-io/cypress/issues/9031#issuecomment-719497063)  :heavy_check_mark:

## QA Tester/Contribuinte <img src="https://techcrunch.com/wp-content/uploads/2010/07/github-logo.png?w=512" width=25>
[<img src="https://avatars1.githubusercontent.com/u/15333795?s=400&u=d5aa3539212bf1b73ea053efbcbb4994bb9284db&v=4" width=115 > <br> <sub> Karine Cordeiro Ribeiro </sub>](https://github.com/karinecord)


