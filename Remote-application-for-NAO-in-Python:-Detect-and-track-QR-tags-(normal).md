The current tutorial describes a more complicated application, as it will employ both the robot-agnostic RAPP robot API and the RAPP Platform API, aiming to implement a simple closed-loop tracking of a QR code. This application will be executed remotely in a PC.

For this tutorial we will use the following tools:

- A real NAO robot
- the NaoQi Python libraries
- the rapp-robots-api Github repository
- the rapp-api Github repository
- the rapp-platform up and running

Of course the standard prerequisites are a functional installation of Ubuntu 14.04, an editor and a terminal.

##Preparation steps

####NaoQI Python libraries setup
Please check [here](https://github.com/rapp-project/rapp-platform/wiki/Create-a-remote-robotic-application-for-NAO-in-Python-(novice)#naoqi-python-libraries-setup).

####RAPP Robots Python API setup
Please check [here](https://github.com/rapp-project/rapp-platform/wiki/Create-a-remote-robotic-application-for-NAO-in-Python-(novice)#rapp-robots-api-libraries-setup).

####RAPP Platform API setup

It is assumed that till now you have created the ```~/rapp_nao``` folder where the NaoQi Python libraries and the RAPP Robots API Python libraries exist. The next step is to clone the RAPP Platform API:

```
cd ~/rapp_nao
git clone https://github.com/rapp-project/rapp-api.git
```

In order to utilize the RAPP Platform API the PYTHONPATH environmental variable has to be updated:

```
export 'PYTHONPATH=$PYTHONPATH:~/rapp_nao/rapp-api/python' >> ~/.bashrc
source ~/.bashrc
```

It should be stated that if you have already set-up the RAPP Platform in your PC, the RAPP Platform API has been already installed and the previous step is not necessary.

####RAPP Platform setup

In order to set-up the RAPP Platform you can follow [this tutorial](https://github.com/rapp-project/rapp-platform/wiki/How-can-I-set-up-the-RAPP-Platform-in-my-PC%3F). Have in mind that the RAPP Platform installation is quite time consuming.

##Writing the application