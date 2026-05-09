This is a neovim configuration for the windows powershell system.  Using winget install Neovim.Neovim in powershell to get neovim.  Then using vim plug plugin manager.  

THe following command was ran in power shell to install vim plug into the windows version of neovim.

iwr -useb https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim |`
>     ni "$(@($env:XDG_DATA_HOME, $env:LOCALAPPDATA)[$null -eq $env:XDG_DATA_HOME])/nvim-data/site/autoload/plug.vim" -Force

