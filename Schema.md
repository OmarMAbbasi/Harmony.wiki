<details open>
<summary> <strong>User</strong> </summary>

| column name     	| data type 	| details                   	| notes                                                                                                                              	|
|-----------------	|-----------	|---------------------------	|------------------------------------------------------------------------------------------------------------------------------------	|
| id              	| integer   	| not null, primary key     	|                                                                                                                                    	|
| username        	| string    	| not null, indexed         	| Not Unique. Combined with unique randomized digits to differentiate. Cannot contain @, #, : , `, ", '   Cannot be everyone or here 	|
| digits          	| string    	| not null, indexed         	| Combination of username and digits is unique. Assigned randomly                                                                    	|
| email           	| string    	| not null, indexed, unique 	|                                                                                                                                    	|
| password_digest 	| string    	| not null, indexed, unique 	|                                                                                                                                    	|
| friends_list_id 	| integer   	| not null, unique          	| Joins Table connecting Users to eachother to manage friends                                                                        	|
| sidebar_id      	| ingeger   	| not null, unique          	| Joins Table used to manage user's subscribed servers as well as populate their sidebar                                             	|
| created_at      	| datetime  	| not null                  	|                                                                                                                                    	|
| updated_at      	| datetime  	| not null                  	|                                                                                                                                    	|

</details>