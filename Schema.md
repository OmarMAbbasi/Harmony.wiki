
<h2>Standard Tables</h2>
<details closed>
<summary><strong>Users</strong> </summary>

| column name     	| data type 	| details                   	| notes                                                                                                                              	|
|-----------------	|-----------	|---------------------------	|------------------------------------------------------------------------------------------------------------------------------------	|
| id              	| integer   	| not null, primary key     	|                                                                                                                                    	|
| username        	| string    	| not null, indexed         	| Not Unique. Combined with unique randomized digits to differentiate. Cannot contain @, #, : , `, ", '   Cannot be everyone or here 	|
| digits          	| string    	| not null, indexed         	| Combination of username and digits is unique. Assigned randomly                                                                    	|
| email           	| string    	| not null, indexed, unique 	|                                                                                                                                    	|
| password_digest 	| string    	| not null, indexed 	|                                                                                                                                    	|                                          	|
| created_at      	| datetime  	| not null                  	|                                                                                                                                    	|
| updated_at      	| datetime  	| not null                  	|                                                                                                                                    	|
</details>


<details closed>
<summary> <strong>Guilds</strong> </summary>

| column name 	| data type 	| details               	| notes               	|
|-------------	|-----------	|-----------------------	|---------------------	|
| id          	| integer   	| not null, primary key 	|                     	|
| name        	| string    	| not null, indexed     	|                     	|
| owner_id    	| integer   	| not null, unique      	| id of guild creator 	|
| created_at  	| datetime  	| not null              	|                     	|
| updated_at  	| datetime  	| not null              	|                     	|

</details>

<details closed>
<summary> <strong>Channels</strong> </summary>

| column name       	| data type 	| details               	| notes                                                                      	|
|-------------------	|-----------	|-----------------------	|----------------------------------------------------------------------------	|
| id                	| integer   	| not null, primary key 	|                                                                            	|
| type              	| string    	| not null              	| Must be: guild-voice, guild-text, DM, Group-DM                             	|
| category          	| string    	|                       	| used to contain channels in categories within servers (null ==> top level) 	|
| guild_id          	| integer   	| indexed               	| null if DM. Foreign Key                                                    	|
| position          	| integer   	| not null, unique      	| used to sort channels within categories, servers, & DM list                	|
| name              	| string    	|                       	| Set on Channel creation. Handled differently depending on type.                                    	|
| created_at        	| datetime  	| not null              	|                                                                            	|
| updated_at        	| datetime  	| not null              	|                                                                            	|
</details>




<details closed>
<summary> <strong>Messages</strong> </summary>

| column name 	| data type 	| details               	| notes               	|
|-------------	|-----------	|-----------------------	|---------------------	|
| id          	| integer   	| not null, primary key 	|                     	|
| body        	| string    	| not null              	|                     	|
| author_id   	| integer   	| not null, unique      	| id of guild creator 	|
| created_at  	| datetime  	| not null              	|                     	|
| updated_at  	| datetime  	| not null              	|                     	|

</details>

<h2>Joins Tables</h2>

<details closed>
<summary> <strong>Friends List</strong> </summary>

| column name 	| data type 	| details               	| notes                  		|
|-------------	|-----------	|-----------------------	|------------------------		|
| id          	| integer   	| not null, primary key 	|                        		|
| user_id     	| integer   	| not null              	| owner of friend's list Foreign Key	|
| friend_ids  	| integer   	|                       	| Foreign Key                       	|
| created_at  	| datetime  	| not null              	|                        		|
| updated_at  	| datetime  	| not null              	|                        	


</details>

<details closed>
<summary> <strong>Sidebar</strong> </summary>

| column name 	| data type 	| details               	| notes                  		|
|-------------	|-----------	|-----------------------	|------------------------		|
| id          	| integer   	| not null, primary key 	|                        		|
| user_id     	| integer   	| not null              	| owner of sidebar. Foreign Key 	|
| guild_ids  	| integer   	|                       	| Foreign Key                       	|
| created_at  	| datetime  	| not null              	|   		                     	|
| updated_at  	| datetime  	| not null              	|                        	


</details>



<details closed>
<summary> <strong>Members</strong> </summary>

| column name 	| data type 	| details               	| notes               	|
|-------------	|-----------	|-----------------------	|---------------------	|
| id          	| integer   	| not null, primary key 	|                     	|
| guild_id    	| integer   	| not null, unique      	| id of guild creator 	|
| member_ids  	| integeer  	| not null, unique      	| members of guild    	|
| created_at  	| datetime  	| not null              	|                     	|
| updated_at  	| datetime  	| not null              	|                     	|


</details>

<details closed>
<summary> <strong>Server</strong> </summary>

| column name 	| data type 	| details               	| notes               	|
|-------------	|-----------	|-----------------------	|---------------------	|
| id          	| integer   	| not null, primary key 	|                     	|
| guild_id    	| integer   	| not null, unique      	| id of guild creator 	|
| channel_ids 	| integeer  	| not null, unique      	| channels in guild   	|
| created_at  	| datetime  	| not null              	|                     	|
| updated_at  	| datetime  	| not null              	|                     	|

</details>

<details closed>
<summary><strong>Chat</strong></summary>

| column name 	| data type 	| details               	| notes                     	|
|-------------	|-----------	|-----------------------	|---------------------------		|
| id          	| integer   	| not null, primary key 	|                           		|
| channel_id  	| integer   	| not null              	| channel where chat exists Foreign Key	|
| message_ids 	| integer   	| not null, unique      	| all messages in chat. Foreign Key     |
| created_at  	| datetime  	| not null              	|                           		|
| updated_at  	| datetime  	| not null              	|                           		|

</details>

<details closed>
<summary><strong>Subscribers</strong></summary>
| column name 	| data type 	| details               	| notes                     	|
|-------------	|-----------	|-----------------------	|---------------------------		|
| id          	| integer   	| not null, primary key 	|                           		|
| channel_id  	| integer   	| not null              	| channel where chat exists. Foreign Key|
| message_ids 	| integer   	| not null, unique      	| all messages in chat. Foreign Key    	|
| created_at  	| datetime  	| not null              	|                           		|
| updated_at  	| datetime  	| not null              	|                           		|
</details>

