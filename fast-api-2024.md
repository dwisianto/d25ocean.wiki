# Fast Api Tutorial

- [Starlette](https://www.starlette.io/)
- [Pydantic](https://docs.pydantic.dev/latest/)
- [Uvicorn](https://www.uvicorn.org/).


## Tutorial

- https://fastapi.tiangolo.com/tutorial/
- https://realpython.com/fastapi-python-web-apis/
- https://www.geeksforgeeks.org/fastapi-introduction/
- https://christophergs.com/tutorials/ultimate-fastapi-tutorial-pt-1-hello-world/

### Misc

- [fastapi-vs-django](https://blog.jetbrains.com/pycharm/2023/12/django-vs-fastapi-which-is-the-best-python-web-framework/#django-vs.-fastapi-a-comparison)

## Quick Start


### Example 1

- https://fastapi.tiangolo.com/

```
conda create --name py310_fastapi_$(date +%F) --clone py310
conda activate py310_fastapi_$(date +%F)
pip install "fastapi[standard]"
```

```
from typing import Union

from fastapi import FastAPI

app = FastAPI()


@app.get("/")
def read_root():
    return {"Hello": "World"}

@app.get("/items/{item_id}")
def read_item(item_id: int, q: Union[str, None] = None):
    return {"item_id": item_id, "q": q}
```


- Run the server with **fastapi dev fastapi_main.py**. By default, fastapi dev will start with auto-reload enabled for local development. The command fastapi dev reads your **fastapi_main.py** file, detects the FastAPI app in it, and starts a server using [Uvicorn](https://www.uvicorn.org/).
- open a browser and go to the **http://127.0.0.1:8000/docs** and now, go to **http://127.0.0.1:8000/redoc**


### Example 2

- https://stackoverflow.com/questions/71249447/uvicorn-isnt-running-when-i-execute-it-via-a-script

To run from the terminal commands

```
uvicorn main:app --reload 
```

When putting it in a shell script file with:

```
#!/bin/bash
exec uvicorn main:app --reload
```

The main module need to have the main defined

```
import uvicorn

if __name__ == "__main__":
    uvicorn.run("main:app", host="0.0.0.0", port=8000, reload=True)
```


```
You can instead add a main method (more specifically, [if __name__ == "__main__":](https://stackoverflow.com/questions/419163/what-does-if-name-main-do)) inside your existing Python script (i.e., main.py in your case) or a new Python script, where you run the uvicorn server, allowing you to set parameters, such as host, port, reload, workers, etc. (as shown [here](https://www.uvicorn.org/#running-programmatically)), and simply execute that Python script from inside your bash script. Have a look [here](https://www.uvicorn.org/#command-line-options) for all the available options.


Edit: Since you mentioned [below](https://stackoverflow.com/questions/71249447/uvicorn-isnt-running-when-i-execute-it-via-a-script#comment125951658_71250692) that you "have the script defined in the entry point section of docker-compose", make sure you give the exact path to the bash script, as well as it has permissions to execute. Have a look at the questions [here](https://stackoverflow.com/questions/57840820/run-a-shell-script-from-docker-compose-command-inside-the-container) and [here](https://stackoverflow.com/questions/38882654/docker-entrypoint-running-bash-script-gets-permission-denied). I would also suggest to take a look at the [relevant FastAPI documentation](https://fastapi.tiangolo.com/deployment/docker/).
```


