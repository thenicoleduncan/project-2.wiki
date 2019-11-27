Needed views and controllers
Notes:
	1 calendar per user
	2. Using google calendar, need to make sure that when a task is edited or deleted it is important that that reflects onthe google calendar

> Database:
> 	tables:
> 		users {
> 			id, name, email
> 		}
> 		goals {
> 			id, description, userId
> 		}
> 		tasks {
> 			id, description, goal, [user], due_date, start_date
> 		}
>                 milestones {
>                         id, description, goalId
>                 }
> 		calendars {
> 			id, user
> 		}
> 		calendar_events {
> 			id, calendar_id, description, date
> 		}

task -> milestone -> goal -> user
Multiple Tasks belong to one Milestone
Multiple Milestones belong to one Goal
Multiple Goals belong to one User


api:

/users :id

/goals :id/:user

/tasks :id/:user/:goal

/calendars :id/:user


view:

/account 

/calendar

/goal :id


api.users =
	will allow pulling data on any particular user based on user id. Data returned in JSON format

api.goals = 
	allow pulling goals based on goal id or user id. Data returned in JSON format

api.tasks =
	allow pulling of tasks based on task id, user id, or goal (remember, each task belongs to a goal). Data returned in JSON format

api.calendars = 
	allow pulling of calendars based on calendar id or user id. Data returned in JSON format

view.account = 
	show account view. This view will be the users dashboard. Lists goals, calendar, and notificaitons

view.calendar = 
	show logged in user's calendar

view.goals = 
	show list tasks that belong to the particular goal. Tasks are pullled by goal id


FrontEnd Design Thoughts:

Tasks should be edited in-line and posted upon save. There should not be a page load when saving or modifying a task.
	1. The tasks should also not reload upon save. $.ajax(post) and

The user should be able to add tasks to their Google calendar