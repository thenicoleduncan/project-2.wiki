Welcome to the project-2 wiki!

[Please add to this document as you see fit]

Needed views and controllers
Notes:
	1 calendar per user
	2. Using google calendar, need to make sure that when a task is edited or deleted it is important that that reflects onthe google calendar

Database:
	tables:
		users {
			id, name, email
		}
		goals {
			id, description, user_id
		}
		tasks {
			id, description, goal, [user], due_date, start_date
		}
		calendars {
			id, user
		}
		calendar_events {
			id, calendar_id
		}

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
