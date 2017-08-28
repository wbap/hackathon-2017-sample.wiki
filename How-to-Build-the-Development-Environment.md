## Building the Unity Environment

- Open the following URL:
https://unity3d.com/get-unity/download
  - Ubuntu users: download the latest version from [here](https://forum.unity3d.com/threads/unity-on-linux-release-notes-and-known-issues.350256/) (at the bottom).
- Select Unity and press Download
- Press "Try Free" in the Personal Free section
- Check the Terms of Service and download an image for your OS.
- Click the downloaded file to install.

## Python IDE

** Skip if you'd like to use your preferred IDE. **

- Download from the following URL:
https://www.jetbrains.com/pycharm/
- Execute the downloaded file to install.

## Obtain the sample code from GitHub

### Fork to your own GitHub account
- Go to the following repository:
https://github.com/wbap/lis2017
- Press the Fork button (upper right)
- Select your own account

### Clone to your local PC
- Open Terminal
- Go to the directory to which you'd like to download the code
- `git clone https://github.com/{your account}/lis2017.git`

## Python Environment
### Check the Python version
- `python --version` on Terminal
- If not 2.7.11, install the version. 

### In case you use PyCharm

** To build the virtual environment on PyCharm **

- Open PyCharm
- Open the directory to which the code was downloaded from GitHub
- Right click the agent directory -> Select `Mark Directory As` -> Click `Source Root`

- Select `PyCharm->Preference`
- Press Project: xxx -> `Project Interpreter`
- Press "..." button

- Press `Create Virtual Env`
- Create "wbai2017" Environment for Python 2.7

** Install libraries on the virtual environment **

- Open Terminal
- Switch environment with workon wbai2017
> In case it does not work, install virtualenv
`sudo easy_install virtualenv`
- Go to the cloned agent directory on GitHub
- Install required libiraries 
`pip install -r requirements.txt`

- Go to the directory to which BriCA is installed
- `git clone -b devel https://github.com/wbap/BriCA1.git`
- Go to the cloned directory
- Check if `setup.py` exists with the `ls` command 
- Install BriCA with `pip install .`

### In case you use Docker

- Download Docker from the following page to install
https://www.docker.com/community-edition#/download
- Open Terminal
- Create a Dockerfile (see below -- modify for your forked repository) in a working directory

```
FROM gcr.io/tensorflow/tensorflow

RUN apt update && apt install -y wget && apt install -y git && \
    apt-get install -y libffi-dev libncurses5-dev openssl patch python-dev python-virtualenv libreadline6-dev libsqlite3-dev libbz2-dev && \
    apt-get install -y libsqlite3-dev libbz2-dev libdb5.3-dev tk8.6-dev libncurses5-dev libssl-dev libgdbm-dev
RUN cd ~ && \
    wget https://www.python.org/ftp/python/2.7.10/Python-2.7.10.tgz && \
    tar xfz Python-2.7.10.tgz && \
    cd Python-2.7.10 && \
    rm -rf /usr/lib/python2.7 && \
    rm -rf /usr/local/lib/python2.7 && \
    ./configure --prefix=/usr && \
    make clean && \
    make && \
    make install
RUN cd ~ && \
    wget https://bootstrap.pypa.io/get-pip.py && \
    python get-pip.py
RUN cd ~ && \
    git clone https://4f06927821e2d704c97d3ace9e943554f669320b:x-oauth-basic@github.com/wbap/hackathon-2017-sample.git && \
    pip install -r hackathon-2017-sample/agent/requirements.txt && \
    git clone https://github.com/kiyomaro927/bicamon.git && \
    pip install -r bicamon/requirements.txt && \
    git clone -b devel https://github.com/wbap/BriCA1.git && \
    pip install BriCA1/
```
Execute the following:

- `docker login`
- `docker build -t wbaihackthon2017 {Dockerfile directory}`
- `docker images` (to check for a wbaihackathon2017 image)
- `docker ps -a` (to check if the absence of the container)
- `docker run -d -it -v {cloned directory on the host}:/root/hackathon-2017-sample -p 8765:8765 wbaihackthon2017:latest init`
- `docker ps -a` (to check the container ID)
- `docker start {container ID}`
- `docker exec -it {container ID} bash` to log in the container
- `pip freeze` (to check if libraries such as Chainer and BriCA have been installed).
- `exit` (to log out)
- To stop the container: `docker stop {container ID}`
