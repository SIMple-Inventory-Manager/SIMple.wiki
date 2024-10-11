In order to use SIMple, you will need to have Python installed on your system. The only dependency is Flask, which will be installed by pip.

### Installation Instructions

Clone the git repository:

``` sourceCode console
$ git clone https://github.com/SIMple-Inventory-Manager/SIMple.git
$ cd SIMple
```

Create a virtual environment and install necessary dependencies:

```bash
$ python3 -m venv venv
$ source ./venv/bin/activate
$ pip install -U pip -e .
```
To try out the application, run the following from the cloned directory:

``` sourceCode console
$ flask --app inventory.app run --debug
```
Please note that this is will only be running in Debug mode. For production use, please use an actual WSGI server like gunicorn.