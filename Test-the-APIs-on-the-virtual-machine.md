I like to test on the virtual machine if the port mapping between Docker and the machine is correct and working. Because I'm in the SSH connection and I don't have any UI, I use *command line browsers*.

## W3M

`w3m` is a popular open-source text-based web browser for the terminal. Even though the original project is no longer active, an active version of it is being maintained by a different developer Tatsuya Kinoshita.

w3m is quite simple and supports SSL connections, colours, and in-line images as well. Of course, depending on what resource you are trying to access, things might look different on your end. As per my quick test, it didn’t seem to load up [DuckDuckGo](https://duckduckgo.com/?ref=puresourcecode.com) but I could use Google in terminal just fine.

You can simply type w3m in the terminal to get help after installation. If you’re curious, you can also check out the repository at [GitHub](https://github.com/tats/w3m?ref=puresourcecode.com).

### How to install and use w3m?

W3M is available on most of the default repositories for any Debian-based Linux distribution. If you have an Arch-based distro, you might want to check [AUR](https://itsfoss.com/aur-arch-linux/) if it’s not available directly.

For Ubuntu, you can install it by typing in:

```bash
sudo apt install w3m w3m-img
```

Here, we are installing the w3m package along with image extension for in-line image support. Next, to get started, you have to simply follow the command below:

```bash
w3m puresourcecode.com
```

## Linx

`Lynx` is yet another open-source command line browser which you can try. Fortunately, more websites tend to work when using Lynx, so I’d say it is definitely better in that aspect. I was able to load up DuckDuckGo and make it work.

In addition to that, I also noticed that it lets you accept/deny cookies when visiting various web resources. You can set it to always accept or deny as well. So, that’s a good thing.

On the other hand, the window does not re-size well while using it from the terminal. I haven’t looked for any solutions to that, so if you’re trying this out, you might want to do that. In either case, it works great, and you get all the instructions for the keyboard shortcuts right when you launch it in the terminal.

### How to install Lynx?

Unlike w3m, you do get some Win32 installers if you’re interested in trying. But, on Linux, it is available on most of the default repositories.

For Ubuntu, you just need to type in:

```bash
sudo apt install lynx
```

To get started, you just have to follow the command below:

```bash
lynx puresourcecode.com
```

Here, you just need to replace the example website with the resource you want to visit.

If you want to explore the packages for other Linux distros, you can check out their [official website resources](https://lynx.invisible-island.net/lynx-resources.html?ref=puresourcecode.com).