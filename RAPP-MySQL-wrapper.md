#Methodology

The RAPP MySQL wrapper ROS node provides the means to interact with the developed MySQL database by providing 26 ROS services that aid in selecting, inserting, updating or deleting information from some of the tables of the RAPP MySQL Database. The scheme of the Database and the component diagram of the MySQL wrapper are depicted below.

insert image scheme
insert image component diagram


#ROS Services

A write, fetch, update and delete service exists for each of the tables of the MySQL database that are accessible through the wrapper. These four services follow a general approach, irrespective of the actual table they affect.
The URLs of the available services are shown below.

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
Below is a detailed explanation of how the fetch, write, update and delete services work in general. Examples of how these services are called can be found in:
[https://github.com/rapp-project/rapp-platform/blob/master/rapp_mysql_wrapper/test/mysql_wrapper/db_test.py#L217-L304](https://github.com/rapp-project/rapp-platform/blob/master/rapp_mysql_wrapper/test/mysql_wrapper/db_test.py#L217-L304)

##Fetch Data
The general format of the service responsible for fetching data from an array is presented below.
Service type:
```bash
# the requested column names
string[] req_cols
# the where clause (in 2 dimensional array)
rapp_platform_ros_communications/StringArrayMsg[] where_data
---
# the resulting column names
string[] res_cols
#the resulting column data (in 2 dimensional array)
rapp_platform_ros_communications/StringArrayMsg[] res_data
# possible error information
string[] trace
# true if successful
std_msgs/Bool success
``` 
##Write Data

##Update Data

##Delete Data 