This tutorial has a goal to introduce a novice programmer (who is not necessarily a roboticist) into the RApps concept (where RApps stands for Robotic Applications). Here, a simple application will be created for the NAO robot using the Python programming language. This application will be executed remotely in a PC (and not in the actual robot), in order to avoid any advanced in-robot modifications. 

As always, the preparation steps are much more than the actual robotic application programming, so lets begin with this.

##Preparation steps

For this tutorial we will use the following tools:
- the NaoQi Python libraries v2.1.4
- the ```rapp-robots-api``` Github repository

Of course the standard prerequisites are a functional installation of Ubuntu 14.04, an editor and a terminal.

####NaoQi Python libraries setup

Since the application is going to be remotely deployed (not directly in the robot), the NaoQi Python libraries are needed in order to achieve communication from the PC to the NAO robot. If you are the owner of a NAO robot, you can download this package following [these instructions](http://doc.aldebaran.com/2-1/dev/python/install_guide.html#linux). For this tutorial we will download the [Python 2.7 SDK 2.1.4 Linux 64](https://community.aldebaran.com/en/dl/ZmllbGRfY29sbGVjdGlvbl9pdGVtLTc4NS1maWVsZF9zb2Z0X2RsX2V4dGVybmFsX2xpbmstMC03ZWY1ZjE%3D?width=500&height=auto) from Aldebaran's [software resources webpage](https://community.aldebaran.com/en/resources/software/language/en-gb), after logging in with our credentials. 

The downloaded file is ```pynaoqi-python2.7-2.1.4.13-linux64.tar.gz``` and lets assume that it was downloaded in ```$HOME```. Next, we create a dedicated folder for our project, move the file there and untar it:

```
cd ~
mkdir rapp_nao
mv ~/pynaoqi-python2.7-2.1.4.13-linux64.tar.gz ~/rapp_nao
cd ~/rapp_nao
tar -xvf pynaoqi-python2.7-2.1.4.13-linux64.tar.gz
```

Next, the PYTHONPATH environmental variable must be updated with the location of the NaoQi libraries:

```
echo 'export PYTHONPATH=$PYTHONPATH:~/rapp_nao/pynaoqi-python2.7-2.1.4.13-linux64' >> ~/.bashrc
source ~/.bashrc
```

Now, the NaoQi is ready for utilization. The next step is to setup the ```rapp-robots-api``` Python libraries.

####RAPP Robots API libraries setup

The first step is to clone the appropriate GitHub repository:

```
cd ~/rapp_nao
git clone https://github.com/rapp-project/rapp-robots-api.git
```

