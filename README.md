install to local venv:
```
python3 -m venv pyjli-venv
source pyjli-venv/bin/activate
pip install https://github.com/asmirnov69/pyjli.git
python examples/producer.py
```

install to ROS2 python env:
```
sudo /usr/bin/python3 -m pip install \
    --target /opt/ros/jazzy/lib/python3.12/site-packages \
    --no-deps \
    git+https://github.com/asmirnov69/pyjli.git
```
