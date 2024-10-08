# High Level Design for Task Creating, Assigning & Tracking
## Overview
We are going to launch a task management app which will provide community volunteers with a unified platform to integrate task management, team collaboration and progress tracking. In this document we give the high level design for the feature of task creating, assigning and tracking. 
## Requirement
### In Scope:
#### Task Creating
Make new projects and tasks appear and editable when a user creates projects and tasks under them. On each project page, the project should show its title, creator name, due date, description and status and the task names under them. Each task should show its title, associated project name, creator name, due date, description and status on its own task page.
Backend insertion of Project and Task document into the database  
#### Task Assigning
Show the name of the user who gets assigned to the task. The task should be assigned to existing users.
Backend update of Task document regarding assgineeId and taskStatus.
#### Task Tracking
Make task status editable by the user assigned to the task. The completion percentage of the project is based on the task completion rate. On the project page, the completion percentage of the project is shown with a visual indicator.
Backend update of Task document regarding taskStatus.
### Out of Scope
Dashboard for monitoring task status giving an overview of created/in-progress/completed tasks.
Adding comments under each task for discussion
Notifications to PM and member assigned to the task for task overdue and due date approaching
## High Level Design
### Option 1
### Architectural Diagram
![React SpringBoot](https://github.com/user-attachments/assets/285931f4-cec4-4f41-b402-f779f7698110)
### Sequence Diagram
#### Project Creating
![Create Project](https://github.com/user-attachments/assets/ab1ca9b3-54bc-4798-bae1-49a100ce646f)
#### Task Creating
![Create Task](https://github.com/user-attachments/assets/38ec1df0-01ed-4827-87e9-778c3482e753)
#### Task Assigning
![Assign Task](https://github.com/user-attachments/assets/37271ee6-b0c2-4fd9-97d6-aabee7e974cd)
#### Task Tracking
![Track Task](https://github.com/user-attachments/assets/65b3869a-d356-4380-a3f7-4939225624f0)
##### Pros:
Frontend and backend are separate. This ensures modularity
MongoDB is very flexible and scalable as a noSQL database.
ReactJS makes the application more adaptable for interaction.
##### Cons:
More consideration to compatibility is needed
### Option 2
### Architectural Diagram
![Django](https://github.com/user-attachments/assets/b4754d45-dd34-4ce0-810b-fe11c5707983)
### Sequence Diagram
#### Task Creating
![Create Task_Django](https://github.com/user-attachments/assets/86753f53-0fd6-457f-9ea2-afef526f68d5)
#### Task Assigning
![Assign Task_Django](https://github.com/user-attachments/assets/e483211c-0009-4638-bb56-8583be6a539c)
##### Pros:
Django is a full stack framework. It’s powerful for both frontend and backend.
PostgreSQL can do ACID transactions.
##### Cons:
PostgreSQL implements a fixed schema with less flexibility and it’s hard to scale out.
The interaction in frontend is potentially less flexible
## Preference: Option 1
## API Model  
// create a project  
createProject API  
POST /create_project  
Input: {  
    “projectName”: “string”,  
    “projectDueTs”: “date”,  
    “projectDesc”: “sring”  
}  

Output: {  
    “projectId”: “objectId”,  
    “creatorId”: “objectId”,  
    “projectName”: “string”,  
    “projectCreatedTs”: “date”,  
    “projectDueTs”: “date”,  
    “projectStatus”: “string”,  
    “projectDesc”: “string”  
}  

// edit a project  
editProject API   
PUT /edit_project/{project_id}  
Input: {  
    “projectName”: “string”,  
    “projectDueTs”: “date”,  
    “projectDesc”: “sring”  
}  

Output: {  
    “projectId”: “objectId”,  
    “projectName”: “string”,  
    “projectDueTs”: “date”,  
    “projectDesc”: “string”  
}  

//create a task  
createTask API  
POST /create_task  
Input: {  
    “taskName”: “string”,  
    “projectName”: “string”,  
    “taskDueTs”: “date”,   
    “taskDesc”: “sring”  
}  

Output: {  
    “taskId”: “objectId”,  
    “projectId”: “objectId”,  
    “sectionId”: “objectId”,  
    “creatorId”: “objectId”,  
    “taskName”: “string”,  
    “taskCreatedTs”: “date”,  
    “taskDueTs”: “date”,  
    “taskStatus”: “string”,  
    “taskDesc”: “sring”,  
    “assignee”: “objectId”,  
    “taskAssignedTs”: “date”  
}  

//edit a task  
editTask API  
PUT /edit_task/{task_id}  
Input: {  
    “taskName”: “string”,  
    “projectName”: “string”,  
    “sectionName”: “string”,  
    “taskDueTs”: “date”,  
    “taskDesc”: “sring”  
}  

Output: {  
    “taskId”: “objectId”,  
    “projectId”: “objectId”,  
    “sectionId”: “objectId”,  
    “taskName”: “string”,  
    “taskDueTs”: “date”,  
    “taskDesc”: “sring”,  
}  

//assign a task  
assignTask API  
PUT /assign_task/{task_id}  
Input: {  
    “userFirstName”: “string”,  
    “userLastName”: “string”,  
    “userEmail”: “string”  
}  

Output: {  
    “taskId”: “objectId”,  
    “assigneeId”: “objectId”,  
    “taskAssignedTs”: “date”,  
}  

//track a task  
trackTask API  
PUT /track_task/{task_id}  
Input: {  
    “taskStatus”: “string”  
}  

Output: {  
    “taskId”: “objectId”,  
    “taskStatus”: “string”  
}  










