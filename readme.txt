


Admin
Superviser
driver / operator

Attendance
Inventory  (in/out)
Audit
Vehical detail
Deisel log report
Trip counting
Notification


generate app design
generate web pages 
generate admin pages
login / user section
login with multiusers users

dashboards
 driver
 operator
 superviser
 admin

app
  driver
  operator
  superviser
  
web
  superviser
  admin



 modules tables
    Equipment : Equipment ID	Type	Status	 Capacity	Assigned   Area

    driver_log : Date	Tipper ID	Driver Name	  Trips	 Fuel Used	 Trips per Liter	  Status

    operator_log : Date	  Machine ID	Operator Name	Shift	Hours	Efficiency	 Status

    diesel_log : Date	Opening	Received	Issued	Closing	  Alert

    Attendence : Date	Name	Role	Location	Timestamp

    Maintaance : Machine ID	Last Service Hours	Current Hours	Next Due	Status

    
    
Alerts/notification
Type	Reference	Message
Diesel	Diesel_Log	Check mismatch
Machine	Operator_Log	Low efficiency
Tipper	Driver_Log	Low productivity

    





   

