The link to the Cachix instance is https://hackclub.cachix.org/ <br>
The Public key of the Cachix instance is `hackclub.cachix.org-1:O2CuNZHdaWuoZw/GIl92H5boypRcgU7QpjrjKo3/AjE=`

# Usage

In your <u><b>NixOS config</u></b>, add the following lines:

```nix
{
  # ...
  nix.binaryCaches = [ "https://hackclub.cachix.org" ];
  nix.binaryCachePublicKeys = [ "hackclub.cachix.org-1:O2CuNZHdaWuoZw/GIl92H5boypRcgU7QpjrjKo3/AjE=" ];
}
```
Or append the respective values to the list if the attributes already have values assigned.