#Roadmap
##Reflection UI 
Dynamically create UI/API based on DB Schema/Collections

##Read/Write control on Tables/Collections 
User1 can only run selects on user table, etc...

##Audit Log
User1 ran this query/action on etc...

##Custom Actions 
Select action -> select reaction, i.e. when a User is deleted, also delete UserMeta field with the same id

##API -> action/webhook
Expose action through api or make custom api to call a different service api, i.e. deleteUser -> POST to MailChimp remove from mailing list etc...

##2-Factor Auth
Use email 2factor auth system