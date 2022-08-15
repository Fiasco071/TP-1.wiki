
routes and api endpoints
 
/login POST
username
password
 
/logout PUT
username
 
/signup POST
username
name
 
/project POST
title
 
/project/members POST
employee array
 
/project/members PUT
employee array
 
/project DELETE
projectid 
employeeid
 
/project PUT
active
title
 
/event POST
title - string
start-time - date
end-time - date (optional)
projectId - int 
description - string
 
/event DELETE
projectId
employeeId
 
/event PUT
title - string
start-time - timestamp
end-time - timestamp
description