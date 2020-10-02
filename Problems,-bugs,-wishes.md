## Problems & bugs

1. Not possible to change the sprint in the ticket record if the sprint is finished. 

> Solutions: 
> * leave it as is and hope that no one would do such changes if the sprint is finished.
> * configure the field `Sprint__c` on the `Ticket__c` object in such a way that a user is not allowed to reparent the ticket. — done ✅ That also prevents the following problem: an employee gets an email when he or she was assigned to a sprint but doesn't get it when the sprint was changed in the ticket record.


2. Sometimes, when I try to create new sprint assignment record, I get an error: 
We can't save this record because the “New Sprint Assignment” process failed. Give your Salesforce admin these details. Probably Limit Exceeded or 0 recipients Error ID: 976906022-96370 (473234571)

> Solution: every employee record should contain a value in the email field.
> Source:
> https://help.salesforce.com/articleView?id=000320056&language=en_US&type=1&mode=1


***

## 🌟 Wishes 🌟

1. I want to automate the sprint assignment as follows. When I create a ticket, I fill in the form and fields: Ticket Name, Sprint, Assigned to. I want to create a ticket record and at the same time automatically get a sprint assignment record.

> _Possible problems here: creating a sprint assignment in a process/flow every time a new ticket is created may lead to an error due to duplicate validation rule._

2. When I create a Timesheet Item record for a new ticket (Ticket Status = new), I want the status to change automatically to "Development".

3. Basically, I want the Sprint Status and Ticket Status to change automatically as much as possible.

4. When creating a ticket, I want to choose only employees that are assigned to the sprint. 

