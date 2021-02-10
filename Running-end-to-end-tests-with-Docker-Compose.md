Note: Make sure [docker](https://docs.docker.com/engine/install/) and [docker-compose](https://docs.docker.com/compose/install/) is installed.

1. Clone the repository.
```bash
git clone --branch rados-dataset-dev https://github.com/uccross/arrow
```

2. Install Archery, the daily development tool by the Apache Arrow community.
```bash
cd arrow
pip install -e dev/archery
```

2. Change into the project root and do the following. 
```bash
export UBUNTU=20.04

# for building and running C++ integration tests
archery docker run ubuntu-cpp-cls 

# for building and running Python integration tests
archery docker run ubuntu-python-cls 
```
