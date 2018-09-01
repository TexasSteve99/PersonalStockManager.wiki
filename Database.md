# Database Schema

## Users Database (psmusersdb)

### SMS_Gateways

|column|type|Attributes|Comment|
|------|----|----------|-------|
|provider|VarChar(32)|Primary|Cell Phone Company Name|
|domain|VarChar(64)||Email domain used to send text messages to a phone number|

### Users

|column|type|Attributes|Comment|
|------|----|----------|-------|
|user_id|BigInt|Primary,Autoincrement|Database generated numeric user id|
|user_fname|VarChar(64)||User's first name|
|user_surname|VarChar(64)||User's last name|
|user_email|VarChar(128)||User's email address|
|user_passwordHash|VarChar(256)||User's hashed password|
|user_mobile|VarChar(20)|Null|User's Mobile Cell Phone Number.  If specified, Mobile Provider must also be specified.|
|user_mobileProvider|VarChar(32)|Null|User's Mobile Cell Phone Number.  If specified, Mobile Provider must also be specified.|

