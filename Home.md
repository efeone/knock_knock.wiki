### **Knock Knock**

## **knock knock remind my Dockets**
---
**Main Features**

  1. Support Frappe version-13
  2. Remainder software to send emails and whats app notifications to alert scheduled user to their activies
  
 **Module**

  1. Knock Knock
  
  **Roles**

  1. Docket user 

      User who can access and comment on docket data and who will build todo for user are known as docket users
 
 **Doctype List**

  1. Docket
  2. Knock Settings
  3. Todo
  
  **Screenshot**
   
   1.Workspace

 ![image](https://user-images.githubusercontent.com/114916803/222197169-29c45bfb-abd8-41e3-9035-7095a13c7b93.png)

   **Whats app Cloud API Setting**

      1. We must set up Whatsapp meta integration in order to send messages on the platform.
         In order to do this, we might refer to link below. 

[https://github.com/efeone/frappe_meta_integration/wiki](https://github.com/efeone/frappe_meta_integration/wiki)

   **Email Configuration**

   **Create an email account to receive email notification**.

    1. To access email account go to Home > settings > email account
    2. To create a new email account go to new and enter an email account with domain
       and also select services as email.
    3. In response to the email address provided, a two-step authentication message will be
       sent, and you must set the app password,also enable the default outgoing checkbox
       as well.
    4. Email accounts are one time configurable.

 ![image](https://user-images.githubusercontent.com/114916803/222329238-fe2e1667-b415-4c3a-b277-fd530fb5ad77.png)

 **Knock Settings**
  
    1.Knock Setting refer to the default date and time,which the administrator will set by default.
      This value will by default be set to docket.

 ![image](https://user-images.githubusercontent.com/114916803/222330691-2d395fde-0f51-410a-8f0f-df30c4405b3e.png)


  **Docket**

 **A formal document that serves as a reminder for a monthly, annual,or other requirement.**
 
  **STEPS**:

      1. A new docket can be created by clicking the Add Docket button in the top right corner.

      2. Provide the following information: subject,reminder due date,description,reminder before unit.it may be day or minute-wise 
         if it is day wise by default,the day will be set;if it is minute wise by default,the minute will be set;we can adjust it as we 
         like.

      3. Repeat this docket specifies that it should be repeated monthly, annually, or in any other way.
         It will send a reminder in accordance with the choice we choose.

      4. By selecting the "Change Due Date" button, you can change the deadline and we can provide Reason.
      
      5. The docket can be allocated to a different user by selecting the "Assigned To" button in the left corner.

  
![image](https://user-images.githubusercontent.com/114916803/222343174-8198c7e4-291f-4319-afd2-cda3881b88e7.png)



  **ToDo**

  **ToDo is a list of activities that is to be done by a particular individual.**
  
    1. ToDo List will enlist all the activities assigned to you and by you.

    2. Once a ToDo is created,the assigned user will get a notification for the ToDo.

![image](https://user-images.githubusercontent.com/114916803/222339951-dd8f3742-1ce4-43f1-84a5-51972c8b32a6.png)


**How to Install**

1. bench new-site [your.sitename]
2. bench get-app https://github.com/efeone/frappe_meta_integration.git
3. bench get-app https://github.com/efeone/knock_knock.git
4. bench build --app frappe_meta_integration
5. bench build --app knock_knock
5. bench --site [your.site.name] install-app frappe_meta_integration
7. bench --site [your.site.name] install-app knock_knock
8. bench --site [your.site.name] migrate


      

#### License

MIT
