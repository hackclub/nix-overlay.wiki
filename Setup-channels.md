To set up the overlay with channels, put the following in your Home-Manager config or NixOS config depending on what you use to install packages.

Replace the `<rev>` with the commit you want to fetch. 

```nix
# !!This is the top of the file!!
let
  # At the time of writing, latest rev is 389cb1fbf18b44a04f894b641a9c68bca9e83b3f
  hackclub-overlay = import (builtins.fetchTarball {
    url = "https://github.com/hackclub/nix-overlay/archive/<rev>.tar.gz";
    sha256 = (import <nixpkgs> { }).lib.fakeSha256;
  });
  pkgs = import <nixpkgs> { overlays = [ hackclub-overlay ]; };
in
{
  # .... other config
   
  # install packages
  environment.systemPackages = [
    pkgs.<package>
  ];

  # or with home manager:
  home.packages = [
    pkgs.<package>
  ];
}
```


When you try to build with this config, you will get an error like this:
![Image](https://cloud-mz5cl93f2-hack-club-bot.vercel.app/0image.png)


Replace the `sha256 = (import <nixpkgs> { }).lib.fakeSha256` line with Hash that the error "got". <br>
Like in the screenshot, it will become `sha256 = "sha256:0cgx0bvr484793f6c5n2s0an0aq02avdnyny8hqlps2yi349i7sy"` **(EXAMPLE)**

Build again and you should be able to access the packages from the overlay! Feel free to ask in #nix in the Slack if you have any issues or doubts