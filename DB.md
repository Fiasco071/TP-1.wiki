
![image](https://user-images.githubusercontent.com/93681149/184725978-f10f3d71-24b7-4feb-9a50-07a5b3dc68ec.png)


Let's design Asana!
project management
todo list
events
messaging
scalable handle potentially millions of users
 
tasks
title - string
completed - boolean
content - string
projectId - int
 
project
projectId - int
title - string
active - boolean
 
employee
name - string
username - string
employeId - int
 
employee_assignments
projectId - int
employeeId
 
event
id
title - string
start-time - timestamp
end-time - timestamp
projectId - int 
description - string
employeeid - int
 
thread
id
title - string
subheading - string
content - str
projectId - int
 
messages
id
threadId - int
content - string