Use the [create_rapp_user.sh](https://github.com/rapp-project/rapp-platform/blob/master/rapp_scripts/devel/create_rapp_user.sh) to create and authenticate a new RAPP User.

The script is located under the [devel](https://github.com/rapp-project/rapp-platform/tree/master/rapp_scripts/devel) directory of the [rapp_scripts](https://github.com/rapp-project/rapp-platform/tree/master/rapp_scripts) package.

```shell
$ cd ~/rapp_platform/rapp-platform-catkin-ws/src/rapp-platform/rapp_scripts/devel
$ ./create_rapp_user.sh
```

The script will prompt to input required info

```shell
$ ./create_rapp_user.sh

Minimal required fields for mysql user creation:
* username  : 
* firstname : User's firstname
* lastname  : User's lastname/surname
* language  : User's first language

Username: rapp
Firstname: rapp
Lastname: rapp
Language: el
Password: 
```