Note: Make sure [docker](https://docs.docker.com/engine/install/) and [docker-compose](https://docs.docker.com/compose/install/) is installed.

1. Clone the repository.
```bash
git clone --branch rados-dataset-dev https://github.com/uccross/arrow
```

2. Change into the project root and do the following. 
```bash
cd arrow/

export UBUNTU=20.04

# for building and running C++ integration tests
docker-compose run ubuntu-cpp-cls 

# for building and running Python integration tests
docker-compose run ubuntu-python-cls 
```
