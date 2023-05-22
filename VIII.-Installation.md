# Link of the image on Dockerhub:  [lapp](https://hub.docker.com/r/nguyenle1605/lapp)

# Prerequisite:
- Installing docker:
  - Windows: https://docs.docker.com/desktop/install/windows-install/
  - Linux: https://docs.docker.com/desktop/install/linux-install/
  - MacOS: https://docs.docker.com/desktop/install/mac-install/
- A terminal/shell:
  - Windows: [powershell](https://learn.microsoft.com/vi-vn/powershell/scripting/windows-powershell/install/installing-windows-powershell?view=powershell-7.3)
  - Linux: [WSL](https://learn.microsoft.com/en-us/windows/wsl/install) or bash
  - MacOS: zsh 

# Guideline: 
- Pull the image: `docker pull nguyenle1605/lapp`

- Run the image: `docker run -it -p 127.0.0.1:8080:8080 -e NODE_ENV=submission nguyenle1605/lapp`
