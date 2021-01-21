# How to Windows
There are two main options for running the thing on Windows. I have used WSL 2 pretty successfully, and git bash should work fine as an alternative, but it's git bash so it's really slow. See the instructions/my general comments about both methods below.

## WSL 2
WSL 2 is finally released, so make sure you're running Windows 10 version 2004 or later. If you are, you almost certainly want to use WSL for everything. This is because it runs as a VM that is essentially connected via a network to Windows, so will only do stuff like hot reloading if the code is in its local filesystem. Docker can be configured to use WSL2 (and will suggest it if you install the latest version) pretty easily (see here) for some details on the topic.

### Updating from WSL to WSL 2
Follow the instructions here to upgrade an existing WSL image to WSL 2. If you don't already have a WSL OS installed, run

```powershell
wsl --set-default-version 2
```

in powershell, and then install Ubuntu from the Windows store.

### GUI support
To run GUI apps, which in our case is the cypress tests in order for you to see them running live, you need a display server (also known as an X server). Download and install VcXsrv from https://sourceforge.net/projects/vcxsrv/. This will install an application call XLaunch.

**TODO** create equivalent instructions to http://zhangzhihuiaaa.blogspot.com/2013/09/make-xming-automatically-run-at-startup.html

### Remote VSCode
VSCode has a remote WSL extension that, like a lot of VSCode, is just magic. It basically allows you to edit files as if they're in Windows, but because it's in WSL, all the hot reloading stuff works too. It's pretty magical. You can find the extension at https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-wsl. NB you will have to install most of your extensions on WSL's VSCode server and not your local Windows VSCode. This means you will have to install your extensions once you are connected to remote WSL for it to work.

### Docker support in WSL
In the Docker settings, provided you're on the right version of both Docker and Windows, you should find a nice tickbox like:

![Use the WSL 2 based engine ticked in docker settings](https://i.ibb.co/KWYcHnF/image.png)

Make sure it is selected if you're using WSL 2 for stuff. Also, while you're in the settings, you can head to `Resources -> WSL INTEGRATION` in the sidebar and you will see something like:

![Enable integration with my default WSL distro ticked](https://i.ibb.co/KWYcHnF/image.png)

Make sure the OSes are selected to have Docker integration. If you have an OS installed, but it doesn't appear in this menu, you probably haven't upgraded it to WSL 2 yet, so look at the instructions above for that and then hit refresh!

## git bash
Make sure docker is running with the Hyper-V backend rather than WSL 2. Note that it runs in its own special docker VM, so can run in WSL 2 even without any WSL 2 OSes (e.g. Ubuntu from the Windows Store) installed. Some of the caching tests use the rm command to check what happens when a file doesn't exist, so need something vaguely UNIX like in the background to work. Git bash satisfies this requirement. Running Cypress as it says in the README should suffice here. Whilst git bash is simpler to use initially, it is really quite slow and WSL will probably provide a generally better development experience.

**TODO** is the last paragraph relevant any more? I don't think we depend on bash for tests now, so they may *just work* on Windows.

## Additional notes
Docker for Windows shows the port it thinks the application is running on, and it shows 10000 for Sapper. This is because the dev server runs a magic websockets thingy on port 10000 to make the live reloading thing work. It is actually running on port 4000.

**TODO** this will become out of date when updating to svelte-kit (ports will probably be 3000/3001 instead of 4000/10000).