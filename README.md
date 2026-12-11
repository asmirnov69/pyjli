install to local venv:
```
cd ~/tmp
python3 -m venv pyjli-venv
source pyjli-venv/bin/activate
pip install "git+https://github.com/asmirnov69/pyjli.git"
wget https://raw.githubusercontent.com/asmirnov69/pyjli/refs/heads/main/examples/producer.py
python ./producer.py
```

install to ROS2 python env:
```
sudo /usr/bin/python3 -m pip install \
    --target /opt/ros/jazzy/lib/python3.12/site-packages \
    --no-deps \
    git+https://github.com/asmirnov69/pyjli.git
```
