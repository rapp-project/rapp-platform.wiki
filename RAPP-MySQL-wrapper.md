#Methodology

The RAPP MySQL wrapper provides 26 ROS services that aid in selecting, inserting, updating or deleting information from each of the tables of the RAPP MySQL Database. The scheme of the Database is depicted below.

insert image

The URLs of the available services are shown below.

 It is obvious that the description of these services is trivial as they are meant solely for internal use from the rest of the nodes. Nevertheless, one of those services is exposed to a HOP service that helps an authenticated robot retrieve basic information about its user. This ROS service takes as input data the user’s username and the SQL query is of this form:

```
/rapp/rapp_mysql_wrapper/tbl_apps_robots_delete_data
/rapp/rapp_mysql_wrapper/tbl_apps_robots_fetch_data
/rapp/rapp_mysql_wrapper/tbl_apps_robots_update_data
/rapp/rapp_mysql_wrapper/tbl_apps_robots_write_data
/rapp/rapp_mysql_wrapper/tbl_model_delete_data
/rapp/rapp_mysql_wrapper/tbl_model_fetch_data
/rapp/rapp_mysql_wrapper/tbl_model_update_data
/rapp/rapp_mysql_wrapper/tbl_model_write_data
/rapp/rapp_mysql_wrapper/tbl_rapp_delete_data
/rapp/rapp_mysql_wrapper/tbl_rapp_fetch_data
/rapp/rapp_mysql_wrapper/tbl_rapp_update_data
/rapp/rapp_mysql_wrapper/tbl_rapp_write_data
/rapp/rapp_mysql_wrapper/tbl_robot_delete_data
/rapp/rapp_mysql_wrapper/tbl_robot_fetch_data
/rapp/rapp_mysql_wrapper/tbl_robot_update_data
/rapp/rapp_mysql_wrapper/tbl_robot_write_data
/rapp/rapp_mysql_wrapper/tbl_user_delete_data
/rapp/rapp_mysql_wrapper/tbl_user_fetch_data
/rapp/rapp_mysql_wrapper/tbl_user_update_data
/rapp/rapp_mysql_wrapper/tbl_user_write_data
/rapp/rapp_mysql_wrapper/tbl_users_ontology_instances_delete_data
/rapp/rapp_mysql_wrapper/tbl_users_ontology_instances_fetch_data
/rapp/rapp_mysql_wrapper/tbl_users_ontology_instances_update_data
/rapp/rapp_mysql_wrapper/tbl_users_ontology_instances_write_data
/rapp/rapp_mysql_wrapper/view_users_robots_apps_fetch_data
/rapp/rapp_mysql_wrapper/what_rapps_can_run
```
A write, fetch, update and delete service exists for each of the tables of the MySQL database that are accessible through the wrapper. These four services follow a general approach, irrespective of the actual table they affect. A detailed explanation of how each of them works can be found below.

##Fetch Data

##Write Data

##Update Data

##Delete Data 