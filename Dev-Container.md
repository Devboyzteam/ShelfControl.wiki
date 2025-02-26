Start Docker
Ensure `ms-vscode-remote.remote-containers` is installed
Open the cloned folder from above by clicking on `file > open folder`
vscode should now ask you if you'd like to reopen this folder in a devcontainer. Click Reopen in Container. If it does not ask you, open the command palette (CTRL/CMD+Shift+P) and search for Reopen in Container. This can take a few minutes until the image is downloaded, build and setup with all dependencies.

If not on an updated branch
ShelfControl/.devcontainer/docker-compose.yml
-Change line 23 from Inventree to ShelfControl
`      dockerfile: ../ShelfControl/contrib/container/Dockerfile`

follow instructions:
[Dev container instructions](https://docs.inventree.org/en/stable/develop/devcontainer/#running-tasks)

follow until [Running Inventree](https://docs.inventree.org/en/stable/develop/devcontainer/#running-inventree)
Use that direction to start.



Run frontend server
run the command `invoke int.frontend-compile`. Wait for this to finish
`invoke dev.frontend-server` This will take up a terminal so you will have to create a new terminal to perform operations. 
This will take a while to boot up. 

The process of the dummy data will include an admin account
u: `admin`
p: `inventree`

vist [locahhost:5173](http://localhost:5173/platform)