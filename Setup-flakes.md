To set up the overlay with flakes, 

Add the overlay in your flake inputs:
```nix
{
  # ...
  inputs.hackclub.url = "github:hackclub/nix-overlay";
}
```

Then add the overlay in your packages' overlays <br>
**NOTE:** MAKE SURE TO `inherit pkgs;` IN YOUR SYSTEM CONFIGURATION (and home-manager configuration if you use it that way)
```nix
{
  outputs = { self, nixpkgs, hackclub /* ... */}: 
    let
      pkgs = import nixpkgs { 
        system = "x86_64-linux"; # or whatever system you use
        overlays = [ 
          hackclub.overlay.${system}
         ];
      };
    in {
      /* ... */ 
      nixosConfigurations = {
        name = lib.nixosSystem {
          # VERY IMPORTANT: inherit `pkgs` here
          inherit pkgs;
          # ...
        };
      };
     
      # If you use Home Manager configurations this way:
      homeManagerConfigurations = {
        name = home-manager.lib.homeManagerConfiguration {
          inherit pkgs;
          # ...
        };
      };

    };
}
```

Rebuild the system and use the packages from the overlay as you would normally use a package from nixpkgs! <br>
Feel free to ask in #nix on the Slack if you have any issues or doubts